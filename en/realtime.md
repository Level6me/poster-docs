---
title: Realtime Push, HPKE E2E APNs & SSE
section: Architecture & Security
prev_title: Core Architecture & Data Model
prev_url: ./architecture.html
next_title: Security Architecture & Best Practices
next_url: ./security.html
---

# Realtime Push, APNs End-to-End Encryption & SSE

Poster Server maintains two low-latency delivery channels: **native iOS APNs (HTTP/2 with RFC 9180 HPKE end-to-end encryption)** and **SSE realtime event streams**, combining offline push privacy, Home Screen widgets, and millisecond in-app live card sync.

---

## 1. Native iOS APNs & End-to-End Encryption (RFC 9180 HPKE)

### 1.1 Architecture: Server Encrypts → Relay Blind-Forwards → Device Decrypts Offline
- **Zero-config default (built-in APNs relay + automatic HPKE E2E)**: Set `POSTER_DOMAIN` (or even deploy on a private LAN/NAS). The server defaults to the built-in official APNs relay without requiring an Apple Developer account or `.p8` key. Once the iOS app registers its device public key, the self-hosted server encrypts alert payloads per device before forwarding—**neither the relay nor Apple can read plaintext content**.
- **Direct `.p8` mode / APNs off**: Provide `POSTER_APNS_KEY_PATH` or `POSTER_APNS_KEY_P8` to connect directly to Apple HTTP/2 (ES256 JWT rotated every 45 minutes), or set `POSTER_APNS_RELAY_URL=off` to disable APNs completely.

### 1.2 Cryptography & Key Lifecycle (Sanitized Overview)
- **Standard Ciphersuite**: **RFC 9180 HPKE Base Mode** (`DHKEM(X25519, HKDF-SHA256) + HKDF-SHA256 + AES-256-GCM`), `info = poster-apns-e2e-v1`, `AAD = poster-e2e-v1|{kid}|alert` to prevent tampering or downgrade attacks.
- **Private key never leaves the device**: iOS 17+ generates a per-device `X25519` key pair stored solely in the shared App + NSE Keychain access group (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`, excluded from cloud backups), keeping the 2 most recent rotated keys for in-flight messages. Only the 32-byte raw public key and `kid` are uploaded to your own server.
- **Per-device encryption & 4KB budget**: Each device receives a distinct ciphertext encrypted with its own public key. Inner plaintext JSON is safely trimmed to `<= 2700` bytes before sealing so the Base64url outer envelope always stays under Apple's `4096`-byte limit.
- **Sanitized outer envelope example**:
  ```json
  {
    "aps": {
      "alert": { "title": "Poster", "body": "New message" },
      "mutable-content": 1,
      "badge": 2,
      "sound": "default"
    },
    "poster": {
      "v": 2,
      "e2e": 1,
      "alg": "hpke-x25519-sha256-aes256gcm",
      "kid": "k_a1b2c3d4e5f6",
      "enc": "<base64url-32B-ephemeral-key>",
      "ct": "<base64url-aes256gcm-ciphertext>"
    }
  }
  ```

### 1.3 Transparent Privacy Boundary
| Data Category | Visible to Relay / APNs? | Details |
| --- | --- | --- |
| Title, subtitle, body, channel, `thread-id`, message ID, `card_key`, `copy` OTP, tag, URLs & media paths | **No (inside HPKE ciphertext)** | Only the target device's Keychain private key can decrypt |
| APNs device routing token, send timestamp/frequency, badge count, sound/interruption level, ciphertext size bucket (≤ 4KB) | **Yes (required by APNs transport)** | Required for routing; relay never logs plaintext, rotates IP hash salt daily, and prunes unique telemetry entries after 7 days |

### 1.4 Policy Controls & LAN / NAS Compatibility
- **`POSTER_APNS_E2E_MODE`**:
  - `auto` (default): automatically encrypts for devices that uploaded a public key while keeping older clients compatible;
  - `strict`: enforces encryption and strictly refuses plaintext fallback if a key is missing or encryption fails;
  - `off`: disables E2E encryption.
- **Offline `<1ms` decryption**: iOS NSE decrypts locally using native `CryptoKit.HPKE`, restoring title, body, channel thread grouping, one-tap copy, and unread widget updates—**even if your self-hosted server sits on a private LAN/NAS without a public domain**.
- **Lock-screen privacy & anti-tracking**: Even after local decryption, `privacy: true` messages and local "Hide Lock-Screen Preview" settings stay masked and skip image downloads; external third-party images remain blocked by default in NSE to prevent IP tracking.

### 1.5 Why Remote Live Activities / Dynamic Island Were Removed
- Apple does not allow NSE to intercept or decrypt `apns-push-type: liveactivity` pushes, making remote Live Activity payloads impossible to end-to-end encrypt through a relay.
- To ensure **zero plaintext business data transits the relay**, remote Live Activities / Dynamic Island pushes are disabled by default (`POSTER_APNS_LIVE_ACTIVITY_ENABLED=0`, relay `ALLOW_LIVE_ACTIVITY=0`) and removed from the iOS client.
- **In-app Live Cards** and **Home Screen / Lock Screen Widgets** sync directly with your own server (no relay plaintext) and remain 100% available.

### 1.6 Home Screen & Lock Screen Widgets (Surface v2)
Push Live Cards via `PUT/PATCH /api/v1/cards/<card_key>` and Poster automatically derives unified Surface v2 projections (`progress`, `kpi`, `timer`, `status` templates + 5 states + mini sparklines/status strips) for `PosterCardWidget` (`systemSmall` / `systemMedium` / `systemLarge`) and `PosterUnreadWidget` (`accessoryCircular` / `Rectangular` / `Inline`), synced directly with your server.

### 1.7 Persistent Outbox, Per-Device APNs Counts, Silent Retract & Badge Policy
- **Persistent Outbox & Per-Device Forward Counts (`v1.7.2`–`v1.10.3`)**: Transient `429`/`5xx`/network failures retry via lightweight `delivery_outbox` (`5s → 30s → 120s`, default `600s` TTL). Cumulative per-device delivery totals (`push_sent_count` / `push_failed_count`) are persisted in `devices` and displayed in Web Admin `/admin` → Devices (`APNs 转发` column).
- **E2E Notification Tap Deep-Link**: Tapping an HPKE-encrypted notification unwraps the routing payload locally in `<1ms` via the shared Keychain private key (no plaintext leaves the device) and navigates directly to the target message or Live Card (auto-fetching uncached cards from the server).
- Deleting a message sends a silent `background` push (`content-available: 1`) to retract stale banners and update the badge.
- Unread badges count `active` and higher messages while automatically excluding `passive` silent feeds.

---

## 2. SSE Realtime Stream (`GET /api/app/stream`)

- Mailbox-scoped fan-out by `owner_key_id`, 15s `: ping` heartbeat, `Last-Event-ID` incremental delta replay (`resync` fallback when out of window), `TCP_NODELAY`, weak `ETag` (`304`), and fast `gzip`.
- Events: `connected`, `message_new`, `message_update`, `message_delete`, `card_patch`, `channel_update`, `badge_sync`.

---

## 3. Channel Quiet Hours

Each channel supports independent `quiet_start` / `quiet_end` (`HH:MM`, overnight supported, evaluated in server `TZ`). During quiet hours, `active` messages downgrade to `passive`, while `timeSensitive` and `critical` alerts break through.
