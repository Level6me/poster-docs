---
title: 核心架構與資料模型
section: 系統架構與安全
prev_title: 推播與 HTTP API 全量手冊
prev_url: ./api-reference.html
next_title: 即時推播、APNs 與 SSE
next_url: ./realtime.html
---

# 核心架構與資料模型

Poster 伺服器端採用**單行程非同步 ASGI（Uvicorn + Starlette）+ SQLite WAL（零執行緒 asyncio SSE）** 架構，零 Redis / MQ 等外部重中介軟體依賴，常駐記憶體佔用通常低於 60MB，專為個人與小團隊長期穩定自託管設計。

---

## 1. 伺服器端模組分層

| 核心模組 | 職責說明 |
| --- | --- |
| **CLI 入口層** | 讀取環境變數、初始化資料庫與背景排程器、監聽退出訊號優雅停機 |
| **HTTP 協定與路由層** | 路由分發、金鑰與工作階段驗證、令牌桶限流、SSE 即時長連線分發 |
| **業務編排層** | 推播入庫、即時卡 `upsert`/`patch`、延遲排程調度、媒體生命週期清理、多信箱隔離查詢、非同步推播派發 |
| **協定正規化引擎** | `poster.push.v1` 唯一事實來源：頂層與塊欄位清洗、別名映射、HTML 雙層白名單消毒、APNs 4KB 酬載建構 |
| **儲存與檢索層** | SQLite WAL 執行緒連線池、冪等 Schema 遷移、FTS5 `trigram` 全文索引維護 |
| **APNs 推播用戶端** | 原生 HTTP/2 持久連線、ES256 JWT（45 分鐘自動輪換）、RFC 9180 HPKE 端對端加密推播（已停用遠端靈動島）與失效權杖自動清理 |
| **安全出站用戶端** | 統一 Webhook 出站代理，內建公網 SSRF 攔截與 DNS Pinning（防禦 DNS Rebinding） |

---

## 2. 獨立金鑰多信箱隔離機制

Poster 以「**一把 `pst_` 金鑰 = 一個獨立信箱**」實現原生多裝置 / 多租戶隔離：

1. **自助註冊**：iOS 用戶端首次新增伺服器時透過 `POST /api/v1/register` 自動獲頒唯一 `pst_` 金鑰及一次性裝置證明 `device_secret`。
2. **寫入隔離**：推播請求經由金鑰歸屬到對應 `owner_key_id`。不同信箱允許存在相同 `card_key`（資料庫唯一約束為 `UNIQUE(owner_key_id, card_key)`），互不干擾。
3. **讀取與 SSE 隔離**：用戶端讀取介面與 `/api/app/stream` 攜帶 `X-Poster-Key`，伺服器端嚴格按 `owner_key_id` 篩選資料並定向投遞 SSE 事件；普通裝置視角絕不外洩其他信箱資料或全域系統設定。
4. **管理員全域視角**：設定 `POSTER_ADMIN_PASSWORD` 登入後取得管理工作階段（`is_admin = true`），可全域檢視和管理所有信箱、金鑰、裝置與系統設定。

---

## 3. SQLite WAL 與資料表結構

資料庫開啟 `PRAGMA journal_mode=WAL`（並發讀寫互不阻塞），並建構基於 FTS5 `trigram` 的全文檢索虛擬表（原生支援中文任意 3 字以上子字串及英文片段高速檢索，同步涵蓋標題、摘要、正文與結構化塊文字）。

| 資料表 | 核心用途 | 關鍵欄位與約束 |
| --- | --- | --- |
| `push_keys` | 推播金鑰與信箱主表 | `id` (PK)、`name`、`token` (UNIQUE)、`channel_scope`、`device_secret_hash`、`last_used_at` |
| `messages` | 訊息與即時卡片主表 | `id` (PK)、`owner_key_id`、`kind` (`message`/`live_card`)、`card_key`、`channel`、`thread`、`title`、`subtitle`、`summary`、`body`、`blocks_json`、`actions_json`、`history_json`、`images_json`、`level`、`tone`、`is_read`、`starred`、`pinned`、`privacy`、`revision`、`expires_at`；`UNIQUE(owner_key_id, card_key)` |
| `messages_fts` | FTS5 `trigram` 全文虛擬表 | 索引 `title, subtitle, summary, body, tags, thread`（支援 `contentless_delete=1` 控制體積） |
| `channels` | 多級頻道與勿擾表 | `id` (PK)、`parent_id`（最多三級層級）、`name`、`icon`（Emoji 或圖片 URL，最長 512 字元）、`icon_locked`、`color`、`quiet_start`、`quiet_end`、`retention_days`、`show_in_inbox`、`sort_order` |
| `devices` | 推播裝置訂閱表 | `id` (PK)、`owner_key_id`、`channel_type`、`endpoint` (UNIQUE)、`apns_token`、`apns_env`、`bundle_id`、`device_id`、`subscribed_channels`、`muted`、`active` |
| `live_activities` | 遠端即時活動相容保留表 | 相容保留（預設關閉遠端 Live Activity 推播，確保中繼零明文過境） |
| `scheduled_pushes` | 排程/延遲投遞佇列 | 持久化儲存含 `delay` / `schedule_at` 的待投遞酬載，服務重啟不遺失 |
| `settings` | 系統 KV 設定表 | 系統級參數與 `session_epoch` |
| `revoked_tokens` | 已撤銷工作階段權杖黑名單 | 支撐單點登出與 `revoke-all`，保留 90 天後自動清理 |

---

## 4. 多級分類與統計上卷規則

- **最多三級層級（一級 → 二級 → 三級）**：透過 `channels.parent_id` 建立樹狀父子關係，禁止四級巢狀與迴路參照。
- **統計上卷與下鑽查詢**：`GET /api/app/channels` 與 `bootstrap` 回傳的父頻道 `unread` / `total` / `live_cards` 自動彙整自身及全部後代子頻道，同時保留直屬計數（`direct_unread` / `direct_total` / `direct_live_cards`）；按父頻道查詢訊息流、執行緒流或一鍵已讀時自動涵蓋全部子分類。
- **級聯刪除與按範圍清空**：刪除頻道會級聯刪除其下所有多級子頻道及名下全部訊息、即時卡與卡片歷史；清空頻道支援按 `scope`（`all` / `inbox` / `live_cards`）精細分流清空。
- **勿擾繼承**：子頻道未單獨設定 `quiet_start` / `quiet_end` 時自動繼承所屬父頻道的勿擾時段。

---

## 5. 單實例部署邊界與 SSE 併發實測

- **單行程單實例設計（`uvicorn --workers 1`）**：SQLite 單寫者、行程內 `SSEHub` 廣播匯流排與記憶體限流器均面向單實例自託管，不支援多行程或多副本共享同一 SQLite 檔案。
- **連線上限與實測數據（`tools/bench_sse.py`）**：`SSEHub` 預設防 DoS 上限為 `512` 條併發連線（可調）；2 vCPU Linux / Python 3.12 實測 500 併發建連 `0.90s`（RSS 增量 `32.5 MiB`、廣播 P99 `74.6ms`），擴展至 1,000 併發執行緒數零成長（RSS 增量 `53.0 MiB`、5,000 次投遞 `100%` 送達、P99 `152.0ms`）。
- **災備與還原**：支援 SQLite Online Backup API 無鎖熱備，斷線重連透過 `Last-Event-ID` 依 `sync_events.seq` 自動補同步。
