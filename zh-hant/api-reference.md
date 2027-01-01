---
title: 推播與 HTTP API 全量手冊
section: 協定與內容規範
prev_title: 三級頻道與即時資料卡片
prev_url: ./channels-cards.html
next_title: 核心架構與資料模型
next_url: ./architecture.html
---

# 推播與 HTTP API 全量手冊

Poster 伺服器端提供三組清晰分層的 HTTP API：
- **推播與開放介面（`/api/v1/*`、`/p/*`）**：使用推播金鑰驗證（`Authorization: Bearer <PUSH_KEY>`、`X-Poster-Key: <PUSH_KEY>` 或短網址路徑攜帶）。
- **用戶端應用介面（`/api/app/*`）**：供原生 iOS 用戶端與整合指令碼使用，支援 `X-Poster-Key`（信箱檢視）或管理工作階段 Token（全域管理檢視）。
- **基礎探針與契約介面（`/health`、`/api/v1/schema`）**：免驗證開放。

---

## 1. 推播寫入與即時卡片介面

| 方法與路徑 | 說明 |
| --- | --- |
| `POST /api/v1/push` | 標準 JSON 富文本/結構化推播入口，支援冪等標頭 `Idempotency-Key` 與入站 `Content-Encoding: gzip` 壓縮請求本文 |
| `GET / POST /p/<key>/<body>` | 極簡 1 段路徑推播 |
| `GET / POST /p/<key>/<title>/<body>` | 極簡 2 段路徑推播 |
| `GET / POST /p/<key>/<title>/<subtitle>/<body>` | 極簡 3 段路徑推播，均支援 Query/JSON 標準參數（`channel`/`subchannel`/`copy`/`auto_copy`/`icon`/`image`/`url`/`level`/`ttl`/`delay`/`silent`/`card_mode`/`ends_in`/`hide_after` 等） |
| `PUT /api/v1/cards/<card_key>` | 建立或覆寫即時資料卡片（固定 `mode=upsert`、`kind=live_card`） |
| `PATCH /api/v1/cards/<card_key>` | 原地增量刷新即時卡片：按 `key` 深度合併 `metrics`、支援 **`patch_blocks` 按 `block.id` 定向更新/追加圖表與日誌**、追加 `timeline_append`，預設 `notify=false` 靜默更新 |
| `DELETE /api/v1/cards/<card_key>` | 按 `card_key` 撤回並刪除即時卡片（同步下發靜默撤回推播清除鎖定畫面橫幅） |
| `DELETE /api/v1/messages/<id_or_card_key>` | 按訊息 ID 或 `card_key` 撤回並刪除普通訊息 |

### 冪等推播機制（`Idempotency-Key`）

呼叫 `POST /api/v1/push` 時可附帶請求標頭 `Idempotency-Key: <任意唯一字串>`：
- 若請求本文未明確傳入 `card_key`，伺服器端自動產生 `idem-<sha256(Idempotency-Key)[:32]>` 作為 `card_key`；
- 網路重試觸發相同 `Idempotency-Key` 時自動按 `UNIQUE(owner_key_id, card_key)` 執行冪等 upsert，避免重複訊息與重複響鈴。

---

## 2. 裝置註冊、媒體上傳與契約探針介面

| 方法與路徑 | 驗證 | 說明 |
| --- | --- | --- |
| `POST /api/v1/register` | 免登入自助 | 零登入裝置註冊：自動簽發/複用 `pst_` 金鑰，綁定 APNs Token 並回傳一次性 `device_secret` 與裝置工作階段權杖 |
| `POST /api/v1/media` | Push Key | 上傳圖片（PNG/JPEG/WebP/GIF/AVIF，單圖 `<= 5MB`），支援 `multipart/form-data`、原始二進位串流與 JSON Base64；依 SHA-256 去重回傳 `/media/<sha256>.<ext>`（限流回傳 `Retry-After`） |
| `GET /media/<id>` | Capability URL | 讀取已上傳媒體（回應標頭 `Cache-Control: private, no-store`，若啟用閱後即焚則從首次讀取開始計時銷毀） |
| `GET /api/v1/schema` | 免驗證 | 回傳機器可讀的 `poster.push.v1` 完整 JSON 契約 |
| `GET /health` | 免驗證 | 服務健康檢查，回傳 `{"status":"ok","version":...,"schema_version":1}` |

---

## 3. 用戶端應用介面（`/api/app/*`）

### 3.1 認證與工作階段

| 方法與路徑 | 說明 |
| --- | --- |
| `GET /api/app/auth/status` | 查詢目前驗證模式、是否需要登入、目前工作階段角色 |
| `POST /api/app/auth/login` | 使用 `POSTER_ADMIN_PASSWORD` 登入取得管理工作階段（HttpOnly Cookie + Bearer Token） |
| `POST /api/app/auth/refresh` | 續期目前有效工作階段權杖 |
| `POST /api/app/auth/logout` | 登出並撤銷目前權杖 |
| `POST /api/app/auth/revoke-all` | 遞增全域 `session_epoch`，一鍵令所有歷史管理工作階段失效 |
| `GET / POST / DELETE /api/app/auth/invites[/<id>]` | 管理員檢視未過期邀請碼、產生 15 分鐘一次性註冊邀請碼或立即作廢 |

### 3.2 資料讀取與即時串流

| 方法與路徑 | 說明 |
| --- | --- |
| `GET /api/app/bootstrap` | 首屏聚合介面（參數 `include_feed=1&limit=30`），一次性回傳 `channels`、`devices`、`keys`、`unread`、`apns`、`settings`、`mailbox` 及首批訊息/即時卡（即時卡保留完整塊結構；支援 `ETag` / `304` 條件快取） |
| `GET /api/app/stream` | SSE 即時事件流（支援 `Last-Event-ID` 斷線重連補償） |
| `GET /api/app/messages` | 分頁查詢訊息清單，支援 `channel`（傳父分類自動包含全部後代子分類）、`thread`、`tag`、`kind`、`unread=1`、`starred=1`、`read_later=1`、`include_hidden=1`、`q`（FTS5 全文檢索與中文多詞檢索）、`limit`、`offset`、`lite=1`（`<=600` 字短訊息智慧免裁剪直接回傳完整正文）與 `ETag` / `304` 條件快取 |
| `GET /api/app/messages/batch` | 批次取得最多 20 則完整訊息正文（`?ids=1,2,3`），供用戶端靜默預先擷取實現詳情 0ms 秒開 |
| `GET /api/app/threads` | 按話題執行緒彙整查詢訊息流（回傳 `is_thread`、`count`、`unread`、`latest`） |
| `GET /api/app/messages/<id>` | 取得單則完整訊息（含全部未裁剪的 `blocks`、`body`、`history`，支援 `ETag` / `304`） |
| `GET /api/app/cards` | 取得全部即時資料卡片清單（支援 `ETag` / `304`） |
| `GET /api/app/channels` | 取得頻道清單及多級層級統計（含 `parent_id`、`icon_locked`、彙整 `unread`/`total`/`live_cards` 與直屬 `direct_unread`） |
| `GET /api/app/devices` | 取得目前可見裝置訂閱清單（含 `e2e_enabled`、`last_push_ok_at`、`last_push_status`、`push_sent_count`、`push_failed_count`、`apns_sent_count`、`apns_failed_count`） |
| `GET /api/admin/devices` | 管理員檢視全站裝置訂閱與每台裝置累計 **APNs 轉發**成功／失敗數（Web 管理後台 `/admin` → 裝置頁即時顯示） |
| `GET /api/app/keys` | 取得推播金鑰清單及按 `sent_key_id` 統計的實際推播頻道/訊息數（裝置視角僅回傳自身金鑰） |

### 3.3 寫操作與管理介面

| 方法與路徑 | 說明 |
| --- | --- |
| `POST /api/app/messages/<id>/(read\|unread\|star\|pin\|read-later)` | 單則訊息已讀/未讀/收藏/置頂/稍後閱讀變更，回傳權威 `unread` 與 `channels` |
| `POST /api/app/messages/read-all` | 一鍵全部已讀（可選按 `channel` 限定；傳父分類同步標記已讀全部子分類） |
| `DELETE /api/app/messages/<id_or_key>` | 刪除訊息或即時卡 |
| `POST /api/app/channels` / `DELETE /api/app/channels/<id>` | 建立/更新頻道（支援 `parent_id`、Emoji/圖片圖示、`icon_locked`、勿擾時段、保留天數）或級聯刪除頻道及其下全部內容 |
| `POST /api/app/channels/batch-delete` | 批次刪除多個頻道及其下屬子分類與內容（極速分塊清理，支援 `ids` 陣列） |
| `POST /api/app/channels/<id>/clear` | 按 `scope`（`all` / `inbox` / `live_cards`）清空頻道及其下多級子分類內容，回傳 `{ok, channel, scope, deleted, unread, channels}` |
| `POST /api/app/devices` / `PUT / DELETE /api/app/devices/<id>` | 註冊/修改/刪除 APNs 裝置訂閱 |
| `POST /api/app/devices/live-activity` / `live-activity/start-token` / `live-activity/unregister` | （歷史相容保留，v1.6.0+ 已取消遠端靈動島推播以確保中繼 100% 零明文 HPKE） |
| `POST /api/app/devices/<id>/test` / `POST /api/app/push-test` | 發送裝置/鏈路診斷測試推播（帶 5 次/30 秒防刷限流） |
| `POST /api/app/keys` / `DELETE /api/app/keys/<id>` | 建立（支援逗號分隔多頻道 `channel_scope` 與可選 `expires_in_days`/`expires_at` 有效期限）或撤銷推播金鑰 |
| `POST /api/app/actions/webhook` | 伺服器端代發訊息內 `webhook` 互動動作（強制公網 SSRF + DNS Pinning 校驗） |

---

## 4. 回應範例與錯誤碼速查

### 成功寫入回應範例（`POST /api/v1/push`）

```json
{
  "ok": true,
  "id": 1024,
  "card_key": "ops-deploy-42",
  "channel": "ops.deploy",
  "kind": "message"
}
```

### 常見錯誤碼

| HTTP 狀態碼 | 常見原因 | 排查方式 |
| --- | --- | --- |
| `400 Bad Request` | JSON 語法錯誤、內容為空或上傳圖片格式非法 | 檢查請求本文是否為 UTF-8 合法 JSON 物件 |
| `401 Unauthorized` | 未傳或傳錯 `POSTER_KEY` | 核對 `Authorization: Bearer <POSTER_KEY>` 或 `X-Poster-Key` |
| `403 Forbidden` | 子金鑰設定了 `channel_scope` 且目標頻道越權，或免密公開模式禁止寫入 | 核對子金鑰允許範圍或登入管理工作階段 |
| `413 Payload Too Large` | 請求本文或上傳媒體超限（單圖 `<= 5MB`） | 壓縮圖片後先經 `POST /api/v1/media` 上傳再引用 |
| `429 Too Many Requests` | 觸發令牌桶限流 | 高頻監控改用 `PATCH /api/v1/cards/<key>` 並合理合併節流 |
