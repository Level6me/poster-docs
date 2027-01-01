---
title: Wiki Overview & AI Setup
section: Getting Started
next_title: Push Guide & Code Templates
next_url: ./push-guide.html
---

# Poster Technical Wiki Overview

**Poster** is a lightweight, self-hosted personal push notification and live data card system built around a native **iOS client** and the proprietary **`poster.push.v1`** push protocol. The server is open-sourced on GitHub under the **Apache-2.0** license ([Level6me/poster](https://github.com/Level6me/poster)). It runs on a single-process **Uvicorn + Starlette async ASGI + SQLite WAL** architecture with zero heavy dependencies like Redis or message queues, supporting millisecond-level **APNs (RFC 9180 HPKE end-to-end encrypted)** / zero-thread SSE real-time delivery, **106 native blocks** with free-form Live Card canvases (`card_layout`), 3-level automatic channel categorization, and per-key multi-mailbox isolation.

---

## One-Line Prompt for AI Auto-Integration

Send this single-line prompt to any AI coding assistant (you can append your specific push requirements at the end):

```text
Read https://poster.level6.me/llms.txt and integrate Poster push notifications into the current project according to the specification.
```

> **AI Plain-Text Entry Points**: [`/llms.txt`](./llms.txt) (concise overview & anti-spam guidelines) · [`/llms-full.txt`](./llms-full.txt) (single-file complete integration specification with zero HTML noise, ideal for any AI Agent to fetch in one pass).

---

## Documentation Directory

### 1. Getting Started
1. **[Wiki Overview & AI Setup](./wiki.html)** (This page): System positioning, one-line AI integration prompt, and full-site documentation map.
2. **[Push Guide & Code Templates](./push-guide.html)**: Push mode selection decisions, environment variables and security red lines, sending your first push in 5 seconds, zero-dependency templates for Python / Node.js / Go / Shell / GitHub Actions, and AI integration acceptance checklist.

### 2. Protocol & Blocks
3. **[Push Schema & Structured Blocks](./blocks-reference.html)**: Complete technical reference for `poster.push.v1` + **Blocks v2/v3/v4**—data model layers, all top-level fields and aliases, 4 notification levels (`level`), 9 semantic tones (`tone`), **106 native blocks** across 11 industries (7 basic + 21 v2 including `stack` and interactive `candlestick` stock K-line + 16 v3 + 62 v4), 3 interactive actions (`actions`), and the HTML sanitization allowlist.
4. **[3-Level Channels & Live Cards](./channels-cards.html)**: Automatic creation and metadata backfill for Level 1/2/3 channel hierarchies (`parent_channel_*`, `channel_*`), live card lifecycle (`card_mode` / `card_state` / `stale_after` / `ends_in` / `hide_after`, auto-collapse of expired/completed/failed cards), `PUT / PATCH / DELETE` and **`patch_blocks` per-block 1Hz incremental refresh**, free-form `card_layout`, zero-clip `3U`/`4U` slot-packed list previews, and interactive stock K-lines.
5. **[Push & HTTP API Reference](./api-reference.html)**: All push ingestion endpoints, minimal short URLs `/p/<key>/...`, `Idempotency-Key` deduplication, media upload and retrieval, schema probe, client & admin APIs `/api/app/*` & `/api/admin/devices` (including per-device APNs forward counts), and response/error code troubleshooting table.

### 3. Architecture & Security
6. **[Core Architecture & Data Model](./architecture.html)**: Server module layers, per-key multi-mailbox isolation mechanism, SQLite WAL + FTS5 `trigram` full-text index, complete database table schemas, and multi-level category statistics rollup rules.
7. **[Realtime Push, APNs & SSE](./realtime.html)**: Native iOS APNs HTTP/2 connections with **RFC 9180 HPKE end-to-end encryption**, automatic ES256 JWT rotation, 4KB payload auto-trimming strategy, NSE offline decryption & rich media pre-caching, direct-connected Home/Lock Screen widgets, persistent Outbox retry & per-device APNs forward counts, silent revocation and badge sync, SSE `Last-Event-ID` reconnect catch-up, and channel quiet hours.
8. **[Security Architecture & Best Practices](./security.html)**: Four-tier authentication boundaries, device proof (`device_id` + `device_secret`) anti-hijacking, session revocation and global sign-out, trusted reverse proxy configuration, dual-stage outbound Webhook SSRF + DNS Pinning protection, rich text & HTML sanitization, and burn-after-reading media.

### 4. Deployment & Operations
9. **[Deployment, Env Vars & FAQ](./deployment.html)**: Hardened Docker Compose deployment, local Python execution, Nginx / Caddy HTTPS reverse proxy (including zero-buffering SSE tuning), SQLite WAL online hot backup and recovery, complete environment variable reference table, and frequently asked troubleshooting questions.
