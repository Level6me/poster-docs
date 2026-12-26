---
title: Realtime Push, APNs & SSE
section: Architecture & Security
prev_title: Core Architecture & Data Model
prev_url: ./architecture.html
next_title: Security Architecture & Best Practices
next_url: ./security.html
---

# Realtime Push, APNs & SSE Mechanisms

The Poster server maintains two low-latency delivery channels simultaneously: **native iOS APNs (HTTP/2)** and an **SSE realtime event stream**, combining strong lock-screen alerts and Live Activity / Dynamic Island background updates with millisecond-level foreground state synchronization.

---

## 1. Native iOS APNs (Zero-Config Official Relay / Self-Hosted `.p8` Dual Mode)

### 1.1 Official Zero-Knowledge Relay & Direct `.p8`
- **Out-of-the-Box Default (Official Zero-Knowledge Relay)**: Only `POSTER_DOMAIN` is required at deployment. By default, wake-up signals are forwarded to the official iOS App via `POSTER_APNS_RELAY_URL` (`https://poster-apns.012343210.xyz/v1/apns`) with no Apple Developer account or `.p8` certificate needed. The relay forwards wake-up signals and stripped metadata only, without storing message bodies.
- **Self-Hosted Direct `.p8` (Custom Builds / Enterprise Signing)**: Setting `POSTER_APNS_KEY_PATH` / `POSTER_APNS_KEY_P8` automatically switches to direct Apple HTTP/2 delivery using **Token-Based Authentication (ES256 JWT)** rotated every 45 minutes. It supports concurrent batch dispatch, persistent HTTP/2 connections with automatic reconnect, and automatic production/sandbox routing based on each device's reported `apns_env`.

### 1.2 4KB Payload Auto-Truncation, Multi-Line Formatting, Rich Media Extension (NSE) & Anti-Tracking
- APNs payloads automatically include `"mutable-content": 1` (preserving multi-line line breaks in body/summary and skipping hidden HTML nodes) to wake the iOS `NotificationServiceExtension (NSE)`:
  - Downloads and renders sender avatars (`INSendMessageIntent` Communication Notification style);
  - Downloads the lead image as a lock-screen rich notification attachment and pre-caches up to 8 associated images into the App Group offline gallery (supporting subsequent burn-after-read offline viewing);
  - **External Image Anti-IP-Tracking Protection**: By default, NSE fetches only same-origin `/media/` images from your Poster server and blocks background fetches to third-party external URLs so forged pushes cannot probe your device's public IP (users can opt in under "Security & Privacy" in the app, or pushers can pre-upload images via `POST /api/v1/media`).
- **4KB Safe Payload Truncation Order**: When a serialized payload exceeds Apple's 4096-byte limit, fields are safely truncated along UTF-8 character boundaries in the order `copy → media_urls → body → subtitle → title`, ensuring APNs never rejects a push due to oversized content.
- **Invalid Token Self-Healing**: When Apple returns `Unregistered`, `BadDeviceToken`, `DeviceTokenNotForTopic`, or `TopicDisallowed`, the server automatically deactivates the corresponding device record to avoid futile retries.

### 1.3 iOS Home Screen Widgets, Lock Screen Widgets, Live Activities & Dynamic Island (Surface v2 Unified Spec)

Poster Server (`v1.4+`) and the iOS client share an **isomorphic Surface v2 projection architecture**: senders simply push live cards using the standard API (`PUT/PATCH /api/v1/cards/<card_key>`), and the server automatically derives a unified projection from `blocks` (or honors explicit overrides in the top-level `surface` object) to drive Home Screen Widgets, Lock Screen Widgets, Lock Screen Live Activities, and Dynamic Island at once.

#### (1) 4 Core Templates & 5 Lifecycle States
- **4 Templates (`surface.template`)**:
  - `progress`: percentage value + progress bar + status text (builds, downloads, sync pipelines)
  - `kpi`: large primary value + `delta` change + up to **3** secondary metrics (2 in compact views; ideal for markets, fuel prices, server load)
  - `timer`: system-native zero-battery live **countdown** (with countdown progress bar) or **elapsed** timer (`countdown` / `elapsed`)
  - `status`: SF Symbol icon + status summary text (ideal for alerts and general dashboards)
- **5 State Colors**: `live` (primary accent), `stale` (amber), `paused` (gray), `completed` (green), `failed` (red). When `privacy: true` is enabled, projections are masked as "🔒 Private Content" and active Live Activities are automatically ended.

#### (2) Overview of the 4 Client Presentation Surfaces

| Surface | Supported Sizes / Regions | Supported Content Formats |
| --- | --- | --- |
| **Home Screen Widget** (`PosterCardWidget`, Pro) | Small `systemSmall` | Single pinned/selected live card; compact edition of the 4 templates |
| **Home Screen Widget** (`PosterCardWidget`, Pro) | Medium `systemMedium` | Single live card; 4 templates (up to 3 secondary metrics) + **mini sparkline** (`sparkline` ≤16 pts) or **mini status strip** (`status_points` ≤24 green/amber/red bars) |
| **Home Screen Widget** (`PosterCardWidget`, Pro) | Large `systemLarge` | **Multi-card dashboard**: displays the top **4** live cards simultaneously (icon + title + value/timer + progress bar or mini sparkline/status strip) + total unread count; tapping a row opens that card directly |
| **Lock Screen Widget** (`PosterUnreadWidget`) | `accessoryCircular` / `Rectangular` / `Inline` | Circular unread count ring; rectangular unread count + latest title; inline top bar (Pro shows top live card `icon + title + short value`, free tier shows unread count + latest title) |
| **Lock Screen Live Activity** (`PosterLiveActivityWidget`) | Lock screen banner & iOS 18 Apple Watch `.small` | Full 4 templates with APNs **Push-to-Start** remote launch and background in-place updates (`POST /api/app/devices/live-activity` / `live-activity/start-token`); auto-dismisses after 30s on `completed` and 300s on `failed` by default |
| **Dynamic Island** (`DynamicIsland`) | `compactLeading` / `compactTrailing` / `minimal` / `expanded` | Compact leading: SF Symbol icon; compact trailing: native timer / percentage / short value (≤8 chars); minimal: **circular progress `Gauge`** when percentage is present, otherwise icon; expanded: icon + channel, title, trailing value + full 4-template bottom region (up to 2 secondary metrics) |

#### (3) Optional `surface` Push Parameters (Auto-Derived When Omitted)

| Field | Type / Enum | Description |
| --- | --- | --- |
| `surface.enabled` | `bool` | Default `true`; set to `false` to prevent projection onto Widgets and Live Activities |
| `surface.live_activity` | `"auto" \| "start" \| "update" \| "end" \| "none"` | Controls APNs Live Activity behavior: `start` triggers remote Push-to-Start, `update` refreshes active instances only, `end` terminates immediately, `none` suppresses activity pushes |
| `surface.template` | `"progress" \| "kpi" \| "timer" \| "status"` | Forces a specific projection template (defaults to priority-based auto-detection from `blocks`) |
| `surface.block_id` | `string` | Explicitly binds a specific `block.id` inside the card as the projection source to prevent mis-selection on multi-block dashboards |
| `surface.icon` | `string` (SF Symbol name, ≤64 chars) | Custom icon for Dynamic Island and Widgets (e.g., `cpu`, `flame.fill`, `airplane`) |
| `surface.compact_trailing` | `string` (≤8 chars) | Explicitly overrides the short trailing label in Dynamic Island compact view |
| `surface.stale_after` / `dismiss_after` | `int` (seconds) | Customizes the timeout before turning amber (`stale`) and the auto-dismiss delay after terminal states |

> Note: `surface_graphics` (mini `sparkline` and `status_points`) are automatically derived and dispatched by the server from `chart` / `status_strip` / `node_grid` blocks—senders do not need to populate them manually. Individual Live Activity push payloads are automatically trimmed within `1024` bytes, with a minimum background refresh throttle of `2` seconds.

#### (4) 4-Tier Projection Support Across All 26 Block Types (`blocks`)

| Tier | Block Types | Widget / Dynamic Island & Live Activity Behavior |
| --- | --- | --- |
| **Tier 1 · Full Native Projection (8 types)** | `progress`, `countdown`, `hero_kpi`, `metrics`, `stat_grid`, `rings`, `gauge`, `steps` | Natively rendered with full template fidelity across Home Screen Widgets, Live Activities, and Dynamic Island |
| **Tier 2 · Mini-Chart / Extracted Primary Value (6 types)** | `status_strip`, `bar_stack`, `chart`, `donut`, `rank_bars`, `node_grid` | Medium/Large Widgets render mini sparklines or status strips; Dynamic Island/Live Activities extract the primary KPI value |
| **Tier 3 · Text Summary Fallback (4 types)** | `callout`, `timeline`, `bilingual`, `markdown` | Automatically extracted into a single-line/short `status` summary |
| **Tier 4 · In-App Only (8 types)** | `html`, `gallery`, `table`, `log_tail`, `heatmap`, `divider` (plus layout containers `section`, `row`) | Not projected externally; `section` and `row` act as transparent containers that the projection extractor recursively traverses to extract inner child blocks |

### 1.4 Silent Retraction, Cross-Device Badge Sync & `passive` Exclusion
- When deleting a message (`DELETE /api/v1/messages/<id>` or pushing `"delete": true`), the server dispatches a silent `apns-push-type: background` (`content-available: 1`, priority `5`) push instructing iOS clients to retract old banners from Notification Center and refresh the unread badge.
- **Tiered Badge Counting**: By default, the App icon, tab bar, and Dock red unread badge **count only `active` and higher messages, excluding `passive` silent messages** so high-frequency feeds never drown out important alerts.

---

## 2. Client Rendering Capabilities & Graceful Degradation

| Rendering Surface | Supported Content | Key Boundaries |
| --- | --- | --- |
| **iOS App List & Detail Views** | All **7 base blocks + 19 Blocks v2 dashboard blocks** + 3 `actions` + full-screen lightbox + offline gallery | Live cards list exposes up to 6 native v2 visual blocks (controlled via `display`); HTML renders in a JS-disabled `WKWebView`; external links allow HTTPS only |
| **iOS Lock Screen Notifications (APNs + NSE)** | Title, subtitle, summary, Communication-style sender avatar, same-origin lead image attachment, `thread-id` grouping, unread badge excluding `passive` | Does not render structured blocks directly; `privacy: true` masks content and skips origin fetches/attachments; third-party external images are blocked by default to prevent IP tracking |
| **iOS Widgets / Live Activities / Dynamic Island** | Surface v2 unified projection (4 templates + mini sparkline/status strip + 5 states) and explicit `surface` overrides | Automatically selects the top 12 active/pinned live cards matching `kind == live_card && !privacy && surface.enabled != false` (supporting 18 Tier 1–3 block projections, Push-to-Start, and auto-dismissal) |

---

## 3. SSE Realtime Event Stream (`GET /api/app/stream`)

Clients connect to `GET /api/app/stream` (with `X-Poster-Key` or an admin session) to receive millisecond-level state synchronization:

- **Mailbox-Scoped Isolation**: The event bus partitions queues by `owner_key_id`, preventing any cross-mailbox leakage.
- **Reconnect Catch-Up (`resync`) & 15s Heartbeat**: The server sends `: ping` every `15s` as a keepalive. Only `connected` and persisted `sync_delta` frames advance `Last-Event-ID` (strictly mapped to `sync_events.seq`, with delta log retention capped at the most recent 500 lightweight summaries to prevent database bloat). If a client reconnects past the retention window, the initial `connected` frame carries `"resync": true`, triggering an automatic client catch-up sync.
- **Low-Latency Transport Optimizations (`v1.4.16`–`v1.4.18`)**: The HTTP server enables `TCP_NODELAY` globally, weak `ETag` / `If-None-Match` (`304 Not Modified`) conditional caching, fast `gzip` (level=1) response compression, and inbound `Content-Encoding: gzip` push decompression, combined with smart no-truncation for short messages and batch full-body prefetching to drastically cut first-paint and tap-to-open latency.
- **Standard SSE Event Types**:
  - `connected`: connection confirmation, current authoritative unread count, and `resync` flag
  - `message_new`: new message ingested
  - `message_update`: message state changed (read / unread / starred / pinned / overwritten)
  - `message_delete`: message or live card retracted/deleted
  - `card_patch`: partial live card refresh (includes `changed_metrics` to trigger client metric highlight animations)
  - `channel_update`: channel hierarchy and unread summary update
  - `badge_sync`: global unread badge synchronization after reading on another device

---

## 4. Channel-Level Quiet Hours

Each channel can independently configure `quiet_start` and `quiet_end` (in `HH:MM` format, supporting overnight windows such as `23:00` – `08:00`, evaluated against the server's `TZ` timezone):
- Inside the Quiet Hours window, standard `level: "active"` messages are automatically downgraded to `passive` (ingested silently without ringing);
- `timeSensitive` and `critical` alerts still break through Quiet Hours normally;
- Sub-channels without an explicit schedule inherit their parent channel's Quiet Hours window automatically.
