---
title: Core Architecture & Data Model
section: Architecture & Security
prev_title: Push & HTTP API Reference
prev_url: ./api-reference.html
next_title: Realtime Push, APNs & SSE
next_url: ./realtime.html
---

# Core Architecture & Data Model

The Poster server adopts a **single-process multithreaded HTTP + SQLite WAL** architecture with zero external heavy middleware dependencies such as Redis or message queues. Resident memory footprint is typically under 60MB, purpose-built for reliable long-term self-hosting by individuals and small teams.

---

## 1. Server Module Layers

| Core Module | Responsibilities |
| --- | --- |
| **CLI Entry Layer** | Reads environment variables, initializes the database and background scheduler, and listens for exit signals for graceful shutdown |
| **HTTP Protocol & Routing Layer** | Request routing, key and session authentication, token-bucket rate limiting, and SSE long-lived stream dispatching |
| **Business Orchestration Layer** | Push persistence, live card `upsert`/`patch`, delayed/scheduled delivery, media lifecycle cleanup, multi-mailbox isolated queries, and async push dispatch |
| **Protocol Normalization Engine** | `poster.push.v1` single source of truth: top-level and block field sanitization, alias mapping, dual-layer HTML allowlist sanitization, and APNs 4KB payload construction |
| **Storage & Search Layer** | SQLite WAL thread-local connection pool, idempotent schema migrations, and FTS5 `trigram` full-text index maintenance |
| **APNs Push Client** | Native HTTP/2 persistent connections, ES256 JWT (auto-rotated every 45 minutes), Dynamic Island HPKE E2E APNs delivery, and automatic invalid-token cleanup |
| **Secure Outbound Client** | Unified Webhook outbound proxy with built-in public-network SSRF blocking and DNS Pinning (mitigating DNS Rebinding) |

---

## 2. Per-Key Multi-Mailbox Isolation Mechanism

Poster achieves native multi-device and multi-tenant isolation through the model **"One `pst_` Key = One Isolated Mailbox"**:

1. **Self-service registration**: When the iOS client adds a server for the first time, `POST /api/v1/register` automatically issues a unique `pst_` key along with a one-time device proof `device_secret`.
2. **Write isolation**: Incoming push requests are attributed to the corresponding `owner_key_id` via the key. Different mailboxes may reuse identical `card_key` values (enforced by `UNIQUE(owner_key_id, card_key)`) without interfering with each other.
3. **Read & SSE isolation**: Client read endpoints and `/api/app/stream` carry `X-Poster-Key`; the server strictly filters queries by `owner_key_id` and routes SSE events exclusively to that mailbox. Standard device views never expose other mailboxes' data or global server settings.
4. **Global admin view**: Logging in with `POSTER_ADMIN_PASSWORD` grants an admin session (`is_admin = true`) with global visibility and management across all mailboxes, keys, devices, and system settings.

---

## 3. SQLite WAL & Database Schema

The database enables `PRAGMA journal_mode=WAL` (concurrent reads and writes never block each other) and builds an FTS5 `trigram`-based full-text search virtual table (natively supporting fast search across 3+ character Chinese substrings and English fragments, covering titles, summaries, bodies, and structured block text).

| Table | Primary Purpose | Key Columns & Constraints |
| --- | --- | --- |
| `push_keys` | Push keys & mailbox registry | `id` (PK), `name`, `token` (UNIQUE), `channel_scope`, `device_secret_hash`, `last_used_at` |
| `messages` | Messages & live data cards | `id` (PK), `owner_key_id`, `kind` (`message`/`live_card`), `card_key`, `channel`, `thread`, `title`, `subtitle`, `summary`, `body`, `blocks_json`, `actions_json`, `history_json`, `images_json`, `level`, `tone`, `is_read`, `starred`, `pinned`, `privacy`, `revision`, `expires_at`; `UNIQUE(owner_key_id, card_key)` |
| `messages_fts` | FTS5 `trigram` full-text virtual table | Indexes `title, subtitle, summary, body, tags, thread` (with `contentless_delete=1` to bound size) |
| `channels` | Multi-level channels & quiet hours | `id` (PK), `parent_id` (up to 3 levels), `name`, `icon` (Emoji or image URL, max 512 chars), `icon_locked`, `color`, `quiet_start`, `quiet_end`, `retention_days`, `show_in_inbox`, `sort_order` |
| `devices` | Push device subscriptions | `id` (PK), `owner_key_id`, `channel_type`, `endpoint` (UNIQUE), `apns_token`, `apns_env`, `bundle_id`, `device_id`, `subscribed_channels`, `muted`, `active` |
| `live_activities` | Dynamic Island token bindings | Binds `(owner_key_id, card_key, apns_token, apns_env, bundle_id)` for background lock-screen live progress updates |
| `scheduled_pushes` | Scheduled/delayed delivery queue | Persists payloads with `delay` / `schedule_at` so pending deliveries survive restarts |
| `settings` | System KV settings | System-level configuration and `session_epoch` |
| `revoked_tokens` | Revoked session token blocklist | Supports single-session logout and `revoke-all`; auto-purged after 90 days |

---

## 4. Multi-Level Categories & Statistics Rollup Rules

- **Up to 3 hierarchy levels (Level 1 → Level 2 → Level 3)**: Tree-structured parent-child relationships via `channels.parent_id`, disallowing 4th-level nesting and circular references.
- **Statistics rollup & drill-down queries**: `unread` / `total` / `live_cards` returned for a parent channel by `GET /api/app/channels` and `bootstrap` automatically aggregate itself plus all descendant subchannels while retaining direct counts (`direct_unread` / `direct_total` / `direct_live_cards`). Filtering message streams, thread streams, or marking all read on a parent channel automatically covers all subchannels.
- **Cascade deletion & scoped clearing**: Deleting a channel cascades to delete all descendant subchannels and all messages, live cards, and card histories beneath them; clearing a channel supports granular `scope` filtering (`all` / `inbox` / `live_cards`).
- **Quiet-hours inheritance**: Subchannels without their own `quiet_start` / `quiet_end` automatically inherit the quiet hours of their parent channel.

---

## 5. Single-Instance Boundaries & SSE Concurrency Benchmarks

- **Single-process, single-instance design (`uvicorn --workers 1`)**: SQLite's single-writer model, the in-process `SSEHub`, and in-memory rate limiters are designed for single-node self-hosting. Multi-worker or multi-replica deployments sharing one SQLite file are not supported.
- **Connection cap & reproducible benchmark (`tools/bench_sse.py`)**: `SSEHub` enforces a default anti-DoS cap of `512` concurrent connections (configurable). On a 2 vCPU Linux / Python 3.12 host, 500 concurrent SSE clients connect in `0.90s` (`+32.5 MiB` RSS, P99 broadcast `74.6ms`); scaling to 1,000 clients adds **zero extra threads** (`+53.0 MiB` RSS, `100%` delivery across 5,000 events, P99 `152.0ms`).
- **Backup & recovery**: Zero-downtime hot backups use SQLite's Online Backup API; disconnected clients automatically replay missed events via `Last-Event-ID` against `sync_events.seq`.
