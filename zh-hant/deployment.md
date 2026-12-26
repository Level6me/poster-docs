---
title: 部署維運、環境變數與 FAQ
section: 部署與排障
prev_title: 安全架構與最佳實踐
prev_url: ./security.html
---

# 部署維運、環境變數與常見問題 FAQ

本頁涵蓋 Poster 開源伺服器端（[Level6me/poster](https://github.com/Level6me/poster)，Apache-2.0 授權條款）的一鍵自動安裝、Docker Compose 正式部署、本機 Python 執行、HTTPS 反向代理調校（含 SSE 零緩衝）、SQLite WAL 熱備還原、完整環境變數參考表以及高頻故障排除。

---

## 0. 一鍵安裝與極簡部署（推薦 · 僅需填寫網域）

已發佈至 PyPI（[`poster-server`](https://pypi.org/project/poster-server/)），部署時**僅需傳入你的伺服器端網域 `POSTER_DOMAIN`**，Passkey 無密碼認證、常見可信反代網段、Web Push VAPID 與官方零知識 APNs 中繼均自動啟用，無需手動填寫額外金鑰或 Apple `.p8` 憑證：

```bash
# 方式 A：uv / uvx 一行執行（推薦）
uv tool install poster-server
POSTER_DOMAIN=poster.example.com poster   # 啟動服務
poster invite                             # 產生一次性 Passkey 邀請碼
uv tool upgrade poster-server             # 升級到最新版本

# 免安裝直接體驗
POSTER_DOMAIN=poster.example.com uvx poster-server

# 方式 B：一鍵常駐託管指令碼（支援 docker / systemd / uv / pm2，更新自動 SQLite 熱備）
curl -fsSL https://raw.githubusercontent.com/Level6me/poster/main/deploy.sh | bash -s -- install --domain poster.example.com

# 已安裝後常用維運指令
poster update     # 自動熱備資料庫 + 拉取升級 + 健康校驗
poster status
poster logs
poster backup
poster uninstall
```

---

## 1. Docker Compose 正式部署

Poster 容器預設開啟高標準安全強化：
- 非 root 執行（`uid=1000 / gid=1000`）
- 唯讀根檔案系統（`read_only: true`）與 `64m` 記憶體 `/tmp`
- 停用全部 Linux Capabilities（`cap_drop: [ALL]`）與提權（`no-new-privileges:true`）
- 記憶體上限 `512m`、行程上限 `128`，每 30 秒自動探測 `/health`

### 步驟 1：準備資料目錄權限

> **必須執行**：容器行程以 `uid=1000` 執行，宿主機 `./data` 必須歸屬 `1000:1000`，否則容器啟動自我檢查會直接退出。

```bash
mkdir -p ./data
sudo chown -R 1000:1000 ./data
# 若啟用原生 iOS APNs，放入 .p8 私鑰並收斂權限
chmod 400 ./data/apns_auth_key.p8
```

### 步驟 2：設定 `.env`

```dotenv
# 宿主機綁定位址（前置反代場景保持 127.0.0.1）
POSTER_BIND_HOST=127.0.0.1
POSTER_BIND_PORT=8095

# 管理員密碼（對外監聽時強烈建議設定高強度隨機密碼）
POSTER_ADMIN_PASSWORD=請替換為高強度隨機密碼

# 反向代理必填：可信代理 IP 或 CIDR
POSTER_TRUSTED_PROXIES=127.0.0.1,172.16.0.0/12

# 原生 iOS APNs 設定（可選）
POSTER_APNS_KEY_PATH=/data/apns_auth_key.p8
POSTER_APNS_KEY_ID=你的10位KeyID
POSTER_APNS_TEAM_ID=你的10位TeamID
POSTER_APNS_BUNDLE_ID=com.example.poster.ios
POSTER_APNS_USE_SANDBOX=0
POSTER_APNS_CRITICAL_ALERTS=0

# 媒體儲存與自動清理策略（可選）
POSTER_MEDIA_MAX_MB=1024
POSTER_MEDIA_TTL_SECONDS=0
POSTER_MEDIA_BURN_AFTER_READ_SECONDS=0
```

### 步驟 3：啟動與健康驗收

```bash
docker compose up -d --build
docker compose logs -f poster
curl -s http://127.0.0.1:8095/health
```

---

## 2. 本機 Python 執行（開發 / 裸機）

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

> 當 `POSTER_HOST` 非本機迴環位址且未設定 `POSTER_ADMIN_PASSWORD` 時，除非明確設定 `POSTER_ALLOW_PUBLIC=1`，伺服器端將主動拒絕啟動。

---

## 3. HTTPS 反向代理設定（含 SSE 零緩衝調校）

iOS 正式用戶端強制 HTTPS，設定反代時務必注意兩點：
1. 透傳 `X-Forwarded-For` 與 `X-Forwarded-Proto`，並在 `.env` 設定 `POSTER_TRUSTED_PROXIES`；
2. 對 SSE 長連線端點 `/api/app/stream` 關閉代理緩衝並拉長讀取逾時。

### Nginx / OpenResty 範例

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

### Caddy 範例

```caddyfile
poster.example.com {
    reverse_proxy 127.0.0.1:8095 {
        flush_interval -1
    }
}
```

---

## 4. 資料線上熱備與還原

### 線上一致性熱備（SQLite WAL）

```bash
sqlite3 ./data/poster.db ".backup './backup-poster-$(date +%Y%m%d).db'"
tar -czf "./backup-media-$(date +%Y%m%d).tar.gz" -C ./data media
```

### 還原流程

```bash
docker compose down
cp ./backup-poster-YYYYMMDD.db ./data/poster.db
rm -f ./data/poster.db-wal ./data/poster.db-shm
tar -xzf ./backup-media-YYYYMMDD.tar.gz -C ./data
sudo chown -R 1000:1000 ./data
docker compose up -d
```

---

## 5. 環境變數全量參考

### 5.1 基礎監聽、日誌與儲存

| 變數名 | 預設值 | 說明 |
| --- | --- | --- |
| `POSTER_DOMAIN` | 空 | **唯一推薦設定項**：伺服器端存取網域（如 `poster.example.com`），自動啟用 Passkey 無密碼登入、可信反代網段與官方 APNs 中繼 |
| `POSTER_APNS_RELAY_URL` | `https://poster-apns.012343210.xyz/v1/apns` | 預設內建官方零知識 APNs 中繼，無需 `.p8` 憑證即可推播至官方 iOS App；設為 `off` 關閉，設定本機 `.p8` 時自動直連 Apple |
| `POSTER_HOST` | `0.0.0.0` | HTTP 服務監聽位址 |
| `POSTER_PORT` | `8095` | HTTP 服務監聽連接埠 |
| `POSTER_BIND_HOST` | `127.0.0.1` | Docker Compose 宿主機映射位址 |
| `POSTER_BIND_PORT` | `8095` | Docker Compose 宿主機映射連接埠 |
| `POSTER_DB_PATH` | `./data/poster.db` | SQLite 資料庫路徑，同級目錄自動存放 `media/` |
| `POSTER_DEFAULT_PUSH_KEY` | 自動產生 `pst_...` | 首次建庫時建立的預設推播金鑰 |
| `POSTER_PUSH_RATE_LIMIT` | `240` | 單一有效推播金鑰每 60 秒最大寫入次數 |
| `POSTER_MEDIA_RATE_LIMIT` | `600` | 已認證金鑰/工作階段每 60 秒最大媒體上傳次數（超限回傳 `429` + `Retry-After`） |
| `POSTER_LOG_LEVEL` | `INFO` | 日誌級別（`DEBUG` / `INFO` / `WARNING` / `ERROR`） |
| `TZ` | `Asia/Shanghai` | 服務時區，決定頻道勿擾時段判定基準 |

### 5.2 驗證與網路安全

| 變數名 | 預設值 | 安全級別 | 說明 |
| --- | --- | --- | --- |
| `POSTER_ADMIN_PASSWORD` | 空 | **正式環境推薦** | 管理員密碼；非本機監聽時未設定則拒絕啟動（除非明確開啟公開模式） |
| `POSTER_TRUSTED_PROXIES` | 空 | **反代必填** | 逗號分隔的可信反代 IP / CIDR，控制 `X-Forwarded-*` 信任邊界 |
| `POSTER_ALLOW_PUBLIC` | 空 | 謹慎開啟 | 設為 `1` 允許無管理密碼對外監聽 |
| `POSTER_ALLOW_PUBLIC_WRITES` | 空 | **預設關閉** | 公開模式下匿名寫入介面預設 403，僅設為 `1` 放行 |
| `POSTER_ALLOW_PRIVATE_WEBHOOKS` | 空 | **危險開關** | 略過出站 DNS 私網攔截，**正式環境嚴禁開啟** |
| `POSTER_ALLOW_LEGACY_SESSION_TOKENS` | 空 | 預設關閉 | 僅臨時相容舊版兩段式工作階段權杖 |

### 5.3 原生 iOS APNs 設定

| 變數名 | 預設值 | 說明 |
| --- | --- | --- |
| `POSTER_APNS_KEY_ID` | 空 | Apple Developer 10 位 Auth Key ID |
| `POSTER_APNS_TEAM_ID` | 空 | Apple Developer 10 位 Team ID |
| `POSTER_APNS_BUNDLE_ID` | 空 | iOS 主 App Bundle ID |
| `POSTER_APNS_KEY_PATH` | `/data/apns_auth_key.p8` | `.p8` EC P-256 私鑰路徑（建議 `chmod 400`） |
| `POSTER_APNS_KEY_P8` | 空 | 內嵌 `.p8` PEM 文字（支援 `\n` 跳脫字元），優先於路徑 |
| `POSTER_APNS_USE_SANDBOX` | `0` | 預設 APNs 環境（`1` 沙盒 / `0` 正式，裝置註冊時優先採用裝置自報環境） |
| `POSTER_APNS_CRITICAL_ALERTS` | `0` | 具備 Apple Critical Alerts 權限時設為 `1`，否則降級 `time-sensitive` |

### 5.4 媒體儲存與清理策略

| 變數名 | 預設值 | 說明 |
| --- | --- | --- |
| `POSTER_MEDIA_MAX_MB` | `1024` | `media/` 最大磁碟佔用（MB），超限依最舊存取自動淘汰；`0` 不限 |
| `POSTER_MEDIA_TTL_SECONDS` | `0` | 媒體最長留存秒數，超期自動清理；`0` 不限 |
| `POSTER_MEDIA_BURN_AFTER_READ_SECONDS` | `0` | 閱後即焚：首次讀取後延遲 N 秒刪除伺服器端原始檔 |

---

## 6. 常見故障排除（FAQ）

### Q1：Docker 啟動立刻退出，提示 `/data is not writable by uid 1000`
宿主機 `./data` 擁有者不是 `1000:1000`。執行 `sudo chown -R 1000:1000 ./data` 後重啟即可。

### Q2：用戶端一直顯示「重連中」或收不到即時刷新
Nginx/OpenResty 預設啟用 `proxy_buffering on` 與 60 秒讀取逾時，會累積緩衝並頻繁斷開 SSE。請依上文為 `location = /api/app/stream` 關閉 `proxy_buffering` 並設定 `proxy_read_timeout 3600s;`。

### Q3：iOS 推播收不到或日誌報 `BadDeviceToken`
1. 核對裝置註冊環境（Xcode Debug 為 Sandbox，TestFlight / App Store 為 Production）；
2. 核對 `POSTER_APNS_BUNDLE_ID` 與 iOS 實際 Bundle ID 完全一致；
3. 核對 `.p8` 私鑰擁有者為 `1000:1000` 且權限為 `400`。

### Q4：傳入的 `blocks` 裡某些塊或 HTML 標籤沒有顯示
1. 檢查是否把 `gallery` 或 `markdown` 寫在了頂層（這兩者無頂層簡寫，必須放入 `blocks` 陣列）；
2. 檢查 `bilingual` 譯文/原文是否皆空，或 `progress.percent` 是否誤傳了布林值；
3. 檢查是否使用了被安全白名單攔截的 `<script>` / `<iframe>` / `<svg>` 或 `position`/`url(` 等 CSS；
4. 直接查詢完整詳情 `GET /api/app/messages/<id>`（勿加 `lite=1`）核對入庫正規化結果。

### Q5：如何確認目前伺服器端的精確協定契約？
直接請求 `GET https://你的網域/api/v1/schema`（免驗證），即可拿到目前執行版本即時匯出的完整 `poster.push.v1` JSON 契約。
