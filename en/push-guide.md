---
title: Push Guide & Code Templates
section: Getting Started
prev_title: Wiki Overview & AI Setup
prev_url: ./wiki.html
next_title: Push Schema & Structured Blocks
next_url: ./blocks-reference.html
---

# Push Guide & Code Templates

> **Support & Contact**: For questions regarding usage, deployment, or integration, please email [me@level6.me](mailto:me@level6.me) or open an issue on GitHub: [https://github.com/Level6me/poster](https://github.com/Level6me/poster).

This page covers everything needed to quickly integrate Poster push notifications into any project: selection decisions, AI user-facing noise-reduction guidelines, environment variables and security red lines, minimal short URL and standard JSON calls, zero-dependency multi-language code templates, and an AI integration acceptance checklist.

> **Recommended Entry Point for AI Coding Assistants**: First read the complete plain-text specification [`https://poster.level6.me/llms-full.txt`](https://poster.level6.me/llms-full.txt), and when `POSTER_URL` is configured, probe `GET ${POSTER_URL}/api/v1/schema` to retrieve the exact contract of the target server.

---

## 1. Quick Selection Decisions

Before writing push integration code, choose the most suitable push mode, notification level, and endpoint based on your workload characteristics:

| Use Case | Recommended Mode & Notification Level | Recommended Endpoint | Key Advantages |
| --- | --- | --- | --- |
| One-off event notifications (build finished, order alert, daily report) | Standard message (`kind: "message"`, `level: "active"`) | `POST /api/v1/push` | Preserves full history; supports **26** structured & dashboard content blocks, images, and action buttons |
| **High-frequency feeds / social media / RSS / news streams** | Standard message (`kind: "message"`, **`level: "passive"`** + optional `bilingual` block) | `POST /api/v1/push` | No sound, no screen wake, **excluded from App/Dock red unread badges**, tucked into a top inbox pill without interrupting reading |
| Critical alerts / OTP codes / bypassing Do Not Disturb | Standard message (`level: "timeSensitive"`; add `privacy: true` + `ttl` for sensitive data) | `POST /api/v1/push` | Breaks through Focus modes and channel quiet hours; sensitive content auto-masks on lock screen and self-destructs on expiry |
| Quick scripts / Cron / one-line Webhook alerts | Standard message | `GET / POST /p/<key>/<title>/<body>` | No JSON assembly required; send with a single `curl` command |
| Continuously changing status boards (task progress, market/fuel prices, server load, weather alerts) | Live data card (`kind: "live_card"`, `PATCH` defaults to `notify: false`) | `PUT /api/v1/cards/<card_key>` + `PATCH /api/v1/cards/<card_key>` | Overwrites in place by key without spamming the inbox; supports 1Hz `patch_blocks` partial updates and iOS Dynamic Island |
| Unstable networks requiring retry deduplication | Standard message + idempotency header | `POST /api/v1/push` + `Idempotency-Key` | Server automatically deduplicates by idempotency key without duplicate alerts |

### 1.1 Mandatory AI User-Confirmation & Prompting Checklist (Anti-Spam & UX Red Lines)

If you are an AI bot integrating Poster into a user's project, **you must first align with the user based on their workload characteristics on notification levels, push mode (standard message vs. live card), channel taxonomy, and privacy masking**, and verify the following items:

1. **Silence high-frequency feeds**: Social media (X/Weibo), RSS, news, and high-frequency scrapers should default to `level: "passive"` (silent and excluded from App/Dock badges), elevating to `active` / `timeSensitive` only for special follows or keyword matches to avoid notification bombing.
2. **Prefer live cards for continuously changing data**: Metrics, task progress, market quotes, and countdowns should use `PUT/PATCH /api/v1/cards/<key>` to update in place instead of sending standard messages in a loop.
3. **Distinguish alert levels carefully**: Everyday alerts only need `timeSensitive` to break through Do Not Disturb and Focus modes; `critical` is reserved for catastrophic emergencies and is subject to special iOS entitlement restrictions.
4. **External image anti-tracking note**: The iOS Notification Service Extension (NSE) blocks third-party external image URLs by default to prevent public IP tracking. For reliable lock-screen image display, upload via `POST /api/v1/media` to the same-origin server first, or remind the user to enable external image fetching manually in the App under "Security & Privacy".
5. **Sensitive data masking & self-destruction**: For verification codes, secrets, and billing alerts, proactively recommend adding `privacy: true`, `ttl`, and `copy` (one-tap copy pill, supporting mark-read-on-copy and timed clipboard auto-clear).
6. **Bilingual layout for foreign-language content**: Foreign-language posts/news should use the `bilingual` block; the client supports one-tap switching between bilingual, translated-only, and original-only views.
7. **Rate-limit & aggregation safeguards**: Single-key rate limit defaults to 240 requests/minute, and live card refresh intervals should be `>= 1s`; always attach `Idempotency-Key` on retries/replays; summarize oversized batches into a digest report.
8. **Channel planning & least-privilege sub-keys**: Confirm Level 1/2/3 channel names, icons, and categories first, and recommend that the user create a dedicated sub-key in the App under "Settings → Key Management" scoped to specific channels (comma-separated multi-select supported, e.g., `ops,ci`) with an expiration date, while informing them about configurable channel quiet hours and auto-retention days.

---

## 2. Credential Configuration & Security Red Lines

When integrating any project, **you must follow these 4 rules**:

1. **Inject exclusively via environment variables** (never hardcode real server URLs or keys into source code):
   - `POSTER_URL`: Poster server base URL, e.g. `https://poster.example.com` (no trailing `/`)
   - `POSTER_KEY`: Poster push key, e.g. `pst_xxxxxxxx`
2. **Protect `.env` and repositories**: If writing `.env` locally, verify `.env` is listed in `.gitignore`, and only commit `.env.example` without real secrets to version control.
3. **Redact logs and output**: Never print `POSTER_KEY` or full `/p/<key>/...` URLs containing the key in plaintext logs, terminal output, or exception stack traces.
4. **Timeout and fault isolation**: All push requests must set a reasonable timeout (recommended `5s`–`10s`) and catch exceptions so network jitter never blocks or crashes the main business workflow.

### Authentication Methods (First Option Recommended)

| Authentication Method | Applicable Endpoints | Example |
| --- | --- | --- |
| `Authorization: Bearer <POSTER_KEY>` | All `/api/v1/*` endpoints (most recommended) | `-H "Authorization: Bearer $POSTER_KEY"` |
| `X-Poster-Key: <POSTER_KEY>` | `/api/v1/*` and `/api/app/*` | `-H "X-Poster-Key: $POSTER_KEY"` |
| URL path parameter `/p/<POSTER_KEY>/...` | Minimal short URL entry point only | `https://poster.example.com/p/$POSTER_KEY/Title/Body` |

---

## 3. Send Your First Push in 5 Seconds

### Method A: Minimal Short URL (`/p/<key>/...`)

Supports 1–3 path segments (`<body>` / `<title>/<body>` / `<title>/<subtitle>/<body>`) plus standard query parameters:

```bash
curl -G "${POSTER_URL}/p/${POSTER_KEY}/Deploy%20Complete/Production%20release%20succeeded" \
  --data-urlencode "channel=ops/deploy" \
  --data-urlencode "level=timeSensitive" \
  --data-urlencode "copy=v2.4.0" \
  --data-urlencode "url=https://ops.example.com/deploy/240"
```

### Method B: Standard Structured JSON Push (`POST /api/v1/push`)

```bash
curl -X POST "${POSTER_URL}/api/v1/push" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Idempotency-Key: deploy-20261214-01" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/gateway",
    "parent_channel_name": "Ops Monitoring",
    "parent_channel_icon": "🛠️",
    "channel_name": "API Gateway",
    "channel_icon": "⚡",
    "channel_color": "accent",
    "thread": "Production Release",
    "title": "API Gateway Release Complete",
    "subtitle": "Primary cluster rolling upgrade finished",
    "level": "timeSensitive",
    "tags": ["Release", "Gateway"],
    "metrics": [
      {"key": "qps", "label": "Current QPS", "value": "12480", "unit": "req/s", "delta": "+8%", "tone": "success"},
      {"key": "err", "label": "Error Rate", "value": "0.02", "unit": "%", "delta": "-0.01%", "tone": "success"}
    ],
    "actions": [
      {"type": "open_url", "label": "View Dashboard", "url": "https://grafana.example.com", "tone": "accent"},
      {"type": "copy", "label": "Copy Version", "value": "v2.4.0"}
    ]
  }'
```

### Method C: Upload a Screenshot and Push (Two-Step Flow)

```bash
# 1. Upload local image to obtain /media/<sha256>.png path (supports PNG/JPEG/WebP/GIF, <= 5MB)
MEDIA_URL=$(curl -fsS -X POST "${POSTER_URL}/api/v1/media" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -F "file=@./report.png" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['url'])")

# 2. Send rich-media message (iOS client caches offline automatically)
curl -fsS -X POST "${POSTER_URL}/api/v1/push" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"channel\":\"ops\",\"title\":\"Daily Inspection Screenshot\",\"image\":\"${MEDIA_URL}\"}"
```

---

## 4. Zero-Dependency Multi-Language Code Templates

All templates below have **zero third-party dependencies**, **built-in timeout and silent degradation**, and **idempotency header support**, ready to copy directly into any project.

### 4.1 Python (Standard Library `urllib`, Python 3.9+)

```python
import hashlib
import json
import logging
import os
import urllib.request
from typing import Any

logger = logging.getLogger(__name__)


def send_poster(
    title: str,
    body: str = "",
    *,
    channel: str = "default",
    level: str = "active",
    idempotency_key: str | None = None,
    timeout: float = 8.0,
    **extra: Any,
) -> bool:
    """Send a Poster push; logs and returns False if credentials are missing or network errors occur, without blocking the main flow."""
    base_url = os.getenv("POSTER_URL", "").strip().rstrip("/")
    push_key = os.getenv("POSTER_KEY", "").strip()
    if not base_url or not push_key:
        logger.warning("Poster POSTER_URL / POSTER_KEY not configured, skipping push")
        return False

    payload: dict[str, Any] = {
        "channel": channel,
        "title": title,
        "body": body,
        "level": level,
        **extra,
    }
    raw = json.dumps(payload, ensure_ascii=False).encode("utf-8")
    headers = {
        "Authorization": f"Bearer {push_key}",
        "Content-Type": "application/json; charset=utf-8",
    }
    if idempotency_key:
        headers["Idempotency-Key"] = idempotency_key
    else:
        headers["Idempotency-Key"] = hashlib.sha256(raw).hexdigest()[:32]

    req = urllib.request.Request(
        f"{base_url}/api/v1/push",
        data=raw,
        headers=headers,
        method="POST",
    )
    try:
        with urllib.request.urlopen(req, timeout=timeout) as resp:
            return 200 <= resp.status < 300
    except Exception as exc:
        logger.warning("Poster push failed: %s", exc)
        return False
```

### 4.2 Node.js / TypeScript (Native `fetch`, Node 18+)

```javascript
export async function sendPoster({
  title,
  body = "",
  channel = "default",
  level = "active",
  idempotencyKey,
  timeoutMs = 8000,
  ...extra
}) {
  const baseUrl = (process.env.POSTER_URL || "").trim().replace(/\/+$/, "");
  const pushKey = (process.env.POSTER_KEY || "").trim();
  if (!baseUrl || !pushKey) {
    console.warn("[poster] POSTER_URL / POSTER_KEY not configured, skipping push");
    return false;
  }

  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), timeoutMs);
  try {
    const headers = {
      Authorization: `Bearer ${pushKey}`,
      "Content-Type": "application/json",
    };
    if (idempotencyKey) headers["Idempotency-Key"] = idempotencyKey;

    const resp = await fetch(`${baseUrl}/api/v1/push`, {
      method: "POST",
      headers,
      body: JSON.stringify({ channel, title, body, level, ...extra }),
      signal: controller.signal,
    });
    return resp.ok;
  } catch (err) {
    console.warn("[poster] Push failed:", err?.message || err);
    return false;
  } finally {
    clearTimeout(timer);
  }
}
```

### 4.3 Go (Standard Library `net/http`)

```go
package notify

import (
	"bytes"
	"context"
	"encoding/json"
	"net/http"
	"os"
	"strings"
	"time"
)

func SendPoster(ctx context.Context, payload map[string]any, idempotencyKey string) error {
	baseURL := strings.TrimRight(strings.TrimSpace(os.Getenv("POSTER_URL")), "/")
	pushKey := strings.TrimSpace(os.Getenv("POSTER_KEY"))
	if baseURL == "" || pushKey == "" {
		return nil
	}
	raw, err := json.Marshal(payload)
	if err != nil {
		return err
	}
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, baseURL+"/api/v1/push", bytes.NewReader(raw))
	if err != nil {
		return err
	}
	req.Header.Set("Authorization", "Bearer "+pushKey)
	req.Header.Set("Content-Type", "application/json")
	if idempotencyKey != "" {
		req.Header.Set("Idempotency-Key", idempotencyKey)
	}
	client := &http.Client{Timeout: 8 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	return nil
}
```

### 4.4 Shell Script (`curl` + Safe JSON Encoding)

```bash
poster_push() {
  local title="$1"
  local body="${2:-}"
  local channel="${3:-ops}"
  local level="${4:-active}"

  if [ -z "${POSTER_URL:-}" ] || [ -z "${POSTER_KEY:-}" ]; then
    echo "[poster] POSTER_URL / POSTER_KEY not set, skipping push" >&2
    return 0
  fi

  local payload
  payload=$(python3 -c 'import json,sys; print(json.dumps({"channel":sys.argv[1],"title":sys.argv[2],"body":sys.argv[3],"level":sys.argv[4]}, ensure_ascii=False))' "$channel" "$title" "$body" "$level")

  curl -fsS --max-time 8 -X POST "${POSTER_URL%/}/api/v1/push" \
    -H "Authorization: Bearer ${POSTER_KEY}" \
    -H "Content-Type: application/json" \
    -d "$payload" >/dev/null \
    || echo "[poster] Push failed (ignored so main workflow continues)" >&2
}
```

### 4.5 GitHub Actions Integration Example

{% raw %}
```yaml
- name: Notify Poster
  if: always()
  run: |
    curl -fsS --max-time 10 -X POST "${{ secrets.POSTER_URL }}/api/v1/push" \
      -H "Authorization: Bearer ${{ secrets.POSTER_KEY }}" \
      -H "Idempotency-Key: gh-${{ github.run_id }}-${{ github.run_attempt }}" \
      -H "Content-Type: application/json" \
      -d "{
        \"channel\": \"dev/ci\",
        \"parent_channel_name\": \"Dev Pipeline\",
        \"channel_name\": \"CI Build\",
        \"thread\": \"${{ github.repository }}\",
        \"title\": \"Workflow ${{ job.status }}\",
        \"subtitle\": \"${{ github.workflow }} #${{ github.run_number }}\",
        \"level\": \"${{ job.status == 'failure' && 'timeSensitive' || 'active' }}\",
        \"tone\": \"${{ job.status == 'failure' && 'danger' || 'success' }}\",
        \"url\": \"${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}\"
      }"
```
{% endraw %}

---

## 5. AI Integration Acceptance Checklist

If you are an AI coding assistant, verify all 6 items below after completing Poster integration in any project before handing off:

1. **Credential isolation**: Read only from `POSTER_URL` and `POSTER_KEY` environment variables; never hardcode or log real keys in source code, tests, or output; update `.env.example` and verify `.env` is in `.gitignore`.
2. **Fault tolerance & timeout**: Push requests use a `<= 10s` timeout and exception handling; skip silently when offline or unconfigured so the main flow is never interrupted.
3. **Noise control & appropriate levels**: Choose between standard messages vs. live cards and set appropriate notification levels (high-frequency news/social feeds default to `passive` without badge counts; ongoing statuses update in place via live cards; retries carry `Idempotency-Key`).
4. **Channel & rich-media compliance**: Configure clear `channel` names (recommended `parent/child` structure such as `ops/alerts`, `social/x/ai`) along with `parent_channel_name` / `channel_name` / icons; handle or explicitly advise the user on external images and sensitive content.
5. **Verification & self-testing**: If `POSTER_URL` and `POSTER_KEY` are configured in the current environment, send a live test push and confirm `200 OK`; if not configured, pass syntax and unit tests and clearly inform the user which two environment variables to populate.
6. **Clear reporting & security advice**: Concisely list modified file paths, push trigger conditions, target channels, notification levels, and required environment variables, and recommend issuing a dedicated sub-key scoped to specific channels and expiration in the App.
