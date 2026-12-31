---
title: Push Schema & Structured Blocks
section: Protocol & Blocks
prev_title: Push Guide & Code Templates
prev_url: ./push-guide.html
next_title: 3-Level Channels & Live Cards
next_url: ./channels-cards.html
---

# Push Schema & Structured Blocks (`poster.push.v1` + Blocks v2)

This document is the complete technical reference for the Poster push content specification **`poster.push.v1`** (including the backward-compatible v1.3.0 **Blocks v2 dashboard visualization blocks**). It covers the message layering model, all top-level fields and aliases, 4 push levels, 9 semantic tones, 7 base blocks + 19 native dashboard visualization blocks, `patch_blocks` partial incremental patching, 3 interactive actions, dual-layer HTML allowlist sanitization, and a full mixed-block example.

---

## 1. Single Source of Truth & Version Evolution

- **Runtime Self-Describing Contract**: Send `GET /api/v1/schema` (unauthenticated) to any Poster server to retrieve the machine-readable JSON contract that matches the running server (including allowlists, limits, aliases, and endpoint capabilities).
- **Version Evolution Policy**: Within `v1`, only backward-compatible additive extensions are permitted (adding optional fields or new block types, which older clients silently ignore). Removing block types, changing field semantics, or tightening limits constitutes a breaking change and requires bumping to `v2`.

---

## 2. Message Data Model & Layering

```text
A Poster push payload (kind: message | live_card)
├── Top-level scalar fields    title / subtitle / summary / body / footer / channel / subchannel / thread / tags / source
├── Channel metadata           channel_name / channel_icon / channel_color / parent_channel_name / parent_channel_icon / parent_channel_color
├── Top-level media fields     image / images / icon / url / copy / auto_copy
├── Top-level control fields   mode / card_key / card_mode / card_state / level / tone / notify / privacy / pinned / is_archive / ttl / delay / schedule_at / delete
├── blocks[]                   7 base structured blocks + 99 Blocks v2/v3/v4 native dashboard blocks (rendered in input order, max 40 blocks)
├── actions[]                  3 interactive actions (sibling to blocks, max 8 items)
├── history{}                  metrics trend sampling points (accumulated automatically with live card PATCH, max 24 points)
└── meta{}                     standard metadata (schema_version, source, sound, call, and extension fields, <= 4KB)
```

### Common Misconceptions
1. **The 7 items are "content blocks", not "message types"**: Message `kind` only has two values: `message` (standard message) and `live_card` (live card). Retraction is controlled via the boolean field `delete: true`.
2. **`kv` is not an 8th block type**: It is a compatibility alias for `metrics` and is normalized to `type: "metrics"` upon ingestion.
3. **`actions` do not go inside `blocks`**: Interactive actions are a top-level array alongside `blocks`; tables are expressed via `markdown` or `html` blocks (or the v2 `table` block).

All push entry points (`POST /api/v1/push`, `GET/POST /p/<key>/...`, `PUT/PATCH /api/v1/cards/<key>`, and scheduled queue replay) pass through the server's unified normalization engine before persistence.

---

## 3. Top-Level Standard Fields & Common Aliases

| Standard Field | Type | Limit / Enum | Common Aliases | Normalization & Behavior |
| --- | --- | --- | --- | --- |
| `mode` | `string` | `new` / `upsert` / `patch` | `update_mode` | Default `new`; `PUT /cards/<key>` fixes this to `upsert` |
| `kind` | `string` | `message` / `live_card` | — | Defaults to `live_card` for `upsert` / `patch` (excluded from unread count, silent by default) |
| `card_key` | `string` | `<= 80` safe slug | `id`, `collapse_key`, `collapseKey` | Updates in place and increments `revision` for the same `card_key` in the same mailbox |
| `card_mode` | `string` | `persistent` / `process` | `cardMode` | Default `persistent` (always-on monitor); `process` is a progress card that transitions to `completed` upon reaching 100% or `ends_at` |
| `card_state` | `string` | `live` / `paused` / `completed` / `failed` | `cardState` | Card lifecycle state; exceeding `stale_after` derives `stale`; a `PATCH` back to `live` restores active display |
| `state_label` | `string` | `<= 24` single-line | `stateLabel` | Optional custom short state label (e.g., `Market Closed`, `Delivered`, `Deployed`) |
| `stale_after` | `int` | seconds (default `0`) | `staleAfter` | If no update arrives within this many seconds, clients automatically show a "Stale" badge |
| `ends_at` / `ends_in` | `float` / ISO-8601 / `int` | Unix seconds / relative seconds | `endsAt`, `end_at`, `endsIn` | Scheduled end time for a process card; automatically treated as ended when reached and triggers auto-hide |
| `hide_after` | `int` | seconds (`>=0`, `-1` disables auto-hide) | `hideAfter` | Auto-hide delay after a process card ends; default `0` (immediately moves into the collapsed "Ended" section) |
| `channel` | `string` | `<= 48` (supports `parent/child`) | `group` | Default `default`; auto-creates channel on first appearance; `ops/prod` automatically resolves parent/child hierarchy |
| `subchannel` | `string` | `<= 48` | `sub_channel`, `subcategory`, `sub_category` | Combined with `channel` to specify a sub-channel (equivalent to `channel: "parent/child"`) |
| `channel_name` / `channel_color` | `string` | name `<= 48` / semantic tone | `channelName`, `channelColor` | Auto-creates channel or backfills default display name and semantic color |
| `channel_icon` / `channel_icon_force` | `string` / `bool` | Emoji `<= 16` or safe image URL `<= 512` | `channelIcon`, `channelIconForce` | Sets/updates target channel icon on push; locked icons are not overwritten unless `force: true` is passed |
| `parent_channel_name` / `parent_channel_icon` / `parent_channel_color` | `string` | Same as above | `parentChannelName`, `parentChannelIcon`, `parentChannelColor` | Sets display name, icon, and theme color for an auto-created parent channel |
| `thread` | `string` | `<= 120` single-line | `topic` | Automatically strips leading `#`; used for topic aggregation and notification thread grouping |
| `tags` | `string[]` | max 16 items × 32 chars | supports comma-separated string | Strips leading `#`, trims whitespace, deduplicates while preserving order |
| `title` | `string` | `<= 300` single-line | — | If omitted and the first line of `body` is `# Heading`, extracts it automatically; lock screen falls back to channel name |
| `subtitle` | `string` | `<= 300` single-line | — | Lock screen combines this into a two-line `subtitle\nsummary` preview |
| `summary` | `string` | `<= 280` single-line | — | If omitted, auto-derived in order `body → metrics → bilingual → markdown → progress → timeline → [Image]` (`<= 140` chars) |
| `body` | `string` | `<= 200,000` multi-line | `content`, `markdown` (when string) | Rendered as Markdown; normalizes line endings to `\n` and strips C0 control characters |
| `footer` | `string` | `<= 240` single-line | — | Footnote displayed at the very bottom of the detail view |
| `level` | `string` | 4 levels (see §4) | see §4 alias table | `silent=1` forces `passive` |
| `tone` | `string` | 9 semantic tones (see §4) | `color` | Invalid values silently fall back to `accent` |
| `notify` | `bool` | defaults based on `kind` | — | `message` defaults to `true`; live card `patch` defaults to `false` (silent update), pass `true` to trigger an alert |
| `image` / `images` | `string` / `string[]` | max 16 images | `blocks[type=gallery]` | Allows only `http(s)` and `/media/<hash>.<ext>`, deduplicated across fields; first image becomes card thumbnail and lock screen attachment |
| `icon` | `string` | URL / Emoji | — | Supports public HTTPS image URLs or `/media/...`; iOS NSE generates a Communication Notification contact avatar |
| `url` | `string` | `http(s)` | — | Target link opened when tapping the notification |
| `copy` / `auto_copy` | `string` / `bool` | `<= 2,000` chars | `copy_text`, `autoCopy` | Displays a one-tap copy pill in list and detail views (supports mark-read-on-copy and timed clipboard auto-clear); iOS never overwrites the clipboard silently and requires user tap confirmation |
| `privacy` | `bool` | default `false` | — | When `true`, lock screen masks text as "Private Message", disables NSE origin fetch and attachments, excludes from widgets/Dynamic Island/Spotlight, and honors the client "Disable local caching for private messages" setting |
| `pinned` | `bool` | default `false` | — | Pins item to top; iOS home screen widgets prioritize the top 12 active/pinned live cards matching `kind == live_card && !privacy && surface.enabled != false` |
| `surface` | `object` | optional | — | Surface v2 projection hints (`enabled` / `live_activity` / `template` / `block_id` / `icon` / `compact_trailing` / `stale_after` / `dismiss_after`) driving Widgets, Live Activities, and Dynamic Island; see [Realtime Push, APNs & SSE](./realtime.html) |
| `is_archive` | `bool` | default `true` | `isArchive` | When `false`, delivers realtime push only without persisting to message history |
| `ttl` | `int` | seconds | `ttl_seconds` | Time-to-live; automatically purged by the server upon expiration |
| `delay` / `schedule_at` | `int` / timestamp | seconds | `scheduleAt` | Persistent delayed/scheduled delivery (survives server restarts) |
| `delete` | `bool` | default `false` | — | When `true`, retracts the message matching `card_key` / `id` and sends a silent withdrawal push |
| `devices` | `string[]` | — | `device_keys` | Optional filter targeting specific registered devices |
| `source` / `meta` | `string` / `object` | `<= 4KB` | `sender`, `sound`, `call` | Written to standard metadata (`sound` specifies custom APNs notification sound) |

### Practical Top-Level Control Examples

#### Example A: Verification Code (Privacy Masking + Copy Pill + 5-Minute TTL)

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "security",
    "title": "Login Verification Code",
    "subtitle": "Production Bastion",
    "body": "Your one-time code is **839201**, valid for 5 minutes. Do not share it.",
    "level": "timeSensitive",
    "copy": "839201",
    "auto_copy": true,
    "privacy": true,
    "ttl": 300
  }'
```

#### Example B: Delayed Delivery & Mid-Flight Retraction

```bash
# Deliver in 10 minutes (600 seconds), specifying card_key for easy retraction
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "card_key": "meeting-1500",
    "channel": "calendar",
    "title": "Architecture Review Reminder",
    "body": "Starts at 15:00. Please have your demo materials ready.",
    "delay": 600
  }'

# Retract a delivered message (also clears the lock screen banner)
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{"card_key": "meeting-1500", "delete": true}'
```

---

## 4. Four Notification Levels & Nine Semantic Tones

### 4.1 Four Push Levels (`level`)

| Level (`level`) | Meaning | Supported Aliases | APNs `interruption-level` / Priority / `relevance-score` | Actual Behavior & Quiet Hours |
| --- | --- | --- | --- | --- |
| **`passive`** | Silent ingestion | `silent`, `low` | `passive` / `5` / `0.1` | No sound, no banner, no screen wake, **excluded from App/Dock red unread badge by default**; inbox defers insertion via a pending-updates pill. Strongly recommended for high-frequency social/RSS feeds |
| **`active`** *(default)* | Standard notification | `normal`, `info` | `active` / `10` / `0.5` | Normal alert; automatically downgraded to `passive` if the channel is in **Quiet Hours** |
| **`timeSensitive`** | Time-sensitive priority | `timesensitive`, `time_sensitive`, `time-sensitive`, `high`, `warning`, `urgent` | `time-sensitive` / `10` / `0.9` | Breaks through Focus modes and Quiet Hours; inbox displays a "High Priority" badge |
| **`critical`** | Critical alert | `emergency`, `fatal` | `critical` (full volume when entitled), otherwise downgraded to `time-sensitive` / `10` / `1.0` | Breaks through mute switch and Quiet Hours; inbox displays a "Critical" badge |

### 4.2 Nine Standard Semantic Tones (`tone`)

`accent` (accent blue, default), `success` (green), `warning` (amber/orange), `danger` (red), `indigo`, `purple`, `teal`, `pink`, `neutral` (gray). Automatically adapts to Light, Dark, and High-Contrast modes across all clients; invalid values silently fall back to `accent`.

---

## 5. Seven Standard Structured Blocks (`blocks`) — Detailed Specification

`blocks` preserve input order; empty blocks or unknown `type` values are silently dropped before persistence.

### 5.1 `metrics` Key-Value Metric Card

- **Purpose**: Display key KPIs, prices, monitoring metrics, and deltas.
- **Required**: `items` (alias `data`); block type alias `type: "kv"`.
- **3 Supported Input Shapes**:
  1. Array of standard objects: `[{"key": "95", "label": "95# Petrol", "value": "7.94", "unit": "CNY", "delta": "+0.09", "tone": "danger"}]`
  2. Flat key-value map: `{"95": "7.94", "92": "7.45"}`
  3. Nested object map: `{"95": {"label": "95# Petrol", "value": "7.94", "unit": "CNY", "delta": "+0.09", "tone": "danger"}}`
- **Limits**: Max **24** items; `key` ≤ 48, `label` ≤ 64, `value` ≤ 120, `unit` ≤ 24, `delta` ≤ 32 chars.
- **Trend Sparkline**: When paired with top-level `history[key]` (≥ 2 sampling points), iOS draws a trend chart using Swift Charts; live card `PATCH` deep-merges by `key` and highlights updated items.

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "monitor",
    "title": "Gateway Live Performance",
    "blocks": [
      {
        "type": "metrics",
        "items": [
          {"key": "qps", "label": "Peak QPS", "value": "12,480", "unit": "req/s", "delta": "+8%", "tone": "success"},
          {"key": "p99", "label": "P99 Latency", "value": "42", "unit": "ms", "delta": "-5ms", "tone": "accent"}
        ]
      }
    ],
    "history": {
      "qps": [10200, 11050, 11800, 12480],
      "p99": [56, 51, 47, 42]
    }
  }'
```

### 5.2 `progress` Progress Bar

- **Purpose**: Show real-time completion of deployments, downloads, syncs, and batch jobs.
- **Required**: `percent` (alias `value`; also supports top-level shorthand such as `"progress": 75`).
- **Optional**: `label` (≤ 80 chars), `status` (≤ 48 chars), `tone`.
- **Behavior**: `percent` is automatically clamped to `0~100` (booleans are treated as invalid and dropped). Part of **Surface v2 Tier 1 native projection**, allowing direct projection onto iOS Home Screen Widgets, Live Activities, and Dynamic Island (alongside 18 Tier 1–3 block types such as `countdown`, `hero_kpi`, and `metrics`; see [Realtime Push, APNs & SSE](./realtime.html)).

```bash
curl -X PUT "https://poster.example.com/api/v1/cards/docker-sync-01" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "ops",
    "title": "Image Sync Task",
    "pinned": true,
    "summary": "Syncing registry.example.com/app:v2.4.0",
    "blocks": [
      {"type": "progress", "label": "Pulling image layers", "percent": 75, "status": "3/4 layers complete", "tone": "accent"}
    ]
  }'
```

### 5.3 `bilingual` Side-by-Side Translation Block

- **Purpose**: Bilingual reading for foreign-language social posts, news, and paper abstracts.
- **Required**: At least one of `translation` (aliases `zh`, `target`) or `original` (aliases `en`, `source`) must be non-empty.
- **Optional**: `lang` (language tag, ≤ 16 chars, e.g., `"en"` / `"ja"`).
- **Limits**: Up to 100,000 chars each for translation and original; dropped if both are empty. The iOS client supports switching default view modes (Bilingual / Translation Only / Original Only).

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "rss/ai",
    "title": "New Release Cuts Inference Latency by 30%",
    "subtitle": "Tech Digest",
    "blocks": [
      {
        "type": "bilingual",
        "translation": "新版本已全量上线，推理延迟降低 30%，支持长上下文工具调用。",
        "original": "The new release is now live for all users with 30% lower latency and improved long-context tool use.",
        "lang": "en"
      }
    ],
    "url": "https://example.com/post/123"
  }'
```

### 5.4 `timeline` Event Timeline

- **Purpose**: Event streams, release stages, and incident response logs.
- **Required**: `items` (array, max **30** entries).
- **Item Fields**: `time` (≤ 32 chars; numeric timestamps `> 1e9` are automatically formatted as `HH:MM:SS`), `title` (≤ 120 chars), `text` (≤ 1,000 chars, aliases `message`/`desc`), `tone`.
- **Incremental Prepend**: Live cards support top-level `timeline_append`, which **prepends** new items to the front and truncates older records beyond 30 entries.

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "release",
    "title": "Payment Service Chaos Drill",
    "blocks": [
      {
        "type": "timeline",
        "items": [
          {"time": 1732953600, "title": "Traffic shifted back to primary", "text": "Error rate back at 0.00%", "tone": "success"},
          {"time": "16:28:12", "title": "Circuit breaker tripped", "text": "Failed over to standby cluster", "tone": "warning"},
          {"time": "16:25:00", "title": "Latency fault injected", "text": "Simulated DB RTT +500ms", "tone": "neutral"}
        ]
      }
    ]
  }'
```

### 5.5 `markdown` Rich Text Block

- **Purpose**: Insert multi-section rich text anywhere in the message (unlike top-level `body` which has a fixed position, `markdown` blocks can appear multiple times and interleave with other blocks).
- **Required**: `text` (aliases `markdown`, `content`, ≤ 200,000 chars).
- **Supported Syntax**: H1–H3 headings, bold/italic/strikethrough, GFM tables, horizontal rules, task lists `- [x]`, code blocks, and `![caption](url)`.
- **Note**: Has no top-level shorthand key; must be placed inside the `blocks` array.

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "ops",
    "title": "Daily Inspection Report",
    "blocks": [
      {
        "type": "markdown",
        "text": "### Core Service Status\n| Service | Nodes | Status |\n| --- | --- | --- |\n| API Gateway | 6 | Healthy |\n| SQLite WAL | 1 | Healthy |\n\n### Checklist\n- [x] Cert expiry > 30 days\n- [x] Disk usage < 70%"
      }
    ]
  }'
```

### 5.6 `gallery` Multi-Image Gallery

- **Purpose**: Insert a multi-image gallery anywhere in the message body with a specified layout.
- **Required**: Any of `items` / `images` / `urls` (supports array or comma-separated string).
- **Optional**: `layout` = `grid` (two-column grid, default) / `hero` (large lead image + stacked rest) / `stack` (vertical stack with captions).
- **Item Fields**: `url` (alias `src`), `caption` (alias `alt`, ≤ 160 chars).
- **Limits & Policy**: Max **16** images; allows only `http(s)` and `/media/<sha256>.<ext>`, automatically deduplicated; tapping opens a full-screen lightbox with offline caching. No top-level shorthand key; `PATCH` updates must pass the full `blocks` array.

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "camera",
    "title": "Security Snapshots (3)",
    "blocks": [
      {
        "type": "gallery",
        "layout": "stack",
        "items": [
          {"url": "/media/0a1b2c3d.jpg", "caption": "Front Door Cam · 18:02:11"},
          {"url": "/media/4e5f6a7b.jpg", "caption": "Courtyard Cam · 18:02:14"}
        ]
      }
    ]
  }'
```

### 5.7 `html` Sanitized HTML Block

- **Purpose**: Render custom-layout daily briefings, billing statements, and rich tables.
- **Required**: `html` (alias `content`, ≤ 200,000 chars).
- **Optional**: `mode` = `inline` (default) / `sandbox`.
- **Top-Level Shorthand**: Supports top-level `html` or `format: "html"` + `body`, paired with `html_mode` to specify the mode.

#### Dual-Layer Security Allowlist Details

| Security Dimension | Policy |
| --- | --- |
| **`inline` Allowed Tags** | 61 safe semantic and layout tags: `section`, `div`, `h1-h6`, `p`, `span`, `strong`, `em`, `a`, `img`, `table/thead/tbody/tr/th/td`, `ul/ol/li`, `code/pre`, `blockquote`, `details/summary`, etc. |
| **Stripped with Content** | `script`, `noscript`, `iframe`, `object`, `embed`, `applet`, `svg`, `math`, `template`, `textarea`, `title`, `head` |
| **Additional `sandbox` Restrictions** | `form`, `input`, `button`, `select`, `base`, `meta`, `link`, and other interactive/hijacking tags |
| **Safe Inline CSS** | Allows Flex/Grid, spacing, borders, border-radius, font-size, colors; blocks `url(`, `expression(`, `javascript:`, `vbscript:`, `@import`, `behavior:` |
| **`sandbox` Anti-Clickjacking** | Additionally strips `position`, `inset`, `z-index`, `opacity`, `pointer-events`, `top/left/right/bottom`, `transform`, `filter`, `mask` |
| **Links & Images Policy** | Forces `rel="noopener noreferrer"`; under `sandbox`, `<a href>` and `<img src>` allow only public HTTPS URLs; iOS renders inside a JS-disabled `WKWebView` with automatic Dark/Light mode adaptation |

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "billing",
    "title": "Monthly Cloud Bill",
    "blocks": [
      {
        "type": "html",
        "mode": "inline",
        "html": "<section style=\"display:grid;gap:8px;padding:12px;border-radius:12px\"><h3>Monthly Summary</h3><p>Total spend this month: <strong>$48.50</strong>, down 12% vs last month.</p></section>"
      }
    ]
  }'
```

---

## 6. Top-Level Shorthand Keys & `PATCH` / `lite=1` Boundaries

`POST /api/v1/push` and `PUT / PATCH /api/v1/cards/<key>` support 5 top-level shorthand keys, which are automatically merged into `blocks` during normalization:
- `metrics`: merges by `key` if a `metrics` block already exists, otherwise prepends to `blocks`;
- `progress`: replaces an existing `progress` block in place, otherwise appends;
- `bilingual`: appends after deduplication;
- `timeline`: replaces an existing `timeline` block, otherwise appends;
- `html` (or `format="html"` + `body`): appends an `html` block.

### 5.8 Blocks v2: 19 Native Dashboard Visualization Blocks (v1.3.0+)

Designed for server/ops monitoring, AI API quotas, financial quotes, smart home, uptime checks, and personal analytics, Poster introduces **19 pure-native visualization blocks** as a backward-compatible extension under `poster.push.v1` (rendered on iOS using pure SwiftUI `Canvas` / `Path` with zero WebView overhead; older client versions safely ignore them without crashing).

#### Common Optional Metadata (Applies to All v2 Blocks)

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` (≤48) | — | Unique identifier within the card, targeted by `patch_blocks` in `PATCH /api/v1/cards/<key>` |
| `display` | `"both" \| "list" \| "detail"` | `"both"` | Controls whether the block appears on the live cards list page or only inside the detail drawer |
| `surface` | `"card" \| "plain"` | `"card"` | Whether to wrap the block in a rounded Nested Surface container |

#### Quick Reference for All 99 Blocks v2/v3/v4 Types

| Category | `type` | Core Fields | Limits & Features |
| --- | --- | --- | --- |
| **Layout** | `section` | `title` (required), `subtitle?`, `icon?` (SF Symbol/Emoji), `tone?`, `badge?`, `collapsible?` | Colored-icon section header |
| **Layout** | `row` | `items` (exactly 2 child blocks), `ratio?: [w1, w2]` | 2-column proportional Bento layout (nested `row` forbidden; wraps cleanly at large accessibility text sizes) |
| **Layout** | `callout` | `text` (required), `title?`, `icon?`, `tone?` | Semantic callout / alert banner (`text` ≤ 500 chars) |
| **Layout** | `divider` | `label?` (≤32) | Subtle divider line or centered micro-label separator |
| **Gauges & KPIs** | `hero_kpi` | `label`, `value`, `unit?`, `delta?`, `delta_tone?`, `badge?`, `sparkline?` (≤60 pts), `caption?` | Large hero metric + delta pill + inline mini sparkline |
| **Gauges & KPIs** | `stat_grid` | `columns?: 2\|3\|4`, `items: [{label, value, unit?, sub?, tone?}]` | Max 16 items; high-density grid with colored left accent bars |
| **Gauges & KPIs** | `rings` | `style: "single"\|"segmented"\|"concentric"`, `rings: [{label, value, max, tone}]`, `center_text?`, `center_sub?`, `stats?` | 1–4 rings; supports single ring, multi-color segmented ring, and Apple Watch concentric rings with side breakdown |
| **Gauges & KPIs** | `gauge` | `value`, `min?`, `max`, `label?`, `display_value?`, `unit?`, `tone?`, `zones?: [{to, tone}]` | 210° semi-circular dial gauge with up to 5 colored zones |
| **Gauges & KPIs** | `bar_stack` | `segments: [{label, value, display?, tone}]`, `title?`, `total_label?`, `show_legend?` | 1–8 segments in a single stacked proportion bar |
| **Charts & Trends** | `chart` | `kind: "line"\|"area"\|"bar"\|"step"`, `series: [{key, label, tone, values?, metric_key?, latest?}]`, `unit?`, `y_min?`, `y_max?`, `height?`(60–220), `show_grid?`, `x_labels?`, `footer_stats?` | 1–4 series, ≤ 120 points per series; supports sliding-window `append` via `patch_blocks` |
| **Charts & Trends** | `donut` | `items: [{label, value, display?, tone}]`, `title?`, `center_text?`, `center_sub?` | 1–8 category donut chart + side legend |
| **Charts & Trends** | `heatmap` | `levels: number[]` (each cell `0..4`), `columns?`(4–24), `tone?`, `title?`, `legend_min?`, `legend_max?` | Up to 168 cells; GitHub-style activity intensity matrix |
| **Lists & Status** | `table` | `columns: [{label, align?}]`, `rows: [[cell]]` (cell supports string or `{text, tone?, mono?, badge?, dot?, percent?}`) | 2–6 columns, ≤ 25 rows (compact list view shows first 4 rows) |
| **Lists & Status** | `status_strip` | `points: ("ok"\|"warn"\|"down"\|"empty")[]`, `title?`, `uptime?`, `latency?`, `tone?`, `start_label?`, `end_label?` | Up to 60 uptime heartbeat bars; supports `append_point` via `patch_blocks` |
| **Lists & Status** | `node_grid` | `columns?: 2\|3\|4`, `items: [{name, status: "ok"\|"warn"\|"down"\|"idle", value?, sub?}]` | Up to 24 nodes in a status tile matrix |
| **Lists & Status** | `rank_bars` | `items: [{label, value, max?, display?, tone}]`, `title?` | Up to 12 items; ranked list with horizontal proportional background bars |
| **Runtime** | `steps` | `direction?: "horizontal"\|"vertical"`, `items: [{label, status: "done"\|"active"\|"failed"\|"pending", detail?}]` | Up to 8 stage pipeline steps |
| **Runtime** | `log_tail` | `lines: [{ts?, level?: "info"\|"warn"\|"error"\|"debug", text}]`, `title?`, `max_lines?`(3–12) | Up to 30 lines in a dark monospace log terminal; supports `append_lines` via `patch_blocks` |
| **Runtime** | `countdown` | `label`, `target_ts` (Unix seconds or ISO-8601), `mode: "countdown"\|"elapsed"`, `tone?`, `finished_text?` | Client-side 1Hz ticking countdown/elapsed timer with zero network traffic |

---

| Endpoint | Full `blocks` Support | Top-Level Shorthands | Boundary Notes |
| --- | --- | --- | --- |
| `POST /api/v1/push` | All 26 (7 base + 19 v2) | 5 shorthands | Put `gallery`, `markdown`, and all v2 blocks inside `blocks` |
| `PUT /api/v1/cards/<key>` | All 26 (7 base + 19 v2) | 5 shorthands | Fixed `mode=upsert`; replaces the entire card |
| `PATCH /api/v1/cards/<key>` | Full replace when `blocks` passed + **`patch_blocks` targeted by `id`** | 5 shorthands + `timeline_append` | Supports `chart.append`, `log_tail.append_lines`, `status_strip.append_point`, in-place replace, and `remove: true` (including inside `row`) |
| `GET /api/app/messages?lite=1` | `metrics` (top 3 items) + `progress` + up to 2 lightweight v2 preview blocks | — | Remaining blocks and `display:"detail"` blocks are marked `truncated=true`; fetch full item via `GET /api/app/messages/<id>` |

---

## 7. Three Standard Interactive Actions (`actions`, max 8 items)

| `type` | Required | Optional | Aliases / Defaults | URL & Security Policy |
| --- | --- | --- | --- | --- |
| `open_url` | `label`, `url` | `tone` | `type:"url"`, `url→value`; omitted `type` defaults to `open_url`; `tone` defaults to `neutral` | `http(s)` (external open on iOS allows HTTPS only) |
| `copy` | `label`, `value` | `tone` | `value→text`; `value` ≤ 4,000 chars | Copies value to clipboard on tap |
| `webhook` | `label`, `url` | `method`, `tone` | `url→value`; `method` ∈ `GET`/`POST` (default `POST`) | **Public `http(s)` only**; proxied by the server with strict SSRF + DNS Pinning checks |

```json
"actions": [
  {"type": "open_url", "label": "Open Dashboard ↗", "url": "https://grafana.example.com", "tone": "accent"},
  {"type": "copy", "label": "Copy Release ID", "value": "REL-20261214", "tone": "neutral"},
  {"type": "webhook", "label": "Approve Rollout", "url": "https://ci.example.com/api/promote", "method": "POST", "tone": "success"}
]
```

---

## 8. Normalization Rules & Full 7-Block Mixed Example

### 8.1 Silent Normalization of Invalid Input

```json
// Request input
{"blocks": [
  {"type": "kv", "data": {"95": "7.94"}},
  {"type": "progress", "value": 180},
  {"type": "bilingual"},
  {"type": "unknown_block", "text": "ignored"}
]}

// Normalized blocks persisted by the server
[
  {"type": "metrics", "items": [{"key": "95", "label": "95", "value": "7.94", "unit": "", "delta": "", "tone": "accent"}]},
  {"type": "progress", "label": "", "percent": 100, "tone": "accent"}
]
```

### 8.2 Complete 7-Block Mixed Payload Example

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Idempotency-Key: release-v2.4.0-daily" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/release",
    "parent_channel_name": "Ops Monitoring",
    "channel_name": "Canary Release",
    "thread": "Release Digest",
    "title": "v2.4.0 Canary Daily Report",
    "subtitle": "Production Cluster us-east-1",
    "level": "timeSensitive",
    "tone": "accent",
    "tags": ["release", "canary"],
    "copy": "v2.4.0-build.18",
    "blocks": [
      {"type": "markdown", "text": "### Daily Overview\nAll core nodes passed health checks. Details below."},
      {"type": "metrics", "items": [
        {"key": "qps", "label": "Peak QPS", "value": "12,480", "unit": "req/s", "delta": "+8%", "tone": "success"},
        {"key": "err", "label": "Error Rate", "value": "0.02", "unit": "%", "delta": "-0.01%", "tone": "success"}
      ]},
      {"type": "progress", "label": "Canary Rollout", "percent": 75, "status": "3/4 batches", "tone": "accent"},
      {"type": "timeline", "items": [
        {"time": "16:30:00", "title": "Batch 3 Shifted", "text": "75% traffic cutover complete", "tone": "success"}
      ]},
      {"type": "bilingual", "translation": "灰度验证通过，准备全量。", "original": "Canary verified, ready for 100% rollout.", "lang": "en"},
      {"type": "gallery", "layout": "hero", "items": [
        {"url": "https://example.com/dashboard.png", "caption": "Live Monitoring Dashboard"}
      ]},
      {"type": "html", "mode": "inline", "html": "<section style=\"display:grid;gap:8px\"><h4>Release Conclusion</h4><p>All SLO metrics are outperforming baseline.</p></section>"}
    ],
    "actions": [
      {"type": "open_url", "label": "Open Dashboard ↗", "url": "https://grafana.example.com", "tone": "accent"},
      {"type": "copy", "label": "Copy Version", "value": "v2.4.0-build.18"},
      {"type": "webhook", "label": "Promote to 100%", "url": "https://ci.example.com/promote", "method": "POST", "tone": "success"}
    ]
  }'
```

---

## 8. Free-Form `card_layout`, Interactive Stock K-Line & Blocks v3 / v4 (v1.8–v1.10, 106 Total Blocks)

From `v1.8.0` to `v1.10.0`, Poster expanded to **106 native block types** (`max_blocks: 128`):
- **Free-form Live Card Canvas (`card_layout`)**: `mode: "free"`, `header: "standard"|"compact"|"hidden"`, `footer`, `padding`, `span: 1|2|"full"`, `spacing: 0..24`, plus nestable `stack` container and per-block `full_preview` / `height`.
- **Interactive Stock K-Line (`candlestick` / `kline` / `ohlc`)**: Native SwiftUI Canvas with drag crosshair inspection, pinch zoom, `MA`/`EMA`/`BOLL`/`VWAP` overlays, `volume`/`macd`/`rsi` sub-charts, US/CN color schemes, reference lines, markers, and live Tick patching.
- **Blocks v3 (16 blocks)**: `ticker_strip`, `order_book`, `allocation`, `radar`, `spark_list`, `waterfall`, `bullet`, `checklist`, `diff`, `code`, `kv_grid`, `weather`, `flight`, `calendar_grid`, `link_card`, `badges`.
- **Blocks v4 (62 cross-industry blocks across 11 domains)**:
  - Finance (7): `trade_tape`, `position_card`, `market_breadth`, `funding_rate`, `receipt`, `budget_envelope`, `earnings_event`
  - AI/MLOps (6): `token_usage`, `agent_trace`, `model_arena`, `eval_matrix`, `training_loss`, `chat_preview`
  - Ops/DevOps (7): `topology`, `gantt`, `alert_banner`, `cert_expiry`, `pr_card`, `quota_bars`, `incident_card`
  - Advanced Viz (7): `treemap`, `funnel`, `scatter`, `sankey`, `boxplot`, `year_heatmap`, `mirror_bar`
  - Commerce/Logistics (5): `package_tracker`, `order_card`, `price_history`, `inventory_grid`, `coupon_pass`
  - IoT/Energy/EV (6): `thermostat`, `energy_flow`, `battery_pack`, `vehicle_status`, `camera_snapshot`, `sensor_strip`
  - Health/Fitness (5): `vitals_card`, `sleep_stages`, `workout_summary`, `medication_tracker`, `nutrition_macros`
  - Sports/Media (5): `scoreboard`, `audio_player`, `video_card`, `rating_summary`, `leaderboard`
  - Travel/Map/Tickets (4): `map_pin`, `transit_route`, `hotel_booking`, `ticket_qr`
  - Work/Social/Edu (6): `approval_card`, `meeting_card`, `poll_results`, `social_post`, `flashcard`, `kanban_mini`
  - Security/Files/Hero (4): `otp_code`, `file_attachment`, `quote`, `banner`

### Live Card List Preview Whole-Block Slot Packing (No Clipping) & Chrome Rules

Live Card lists use deterministic **whole-block unit packing (`1U ≈ 80pt`, zero mid-block clipping)**:
- **Capacity**: `standard` = **`3U`** (~240pt); `free` = **`4U`** (~320pt, `card_layout.max_preview_units: 1..4`).
- **Component Tiers**: **XL (`4U`)** `candlestick` (solo, clean list view); **L (`3U`)** big `chart`, `radar`, `treemap`, `scatter`, `sankey`, `eval_matrix`, `training_loss`, `topology`, `gantt`, `calendar_grid`, `order_book`; **M (`2U`)** standard dashboard/domain blocks; **S (`1U`)** `ticker_strip`, `badges`, `callout`, `progress`, `countdown`, `otp_code`, `banner`, etc.
- **Chrome & Auto-Collapse**: Title ≤ 2 lines, subtitle ≤ 1 line, 1 status pill + 1 channel pill, compact footer (`time` + `+N`). `completed`, `failed`, and **`stale` (expired)** cards auto-collapse into the Ended section unless `hide_after: -1`.
