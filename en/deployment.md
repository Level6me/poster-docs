---
title: Deployment, Env Vars & FAQ
section: Deployment & Operations
prev_title: Security Architecture & Best Practices
prev_url: ./security.html
---

# Deployment, Environment Variables & FAQ

This page covers one-click automated installation, Docker Compose production deployment, local Python execution, HTTPS reverse proxy tuning (including zero-buffering SSE), SQLite WAL hot backup and restore, the complete environment variables reference, and common troubleshooting FAQs for the open-source Poster server ([Level6me/poster](https://github.com/Level6me/poster), Apache-2.0 License).

---

## 0. One-Click Install & Minimal Deployment (Recommended · Domain Only)

Published on PyPI ([`poster-server`](https://pypi.org/project/poster-server/)). To deploy, **you only need to provide your server domain `POSTER_DOMAIN`**: passwordless Passkey authentication, common trusted reverse proxy subnets, Web Push VAPID, and the official zero-knowledge APNs relay are all enabled automatically with no manual secrets or Apple `.p8` certificates required:

```bash
# Option A: One-line run via uv / uvx (Recommended)
uv tool install poster-server
POSTER_DOMAIN=poster.example.com poster   # Start server
poster invite                             # Generate a one-time Passkey invite code
uv tool upgrade poster-server             # Upgrade to latest version

# Try without installing
POSTER_DOMAIN=poster.example.com uvx poster-server

# Option B: One-click daemonized deployment script (supports docker / systemd / uv / pm2, with automatic SQLite hot backup on update)
curl -fsSL https://raw.githubusercontent.com/Level6me/poster/main/deploy.sh | bash -s -- install --domain poster.example.com

# Common operations commands after installation
poster update     # Auto hot-backup DB + pull upgrade + health check
poster status
poster logs
poster backup
poster uninstall
```

---

## 1. Docker Compose Production Deployment

The Poster container ships with strict security hardening enabled by default:
- Non-root execution (`uid=1000 / gid=1000`)
- Read-only root filesystem (`read_only: true`) with a `64m` in-memory `/tmp`
- All Linux capabilities dropped (`cap_drop: [ALL]`) and privilege escalation disabled (`no-new-privileges:true`)
- `512m` memory limit, `128` PID limit, and automatic `/health` probe every 30 seconds

### Step 1: Prepare Data Directory Permissions

> **Required**: Because the container runs as `uid=1000`, the host `./data` directory must be owned by `1000:1000`, otherwise the container startup self-check will exit immediately.

```bash
mkdir -p ./data
sudo chown -R 1000:1000 ./data
# If enabling direct native iOS APNs, place your .p8 key and tighten permissions
chmod 400 ./data/apns_auth_key.p8
```

### Step 2: Configure `.env`

```dotenv
# Host bind address (keep 127.0.0.1 behind a reverse proxy)
POSTER_BIND_HOST=127.0.0.1
POSTER_BIND_PORT=8095

# Admin password (strongly recommended with a high-entropy random value when exposed externally)
POSTER_ADMIN_PASSWORD=replace_with_high_entropy_random_password

# Required behind a reverse proxy: trusted proxy IPs or CIDRs
POSTER_TRUSTED_PROXIES=127.0.0.1,172.16.0.0/12

# Native iOS APNs configuration (Optional)
POSTER_APNS_KEY_PATH=/data/apns_auth_key.p8
POSTER_APNS_KEY_ID=YOUR_10_CHAR_KEY_ID
POSTER_APNS_TEAM_ID=YOUR_10_CHAR_TEAM_ID
POSTER_APNS_BUNDLE_ID=com.example.poster.ios
POSTER_APNS_USE_SANDBOX=0
POSTER_APNS_CRITICAL_ALERTS=0

# Media storage & auto-cleanup policy (Optional)
POSTER_MEDIA_MAX_MB=1024
POSTER_MEDIA_TTL_SECONDS=0
POSTER_MEDIA_BURN_AFTER_READ_SECONDS=0
```

### Step 3: Start & Verify Health

```bash
docker compose up -d --build
docker compose logs -f poster
curl -s http://127.0.0.1:8095/health
```

---

## 2. Running Locally with Python (Development / Bare Metal)

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

export POSTER_HOST=127.0.0.1
export POSTER_PORT=8095
export POSTER_DB_PATH=./data/poster.db
export POSTER_ADMIN_PASSWORD=your_strong_password

python3 -m poster
```

> When `POSTER_HOST` is not a loopback address and `POSTER_ADMIN_PASSWORD` is unset, the server refuses to start unless `POSTER_ALLOW_PUBLIC=1` is explicitly configured.

---

## 3. HTTPS Reverse Proxy Configuration (With Zero-Buffering SSE)

Production iOS clients require HTTPS. Pay attention to two key settings when configuring your reverse proxy:
1. Forward `X-Forwarded-For` and `X-Forwarded-Proto`, and configure `POSTER_TRUSTED_PROXIES` in `.env`;
2. Disable proxy buffering and increase the read timeout for the long-lived SSE endpoint `/api/app/stream`.

### Nginx / OpenResty Example

```nginx
server {
    listen 443 ssl http2;
    server_name poster.example.com;

    ssl_certificate     /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;
    client_max_body_size 12m;

    location = /api/app/stream {
        proxy_pass http://127.0.0.1:8095;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
        add_header X-Accel-Buffering no;
    }

    location / {
        proxy_pass http://127.0.0.1:8095;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Caddy Example

```caddyfile
poster.example.com {
    reverse_proxy 127.0.0.1:8095 {
        flush_interval -1
    }
}
```

---

## 4. Online Hot Backup & Restore

### Online Consistent Hot Backup (SQLite WAL)

```bash
sqlite3 ./data/poster.db ".backup './backup-poster-$(date +%Y%m%d).db'"
tar -czf "./backup-media-$(date +%Y%m%d).tar.gz" -C ./data media
```

### Restore Procedure

```bash
docker compose down
cp ./backup-poster-YYYYMMDD.db ./data/poster.db
rm -f ./data/poster.db-wal ./data/poster.db-shm
tar -xzf ./backup-media-YYYYMMDD.tar.gz -C ./data
sudo chown -R 1000:1000 ./data
docker compose up -d
```

---

## 5. Complete Environment Variables Reference

### 5.1 Basic Listening, Logging & Storage

| Variable | Default | Description |
| --- | --- | --- |
| `POSTER_DOMAIN` | empty | **Only recommended setting**: server access domain (e.g., `poster.example.com`); auto-enables passwordless Passkey sign-in, trusted proxy subnets, and the official APNs relay |
| `POSTER_APNS_RELAY_URL` | `https://poster-apns.012343210.xyz/v1/apns` | Built-in official zero-knowledge APNs relay allowing pushes to the official iOS App without a `.p8` cert; set to `off` to disable, or automatically switches to direct Apple delivery when a local `.p8` is configured |
| `POSTER_HOST` | `0.0.0.0` | HTTP server bind address |
| `POSTER_PORT` | `8095` | HTTP server listen port |
| `POSTER_BIND_HOST` | `127.0.0.1` | Docker Compose host port-mapping bind address |
| `POSTER_BIND_PORT` | `8095` | Docker Compose host mapped port |
| `POSTER_DB_PATH` | `./data/poster.db` | SQLite database path; `media/` is stored automatically alongside it |
| `POSTER_DEFAULT_PUSH_KEY` | auto-generated `pst_...` | Default push key created on initial database initialization |
| `POSTER_PUSH_RATE_LIMIT` | `240` | Max write operations per 60 seconds per valid push key |
| `POSTER_MEDIA_RATE_LIMIT` | `600` | Max media uploads per 60 seconds per authenticated key/session (returns `429` + `Retry-After` when exceeded) |
| `POSTER_LOG_LEVEL` | `INFO` | Log level (`DEBUG` / `INFO` / `WARNING` / `ERROR`) |
| `TZ` | `Asia/Shanghai` | Server timezone used as the reference for channel Quiet Hours |

### 5.2 Authentication & Network Security

| Variable | Default | Security Level | Description |
| --- | --- | --- | --- |
| `POSTER_ADMIN_PASSWORD` | empty | **Recommended in prod** | Admin password; server refuses non-loopback startup if unset (unless public mode is explicitly enabled) |
| `POSTER_TRUSTED_PROXIES` | empty | **Required behind proxy** | Comma-separated trusted proxy IPs / CIDRs controlling the `X-Forwarded-*` trust boundary |
| `POSTER_ALLOW_PUBLIC` | empty | Enable with caution | Set to `1` to allow listening on external interfaces without an admin password |
| `POSTER_ALLOW_PUBLIC_WRITES` | empty | **Disabled by default** | In public mode, anonymous write endpoints return 403 unless set to `1` |
| `POSTER_ALLOW_PRIVATE_WEBHOOKS` | empty | **Dangerous flag** | Bypasses outbound DNS private-network blocking; **strictly forbidden in production** |
| `POSTER_ALLOW_LEGACY_SESSION_TOKENS` | empty | Disabled by default | Temporary compatibility flag for legacy two-part session tokens only |

### 5.3 Native iOS APNs Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `POSTER_APNS_KEY_ID` | empty | Apple Developer 10-character Auth Key ID |
| `POSTER_APNS_TEAM_ID` | empty | Apple Developer 10-character Team ID |
| `POSTER_APNS_BUNDLE_ID` | empty | iOS main App Bundle ID |
| `POSTER_APNS_KEY_PATH` | `/data/apns_auth_key.p8` | Path to `.p8` EC P-256 private key (`chmod 400` recommended) |
| `POSTER_APNS_KEY_P8` | empty | Inline `.p8` PEM text (supports `\n` escapes); takes precedence over `POSTER_APNS_KEY_PATH` |
| `POSTER_APNS_USE_SANDBOX` | `0` | Default APNs environment (`1` sandbox / `0` production; per-device reported `apns_env` takes priority at registration) |
| `POSTER_APNS_CRITICAL_ALERTS` | `0` | Set to `1` if entitled for Apple Critical Alerts; otherwise downgrades to `time-sensitive` |

### 5.4 Media Storage & Cleanup Policy

| Variable | Default | Description |
| --- | --- | --- |
| `POSTER_MEDIA_MAX_MB` | `1024` | Maximum disk usage (MB) for `media/`, evicting least-recently-accessed files when exceeded; `0` means unlimited |
| `POSTER_MEDIA_TTL_SECONDS` | `0` | Maximum media retention in seconds before automatic cleanup; `0` means unlimited |
| `POSTER_MEDIA_BURN_AFTER_READ_SECONDS` | `0` | Burn-after-read: deletes the server source file N seconds after first read |

---

## 6. Frequently Asked Questions (FAQ)

### Q1: Docker exits immediately with `/data is not writable by uid 1000`
The host `./data` directory is not owned by `1000:1000`. Run `sudo chown -R 1000:1000 ./data` and restart the container.

### Q2: The client stays stuck on "Reconnecting" or misses realtime updates
Nginx/OpenResty defaults to `proxy_buffering on` and a 60s read timeout, which buffers chunks and drops SSE connections repeatedly. Disable `proxy_buffering` and set `proxy_read_timeout 3600s;` for `location = /api/app/stream` as shown above.

### Q3: iOS pushes are not delivered or logs show `BadDeviceToken`
1. Check the device registration environment (Xcode Debug uses Sandbox; TestFlight / App Store use Production);
2. Verify `POSTER_APNS_BUNDLE_ID` matches the iOS app's actual Bundle ID exactly;
3. Verify the `.p8` private key is owned by `1000:1000` with `400` permissions.

### Q4: Certain blocks or HTML tags in `blocks` do not appear
1. Check whether `gallery` or `markdown` was placed at the top level (neither has a top-level shorthand and both must be inside `blocks`);
2. Check whether both `translation` and `original` in `bilingual` are empty, or whether a boolean was passed for `progress.percent`;
3. Check whether `<script>` / `<iframe>` / `<svg>` or `position`/`url(` CSS was stripped by the security allowlist;
4. Fetch the full item via `GET /api/app/messages/<id>` (without `lite=1`) to inspect the normalized persisted payload.

### Q5: How do I verify the exact protocol contract of a running server?
Request `GET https://your-domain/api/v1/schema` (no authentication required) to retrieve the complete `poster.push.v1` JSON contract exported directly by the running server version.
