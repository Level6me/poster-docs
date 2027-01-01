---
title: Push & HTTP API Reference
section: Protocol & Blocks
prev_title: 3-Level Channels & Live Cards
prev_url: ./channels-cards.html
next_title: Core Architecture & Data Model
next_url: ./architecture.html
---

# Push & HTTP API Reference

The Poster server provides three clearly separated groups of HTTP APIs:
- **Push & Open APIs (`/api/v1/*`, `/p/*`)**: Authenticated via push key (`Authorization: Bearer <PUSH_KEY>`, `X-Poster-Key: <PUSH_KEY>`, or short URL path parameter).
- **Client App APIs (`/api/app/*`)**: Used by the native iOS client and integration scripts; supports `X-Poster-Key` (mailbox view) or an admin session token (global admin view).
- **Health & Schema Probes (`/health`, `/api/v1/schema`)**: Unauthenticated public endpoints.

---

## 1. Push Ingestion & Live Card Endpoints

| Method & Path | Description |
| --- | --- |
| `POST /api/v1/push` | Standard JSON rich-text/structured push entry point; supports `Idempotency-Key` header and inbound `Content-Encoding: gzip` compressed request bodies |
| `GET / POST /p/<key>/<body>` | Minimal 1-segment path push |
| `GET / POST /p/<key>/<title>/<body>` | Minimal 2-segment path push |
| `GET / POST /p/<key>/<title>/<subtitle>/<body>` | Minimal 3-segment path push; all short URLs support standard query/JSON parameters (`channel`/`subchannel`/`copy`/`auto_copy`/`icon`/`image`/`url`/`level`/`ttl`/`delay`/`silent`/`card_mode`/`ends_in`/`hide_after`, etc.) |
| `PUT /api/v1/cards/<card_key>` | Create or overwrite a live data card (enforces `mode=upsert`, `kind=live_card`) |
| `PATCH /api/v1/cards/<card_key>` | Incrementally update a live card in place: deep-merges `metrics` by `key`, supports **`patch_blocks` targeted updates/appends for charts and logs by `block.id`**, appends `timeline_append`, and defaults to `notify=false` for silent updates |
| `DELETE /api/v1/cards/<card_key>` | Revoke and delete a live card by `card_key` (dispatches a silent revocation push to clear lock-screen banners) |
| `DELETE /api/v1/messages/<id_or_card_key>` | Revoke and delete a standard message by message ID or `card_key` |

### Idempotent Push Mechanism (`Idempotency-Key`)

When calling `POST /api/v1/push`, you can include the `Idempotency-Key: <any unique string>` header:
- If `card_key` is not explicitly provided in the body, the server automatically derives `idem-<sha256(Idempotency-Key)[:32]>` as the `card_key`;
- Network retries carrying the same `Idempotency-Key` perform an idempotent upsert via `UNIQUE(owner_key_id, card_key)`, preventing duplicate messages and repeat alerts.

---

## 2. Device Registration, Media Upload & Schema Probe Endpoints

| Method & Path | Auth | Description |
| --- | --- | --- |
| `POST /api/v1/register` | Self-service (no login) | Zero-login device registration: automatically issues/reuses a `pst_` key, binds an APNs token, and returns a one-time `device_secret` and device session token |
| `POST /api/v1/media` | Push Key | Upload images (PNG/JPEG/WebP/GIF/AVIF, `<= 5MB` per file); supports `multipart/form-data`, raw binary stream, and JSON Base64; deduplicates by SHA-256 and returns `/media/<sha256>.<ext>` (rate-limited responses include `Retry-After`) |
| `GET /media/<id>` | Capability URL | Fetch uploaded media (`Cache-Control: private, no-store`; if burn-after-reading is enabled, expiry countdown starts on first read) |
| `GET /api/v1/schema` | Unauthenticated | Returns the machine-readable complete JSON contract for `poster.push.v1` |
| `GET /health` | Unauthenticated | Service health check returning `{"status":"ok","version":...,"schema_version":1}` |

---

## 3. Client App APIs (`/api/app/*`)

### 3.1 Authentication & Sessions

| Method & Path | Description |
| --- | --- |
| `GET /api/app/auth/status` | Query current authentication mode, whether login is required, and current session role |
| `POST /api/app/auth/login` | Log in with `POSTER_ADMIN_PASSWORD` to obtain an admin session (HttpOnly Cookie + Bearer Token) |
| `POST /api/app/auth/refresh` | Renew the current valid session token |
| `POST /api/app/auth/logout` | Log out and revoke the current token |
| `POST /api/app/auth/revoke-all` | Increment global `session_epoch` to invalidate all historical admin sessions at once |
| `GET / POST / DELETE /api/app/auth/invites[/<id>]` | Admin list active invites, generate a 15-minute one-time registration invite code, or revoke immediately |

### 3.2 Data Queries & Realtime Stream

| Method & Path | Description |
| --- | --- |
| `GET /api/app/bootstrap` | First-screen aggregate endpoint (`include_feed=1&limit=30`), returning `channels`, `devices`, `keys`, `unread`, `apns`, `settings`, `mailbox`, and the initial batch of messages/live cards in one request (live cards preserve full block structures; supports `ETag` / `304` conditional caching) |
| `GET /api/app/stream` | SSE realtime event stream (supports `Last-Event-ID` reconnect catch-up) |
| `GET /api/app/messages` | Paginated message query supporting `channel` (passing a parent category automatically includes all descendant subchannels), `thread`, `tag`, `kind`, `unread=1`, `starred=1`, `read_later=1`, `include_hidden=1`, `q` (FTS5 full-text and multi-term Chinese substring search), `limit`, `offset`, `lite=1` (short messages `<=600` chars skip trimming and return full body directly), and `ETag` / `304` conditional caching |
| `GET /api/app/messages/batch` | Batch-fetch up to 20 full message bodies (`?ids=1,2,3`), enabling silent client prefetch for instant 0ms detail rendering |
| `GET /api/app/threads` | Query message streams grouped by topic thread (returns `is_thread`, `count`, `unread`, `latest`) |
| `GET /api/app/messages/<id>` | Fetch a single complete message (including untrimmed `blocks`, `body`, `history`; supports `ETag` / `304`) |
| `GET /api/app/cards` | Fetch all live data cards (supports `ETag` / `304`) |
| `GET /api/app/channels` | Fetch channel list and multi-level hierarchy statistics (including `parent_id`, `icon_locked`, aggregated `unread`/`total`/`live_cards`, and direct counts `direct_unread`) |
| `GET /api/app/devices` | Fetch currently visible device subscriptions (includes `e2e_enabled`, `last_push_ok_at`, `last_push_status`, `push_sent_count`, `push_failed_count`, `apns_sent_count`, `apns_failed_count`) |
| `GET /api/admin/devices` | Admin view of all device subscriptions and cumulative per-device **APNs forward** success/failure counts (displayed in Web Admin `/admin` → Devices) |
| `GET /api/app/keys` | Fetch push keys along with actual channel/message counts grouped by `sent_key_id` (device view returns only its own key) |

### 3.3 Write Operations & Management Endpoints

| Method & Path | Description |
| --- | --- |
| `POST /api/app/messages/<id>/(read\|unread\|star\|pin\|read-later)` | Toggle read/unread/starred/pinned/read-later state on a single message, returning authoritative `unread` and `channels` |
| `POST /api/app/messages/read-all` | Mark all messages as read (optionally scoped by `channel`; passing a parent channel marks all subchannels read) |
| `DELETE /api/app/messages/<id_or_key>` | Delete a message or live card |
| `POST /api/app/channels` / `DELETE /api/app/channels/<id>` | Create/update a channel (supports `parent_id`, Emoji/image icon, `icon_locked`, quiet hours, retention days) or cascade-delete a channel and all its contents |
| `POST /api/app/channels/batch-delete` | Batch-delete multiple channels and their subchannels/contents (fast chunked cleanup; accepts `ids` array) |
| `POST /api/app/channels/<id>/clear` | Clear contents of a channel and its multi-level subchannels by `scope` (`all` / `inbox` / `live_cards`), returning `{ok, channel, scope, deleted, unread, channels}` |
| `POST /api/app/devices` / `PUT / DELETE /api/app/devices/<id>` | Register/update/delete APNs device subscriptions |
| `POST /api/app/devices/live-activity` / `live-activity/start-token` / `live-activity/unregister` | (Legacy compatibility only; remote Live Activity push removed in v1.6.0+ for zero-plaintext HPKE E2E) |
| `POST /api/app/devices/<id>/test` / `POST /api/app/push-test` | Send a device/pipeline diagnostic test push (rate-limited to 5 requests per 30 seconds) |
| `POST /api/app/keys` / `DELETE /api/app/keys/<id>` | Create (supports comma-separated multi-channel `channel_scope` and optional `expires_in_days`/`expires_at`) or revoke a push key |
| `POST /api/app/actions/webhook` | Server-proxied execution of a message's `webhook` interactive action (enforces public-network SSRF + DNS Pinning checks) |

---

## 4. Response Example & Error Code Quick Reference

### Successful Write Response (`POST /api/v1/push`)

```json
{
  "ok": true,
  "id": 1024,
  "card_key": "ops-deploy-42",
  "channel": "ops.deploy",
  "kind": "message"
}
```

### Common Error Codes

| HTTP Status | Common Cause | Troubleshooting |
| --- | --- | --- |
| `400 Bad Request` | Invalid JSON syntax, empty content, or unsupported image format | Verify request body is a valid UTF-8 JSON object |
| `401 Unauthorized` | Missing or invalid `POSTER_KEY` | Check `Authorization: Bearer <POSTER_KEY>` or `X-Poster-Key` |
| `403 Forbidden` | Sub-key `channel_scope` does not allow target channel, or public passwordless mode blocks writes | Verify sub-key allowed scope or log in to an admin session |
| `413 Payload Too Large` | Request body or uploaded media exceeds limit (`<= 5MB` per image) | Compress image and upload via `POST /api/v1/media` before referencing |
| `429 Too Many Requests` | Token-bucket rate limit triggered | Switch high-frequency monitoring to `PATCH /api/v1/cards/<key>` and throttle/coalesce updates |
