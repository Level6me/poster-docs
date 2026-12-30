---
title: Security Architecture & Best Practices
section: Architecture & Security
prev_title: Realtime Push, APNs & SSE
prev_url: ./realtime.html
next_title: Deployment, Env Vars & FAQ
next_url: ./deployment.html
---

# Security Architecture & Best Practices

The Poster server follows a **"Secure by Default, Least Privilege, Defense in Depth"** design philosophy, covering authentication boundaries, device attestation, trusted proxies, outbound SSRF protection, rich-text HTML sanitization, and burn-after-read media protection end-to-end.

---

## 1. Four-Tier Authentication Model & Mailbox Isolation

| Caller Identity | Credential Form | Visible Data Scope | Permitted Operations |
| --- | --- | --- | --- |
| **Push Caller** | `Authorization: Bearer <pst_key>` / `X-Poster-Key` / URL `<key>` | Scoped strictly to that key (and optional `channel_scope`) | Push messages, update/retract live cards, upload media |
| **Standard Device Client** | `X-Poster-Key: <pst_key>` | Scoped strictly to this key's mailbox (`owner_key_id`) | Read/write mailbox messages/live cards/channels, manage own device subscriptions, issue sub-keys |
| **Passkey / Admin Session** | Native iOS/iPadOS Passkey + Web console Passkey (auto-enabled when `POSTER_DOMAIN` is set; since `v1.4.15`, Web fallback redirect pages and token-exchange endpoints have been completely removed) or optional password session | All mailboxes belonging to the personal account (admins have global management and invite code privileges, with strict isolation across tenant master keys) | Read/write mailboxes, multi-device session management, create/revoke invite codes, global configuration |
| **Passwordless Public Access** | No credentials (requires explicit `POSTER_ALLOW_PUBLIC=1`) | Default mailbox only | **Read-only by default** (write endpoints return 403 unless `POSTER_ALLOW_PUBLIC_WRITES=1` is explicitly enabled) |

### 1.1 Sub-Key Least Privilege (Multi-Channel `channel_scope` + Expiration `expires_at`)
Create dedicated sub-keys for each external integration (CI, scrapers, monitors, scripts) and restrict `channel_scope` and expiration (`expires_in_days` / `expires_at`) whenever appropriate:
- Supports a single channel or a **comma-separated list of channels** (e.g., `ops,ci`); scoping to a parent channel automatically covers its sub-channels;
- If a project leaks its key, it can only write to the scoped channels and **cannot modify or delete messages or live cards in other channels**;
- Expired keys fail automatically (`401`) and can also be revoked immediately with one tap in the client.

### 1.2 Device Binding Anti-Hijacking (`device_id` + `device_secret`)
- When a new device calls `POST /api/v1/register`, the server generates a high-entropy `device_secret` and persists only its hash in `push_keys.device_secret_hash`.
- Subsequent attempts to re-bind a new APNs Token using the same `pst_` key must present the original `device_id` and `device_secret`, preventing an attacker who leaked only a push key from hijacking the receiving device.

### 1.3 Session Revocation & Global Force-Logout
- A single sign-out adds the token to the `revoked_tokens` blacklist;
- Calling `POST /api/app/auth/revoke-all` increments the global `session_epoch`, immediately invalidating all existing management sessions.

---

## 2. Reverse Proxies & `POSTER_TRUSTED_PROXIES`

When deploying behind Nginx / Caddy / OpenResty, **you must configure `POSTER_TRUSTED_PROXIES`** (for example, `127.0.0.1,172.16.0.0/12`):
- The server trusts `X-Forwarded-For` and `X-Forwarded-Proto` headers only when the immediate peer matches this allowlist;
- If left unconfigured, all proxy headers are ignored, causing:
  1. The server to misidentify HTTPS requests as plain HTTP and omit the `Secure` flag on login cookies;
  2. All external visitors to share the reverse proxy's IP, causing login and push rate-limit token buckets to collide.

---

## 3. Outbound Webhook SSRF Protection & DNS Pinning

When the server proxies a message's `webhook` interactive action (`POST /api/app/actions/webhook`), it enforces a three-step safeguard:

1. **Scheme Validation**: Allows only public `http` / `https`; blocks non-web schemes such as `file://` and `gopher://`.
2. **Full DNS Resolution & Private Network Blocking**: Resolves all A / AAAA records for the target host and blocks loopback (`127.0.0.0/8`, `::1`), RFC1918 private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), link-local and cloud metadata addresses (`169.254.169.254`), reserved ranges, and IPv4-mapped IPv6 addresses.
3. **DNS Pinning**: Once validated, opens the socket directly to the verified IP while preserving SNI and the `Host` header, eliminating DNS Rebinding attacks.

> **Warning**: Never enable `POSTER_ALLOW_PRIVATE_WEBHOOKS` in production.

---

## 4. Rich Text & HTML Block Sanitization

- **Dual-Layer HTML Allowlist**:
  - Completely strips high-risk tags along with their contents: `script`, `iframe`, `object`, `embed`, `svg`, `math`, `template`, `head`, `title`, etc.;
  - `inline` mode retains only 61 safe layout/typography tags and allowlisted CSS properties, stripping `url(`, `expression(`, `javascript:`, and `@import`;
  - `sandbox` mode additionally strips `form`/`input`/`button` and clickjacking CSS (`position`/`z-index`/`opacity`/`pointer-events`/`transform`), while supporting email-safe `<head><style>`, `rgb()/rgba()`, and safe table attributes; links and images allow public HTTPS only;
  - The iOS client always renders HTML inside a JavaScript-disabled `WKWebView` and loads local offline media via a custom `WKURLSchemeHandler`.

---

## 5. Media Files & Privacy Protection

- **Capability URLs**: `/media/<sha256>.<ext>` uses unenumerable content hashes with `Cache-Control: private, no-store` response headers to prevent caching by CDNs or shared proxies.
- **Lock-Screen Masking & Zero Client Footprint**: Passing `"privacy": true` masks the lock-screen alert as "Private Message", disables NSE origin fetches and lock-screen attachments, and excludes the item from Widgets and Spotlight (remote APNs alerts use RFC 9180 HPKE end-to-end encryption by default so neither the relay nor Apple can read plaintext, and remote Live Activities are disabled). iOS "Security & Privacy" also provides **biometric App Lock, background blur privacy shield, system-native timed clipboard clearing, disabling local caching for private messages, external link domain confirmation, notification external-image anti-tracking, and one-tap sign-out of all other devices**.
- **Server-Side Burn-After-Read**: Setting `POSTER_MEDIA_BURN_AFTER_READ_SECONDS` (e.g., `300`) deletes the media file from server disk 5 minutes after the iOS notification extension downloads and persists it into the local offline store—achieving "zero server retention, permanent offline readability on mobile".
- **Least-Privilege Host & Container**: The container defaults to `read_only: true` root filesystem, non-root `uid=1000`, `cap_drop: [ALL]`, and `no-new-privileges:true`. Keep `.p8` private keys at `chmod 400`.
