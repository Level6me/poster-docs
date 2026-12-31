---
title: 3-Level Channels & Live Cards
section: Protocol & Blocks
prev_title: Push Schema & Structured Blocks
prev_url: ./blocks-reference.html
next_title: Push & HTTP API Reference
next_url: ./api-reference.html
---

# 3-Level Channels & Live Cards

Poster natively supports **automatic 3-level parent-child channel categorization** and **in-place silently refreshable Live Data Cards (`live_card`)**, ideal for neatly organizing high-volume project notifications by domain and linking rapidly changing status boards to the iOS Dynamic Island.

---

## 1. 3-Level Channel Hierarchy & Auto-Categorization

Poster's channel table maintains up to **three hierarchy levels (Level 1 → Level 2 → Level 3)** via `parent_id`, automatically creating missing channels upon receiving a push.

### 1.1 Two Declaration Formats

#### Method 1: Slash-Separated Path (Recommended)
Separate parent and child channels directly with `/` in `channel`, while providing parent and child display names, icons, and semantic colors:

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/prod",
    "parent_channel_name": "Ops Monitoring",
    "parent_channel_icon": "🛠️",
    "parent_channel_color": "indigo",
    "channel_name": "Production Cluster",
    "channel_icon": "https://cdn.example.com/icons/k8s.png",
    "channel_color": "danger",
    "title": "Node Memory Alert",
    "body": "node-03 memory usage reached 92%. Please investigate.",
    "level": "timeSensitive"
  }'
```

#### Method 2: Separate `subchannel` Field (Also Compatible with Minimal Short URLs)

```bash
curl -G "https://poster.example.com/p/pst_your_push_key/CI%20Build%20Complete/main%20branch%20tests%20passed" \
  --data-urlencode "channel=dev" \
  --data-urlencode "subchannel=ci" \
  --data-urlencode "channel_icon=🚀"
```

### 1.2 Hierarchy Aggregation & Icon Protection Rules

1. **Automatic statistics rollup**: When querying the channel list, a parent channel's `unread`, `total`, and `live_cards` automatically aggregate itself and all descendant subchannels, while preserving direct counts (`direct_unread`, `direct_total`, `direct_live_cards`).
2. **Drill-down queries & batch mark-read**: Filtering message streams, thread streams, executing mark-all-read, or clearing by scope on a parent channel automatically covers all multi-level subchannels beneath it.
3. **Default name/icon auto-backfill & lock protection**:
   - `channel_name` / `channel_icon` / `parent_channel_name` / `parent_channel_icon` sent in a push are automatically backfilled when creating a channel or while the channel still uses default placeholder metadata;
   - If the user has manually edited and locked the icon in the iOS client (`icon_locked = 1`), subsequent pushes will not overwrite it unless `"channel_icon_force": true` is explicitly passed.
4. **Quiet-hours inheritance**: Subchannels without their own `quiet_start` / `quiet_end` automatically inherit the quiet hours of their parent channel.
5. **Cascade deletion**: Deleting a parent channel cascades to delete all descendant subchannels as well as all messages, live cards, and history under them.

---

## 2. Live Data Card (`live_card`) Full Lifecycle

Unlike standard messages, live data cards use **`card_key`** as their unique primary key (`UNIQUE(owner_key_id, card_key)` per mailbox), refreshing continuously in place without generating duplicate inbox entries and excluded from unread counts by default.

### 2.1 Two Card Modes (`card_mode`)

| `card_mode` | Use Case | Client Badge | Auto-Transition Rules |
| --- | --- | --- | --- |
| **`persistent`** *(Default)* | Always-on monitoring boards (fuel prices, stock quotes, server load, weather) | Green "Live" | Continuously displayed; if `stale_after` is set and expires without updates, automatically derives a `stale` indicator |
| **`process`** | Bounded-duration process tasks (CI builds, image syncs, batch imports, weather alert countdowns) | Blue "Progress" | Automatically transitions to `completed` upon reaching `100%` or `ends_at`, and automatically collapses into the "Completed" section per `hide_after` |

### 2.2 Card State & Auto-Hide Controls

| Field | Description |
| --- | --- |
| `card_state` | `live` (in progress) / `paused` / `completed` / `failed` |
| `state_label` | Custom short status label (<= 24 chars, e.g., `Market Closed`, `Delivered`, `Release Complete`) |
| `stale_after` | Seconds; displays a "Stale Data" state if no new push arrives within this window |
| `ends_at` / `ends_in` | Scheduled completion time for process cards (Unix timestamp, ISO-8601, or relative seconds `ends_in`) |
| `hide_after` | Auto-hide delay in seconds after a process card finishes (default `0` collapses immediately; `-1` never auto-hides) |
| `complete_ttl` | Seconds after reaching a terminal state before the card is permanently purged from the database |

> **Restore to active**: Sending another `PATCH` with `"card_state": "live"` (or pushing `ends_at` into the future) on a completed/hidden card immediately restores it to visible and clears the old end timestamp.

### 2.3 Refresh Rate Specification (Sender-Driven · 1-Second Minimum Interval)

- **Refresh cadence is controlled by the sender**: Different live cards can choose their own push cadence based on real needs (e.g., `1–5s` for market quotes/build progress, `10–60s` for service monitoring, hourly for fuel prices/weather) without extra business-level throttling imposed by the client.
- **Protocol minimum refresh interval is `1 second` (1 req/sec/card)**: Continuous `PATCH` updates faster than `1 second` automatically coalesce onto the latest frame at a `1-second` cadence to prevent excessive mobile redraws and battery drain; critical state transitions (such as `live → completed / failed`) and newly created cards take effect immediately with zero delay.

### 2.4 Per-Block Incremental Updates (`patch_blocks`) & Bento List Surfacing

Combined with **Blocks v2 (99 native visualization & cross-industry blocks (v2/v3/v4))**, live cards are no longer limited to single metric tiles—the list view natively renders up to 6 visual blocks directly as nested Bento sub-cards (automatically skipping `display: "detail"`), while tapping opens the detail drawer showing all sections.

In 1Hz high-frequency monitoring scenarios, there is no need to resend the entire `blocks` array on every `PATCH`—simply submit **`patch_blocks`** to target updates by `block.id`:

- **Chart sliding-window append**: `{"id": "net-eth0", "append": {"up": 6.7, "down": 5.5}, "latest": {"up": "6.7 K/s", "down": "5.5 K/s"}}` (automatically keeps the latest 120 points)
- **Terminal log append**: `{"id": "deploy-log", "append_lines": [{"ts": "11:32:01", "level": "info", "text": "healthy"}]}` (automatically keeps the latest 30 lines)
- **Heartbeat strip append**: `{"id": "api-up", "append_point": "ok", "uptime": "99.98%", "latency": "28 ms"}` (automatically keeps the latest 60 cells)
- **In-place field replacement / block removal**: Overwrite any field of a matching `id` block directly (including nested blocks inside `row`), or pass `{"id": "...", "remove": true}` to remove it dynamically.

---

## 3. Complete Real-World Scenario Examples

### Scenario A: Market / Fuel Price Always-On Live Board (Auto Trend Sparkline + Threshold Alert)

```bash
# 1. Create a pinned live card (PUT enforces kind=live_card, mode=upsert)
curl -X PUT "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "market/oil",
    "parent_channel_name": "Market Watch",
    "channel_name": "Fuel Prices",
    "title": "Gasoline Price Board",
    "pinned": true,
    "stale_after": 86400,
    "metrics": [
      {"key": "92", "label": "92# Octane", "value": "7.45", "unit": "CNY/L", "tone": "accent"},
      {"key": "95", "label": "95# Octane", "value": "7.94", "unit": "CNY/L", "tone": "danger"}
    ]
  }'

# 2. Scheduled silent refresh (defaults to notify=false without waking lock screen; auto-appends history trend points)
curl -X PATCH "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "metrics": {"95": {"value": "7.88", "delta": "-0.06", "tone": "success"}},
    "timeline_append": {"title": "Scheduled Adjustment", "text": "95# Gasoline lowered to 7.88 CNY/L", "tone": "success"}
  }'

# 3. Explicitly pass notify=true + level=timeSensitive when crossing an alert threshold to trigger a lock-screen alert
curl -X PATCH "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "notify": true,
    "level": "timeSensitive",
    "summary": "95# Gasoline dropped below 7.80 CNY alert line",
    "metrics": {"95": {"value": "7.76", "delta": "-0.12", "tone": "success"}}
  }'
```

### Scenario B: Process Task Progress Card + Surface v2 Widget Projection

```bash
# 1. Start a process task and remotely launch Dynamic Island & Live Activity via surface.live_activity="start"
curl -X PUT "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/ci",
    "title": "Prod Cluster Release #42",
    "card_mode": "process",
    "ends_in": 600,
    "hide_after": 300,
    "pinned": true,
    "summary": "Building container image",
    "progress": {"label": "Release Pipeline", "percent": 25, "status": "1/4 Building Image", "tone": "accent"},
    "surface": {
      "live_activity": "start",
      "template": "progress",
      "icon": "shippingbox.fill",
      "compact_trailing": "25%"
    }
  }'

# 2. Advance progress in the background (updates iOS Dynamic Island, lock-screen Live Activity & widgets in place; dismisses 30s after completion)
curl -X PATCH "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "card_state": "completed",
    "summary": "All nodes rolling upgrade completed",
    "progress": {"percent": 100, "status": "4/4 Completed", "tone": "success"},
    "state_label": "Live",
    "surface": {"live_activity": "end", "dismiss_after": 30},
    "notify": true
  }'

# 3. Manually revoke the card if needed
curl -X DELETE "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key"
```

### Scenario C: Blocks v2 Multi-Section Monitoring Live Board (Bento + 1Hz Per-Block Append)

```bash
# 1. Create a Bento live board with 3-ring CPU load + segmented ring + dual-line NIC chart + detail-view disk table
curl -X PUT "https://poster.example.com/api/v1/cards/server-node-01" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/servers",
    "title": "node-01.example.com",
    "subtitle": "2C 1.1G · Linux",
    "pinned": true,
    "blocks": [
      {"type": "section", "title": "CPU", "icon": "cpu", "tone": "accent", "badge": "2 C"},
      {
        "type": "rings",
        "id": "ring-cpu",
        "style": "segmented",
        "center_text": "16%",
        "rings": [
          {"label": "System", "value": 7.4, "max": 100, "tone": "warning"},
          {"label": "User", "value": 5.7, "max": 100, "tone": "danger"},
          {"label": "I/O", "value": 2.8, "max": 100, "tone": "success"}
        ],
        "stats": [
          {"label": "System", "value": "7.4%", "tone": "warning"},
          {"label": "User", "value": "5.7%", "tone": "danger"},
          {"label": "I/O", "value": "2.8%", "tone": "success"},
          {"label": "Idle", "value": "83.8%", "tone": "neutral"}
        ]
      },
      {"type": "section", "title": "Disk Partitions", "icon": "internaldrive", "tone": "warning", "display": "detail"},
      {
        "type": "table",
        "id": "disk-tbl",
        "display": "detail",
        "columns": [{"label": "Name"}, {"label": "Used", "align": "trailing"}, {"label": "Size", "align": "trailing"}, {"label": "Used %", "align": "trailing"}],
        "rows": [[{"text": "/dev/sda2", "mono": true}, {"text": "9 G", "mono": true}, {"text": "21 G", "mono": true}, {"text": "44%", "percent": 44, "tone": "success"}]]
      },
      {"type": "section", "title": "NIC eth0", "icon": "network", "tone": "indigo"},
      {
        "type": "chart",
        "id": "net-eth0",
        "kind": "area",
        "height": 100,
        "unit": "KB/s",
        "y_min": 0,
        "series": [
          {"key": "up", "label": "UP ↑", "tone": "success", "latest": "6.7 K/s", "values": [0.2, 0.4, 6.2, 3.1, 6.7]},
          {"key": "down", "label": "DOWN ↓", "tone": "accent", "latest": "5.5 K/s", "values": [0.1, 0.3, 2.8, 2.1, 5.5]}
        ]
      }
    ]
  }'

# 2. Ultra-light 1Hz incremental refresh: update only the CPU ring and append 1 sample point to the NIC chart
curl -X PATCH "https://poster.example.com/api/v1/cards/server-node-01" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "patch_blocks": [
      {"id": "ring-cpu", "center_text": "21%", "rings": [{"label": "System", "value": 9.1, "max": 100, "tone": "warning"}, {"label": "User", "value": 8.4, "max": 100, "tone": "danger"}, {"label": "I/O", "value": 3.5, "max": 100, "tone": "success"}]},
      {"id": "net-eth0", "append": {"up": 8.2, "down": 6.1}, "latest": {"up": "8.2 K/s", "down": "6.1 K/s"}}
    ]
  }'
```

### Live Card List Preview Whole-Block Slot Packing (No Clipping) & Chrome Rules

Live Card lists use deterministic **whole-block unit packing (`1U ≈ 80pt`, zero mid-block clipping)**:
- **Capacity**: `standard` = **`3U`** (~240pt); `free` = **`4U`** (~320pt, `card_layout.max_preview_units: 1..4`).
- **Component Tiers**: **XL (`4U`)** `candlestick` (solo, clean list view); **L (`3U`)** big `chart`, `radar`, `treemap`, `scatter`, `sankey`, `eval_matrix`, `training_loss`, `topology`, `gantt`, `calendar_grid`, `order_book`; **M (`2U`)** standard dashboard/domain blocks; **S (`1U`)** `ticker_strip`, `badges`, `callout`, `progress`, `countdown`, `otp_code`, `banner`, etc.
- **Chrome & Auto-Collapse**: Title ≤ 2 lines, subtitle ≤ 1 line, 1 status pill + 1 channel pill, compact footer (`time` + `+N`). `completed`, `failed`, and **`stale` (expired)** cards auto-collapse into the Ended section unless `hide_after: -1`.
