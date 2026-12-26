---
title: 即時推播、APNs 與 SSE
section: 系統架構與安全
prev_title: 核心架構與資料模型
prev_url: ./architecture.html
next_title: 安全架構與最佳實踐
next_url: ./security.html
---

# 即時推播、APNs 與 SSE 機制

Poster 伺服器端同時維護 **原生 iOS APNs（HTTP/2）** 與 **SSE 即時事件流** 兩條低延遲通道，兼顧鎖定畫面強提醒、靈動島背景更新與 App 前景毫秒級狀態同步。

---

## 1. 原生 iOS APNs（零設定官方中繼 / 自建 `.p8` 雙模式）

### 1.1 官方零知識中繼與直連 `.p8`
- **預設開箱即用（官方零知識中繼）**：部署時只需設定 `POSTER_DOMAIN`，預設透過 `POSTER_APNS_RELAY_URL`（`https://poster-apns.012343210.xyz/v1/apns`）向官方 iOS App 轉發喚醒訊號，無需任何 Apple Developer 帳號與 `.p8` 憑證；中繼僅透傳喚醒與去識別化中繼資料，不留存正文。
- **自建 `.p8` 直連（獨立建置 / 企業自簽）**：設定 `POSTER_APNS_KEY_PATH` / `POSTER_APNS_KEY_P8` 後自動切換直連 Apple HTTP/2，採用 Apple **Token-Based Authentication（ES256 JWT）**（每 45 分鐘自動輪換），支援並發批次派發、HTTP/2 持久連線與斷線自動重建，並依裝置自報 `apns_env` 自動路由正式/沙盒環境。

### 1.2 4KB 酬載自動裁剪、多行排版、富媒體擴充（NSE）與外連防追蹤
- 建構 APNs 酬載時自動附帶 `"mutable-content": 1`（並保留正文/摘要多行換行排版、自動略過隱藏 HTML 節點），喚醒 iOS 端 `NotificationServiceExtension (NSE)`：
  - 下載並繪製來源頭像（`INSendMessageIntent` 通訊錄風格圖示）；
  - 下載首圖作為鎖定畫面通知富媒體附件，並將最多 8 張關聯圖片預先寫入 App Group 本機離線圖庫（支援後續閱後即焚離線閱讀）；
  - **外連防 IP 追蹤保護**：NSE 預設僅自動拉取本伺服器同源 `/media/` 圖片，攔截第三方外連背景拉取以防偽造推播探測本機公網 IP（使用者可在 App「安全與隱私」手動開啟，或推播方先經 `POST /api/v1/media` 上傳同源圖片）。
- **4KB 酬載安全裁剪順序**：當序列化酬載超過 Apple 4096 位元組上限時，按 `copy → media_urls → body → subtitle → title` 順序在 UTF-8 字元邊界安全截斷，絕不因內容過長導致推播被 APNs 拒收。
- **失效權杖自癒**：收到 Apple 回傳 `Unregistered`、`BadDeviceToken`、`DeviceTokenNotForTopic` 或 `TopicDisallowed` 時，伺服器端自動將對應裝置標記停用，避免無效重試。

### 1.3 iOS 桌面小工具、鎖定畫面小工具、即時動態與靈動島（Surface v2 統一規範）

Poster 伺服器端（`v1.4+`）與 iOS 用戶端採用**同構的 Surface v2 投影架構**：推播方只需依標準推播即時卡片（`PUT/PATCH /api/v1/cards/<card_key>`），伺服器端會依據 `blocks` 自動推導出統一投影（也可透過頂層 `surface` 物件明確覆寫），一次同時驅動桌面小工具、鎖定畫面小工具、鎖定畫面即時動態與靈動島。

#### （1）4 種核心內容範本與 5 種生命週期狀態
- **4 種範本（`surface.template`）**：
  - `progress`：百分比數字 + 進度條 + 狀態說明（建置、下載、同步流水線）
  - `kpi`：大字號主數值 + 漲跌/變化量 `delta` + 最多 **3 項**副指標（緊湊區域展示 2 項，適合行情、油價、伺服器負載）
  - `timer`：系統原生零耗電即時 **倒數計時**（帶倒數進度條）或 **正計時**（`countdown` / `elapsed`）
  - `status`：SF Symbol 圖示 + 狀態摘要文字（適合告警、常規看板）
- **5 種狀態著色**：`live`（即時主色）、`stale`（過期橙）、`paused`（暫停灰）、`completed`（完成綠）、`failed`（失敗紅）；開啟 `privacy: true` 時統一遮罩為「🔒 私密內容」並自動結束已啟用的即時動態。

#### （2）四類用戶端展示形態一覽

| 展示位置 | 支援尺寸 / 區域 | 支援內容形態 |
| --- | --- | --- |
| **桌面小工具**（`PosterCardWidget`，Pro） | 小號 `systemSmall` | 單張自選/首張置頂即時卡，4 種範本緊湊版 |
| **桌面小工具**（`PosterCardWidget`，Pro） | 中號 `systemMedium` | 單張即時卡，4 種範本（最多 3 項副指標）+ **迷你折線圖**（`sparkline` ≤16 點）或 **迷你狀態色帶**（`status_points` ≤24 格綠/橙/紅條） |
| **桌面小工具**（`PosterCardWidget`，Pro） | 大號 `systemLarge` | **多卡看板**：同屏展示前 **4 張**即時卡（圖示 + 標題 + 數值/倒數計時 + 進度條或迷你折線/狀態色帶）+ 未讀總數，點擊列直達對應卡片 |
| **鎖定畫面小工具**（`PosterUnreadWidget`） | `accessoryCircular` / `Rectangular` / `Inline` | 圓形未讀計數環；矩形未讀數 + 最新標題；頂部單行（Pro 展示首張即時卡「圖示 + 標題 + 核心短值」，免費版展示未讀數 + 最新標題） |
| **鎖定畫面即時動態**（`PosterLiveActivityWidget`） | 鎖定畫面卡片 & iOS 18 Apple Watch `.small` | 完整 4 種範本，支援 APNs **Push-to-Start** 遠端拉起與背景原地更新（`POST /api/app/devices/live-activity` / `live-activity/start-token`）；`completed` 預設 30s、`failed` 預設 300s 自動解散 |
| **靈動島**（`DynamicIsland`） | `compactLeading` / `compactTrailing` / `minimal` / `expanded` | 緊湊左：SF Symbol 圖示；緊湊右：原生倒數計時 / 百分比 / 核心短值（≤8 字）；最小態：帶百分比顯示**圓形進度環 `Gauge`**，否則顯示圖示；展開態：圖示+頻道、標題、右值 + 底部完整 4 範本（最多 2 項副指標） |

#### （3）`surface` 可選推播傳入參數（不傳則伺服器端全自動推導）

| 欄位 | 類型 / 列舉 | 說明 |
| --- | --- | --- |
| `surface.enabled` | `bool` | 預設 `true`；設為 `false` 禁止該卡外投到小工具與即時動態 |
| `surface.live_activity` | `"auto" \| "start" \| "update" \| "end" \| "none"` | 控制 APNs 即時動態行為：`start` 遠端 Push-to-Start 直接拉起，`update` 僅刷新已啟動動態，`end` 立即結束，`none` 不發動態推播 |
| `surface.template` | `"progress" \| "kpi" \| "timer" \| "status"` | 強制指定投影範本（缺省依 `blocks` 優先級自動判定） |
| `surface.block_id` | `string` | 明確綁定卡片內某個 `block.id` 作為投影來源，避免多塊看板自動選錯主塊 |
| `surface.icon` | `string`（SF Symbol 名稱，≤64 字） | 自訂靈動島與小工具圖示（如 `cpu`、`flame.fill`、`airplane`） |
| `surface.compact_trailing` | `string`（≤8 字） | 明確覆寫靈動島緊湊右側短文案 |
| `surface.stale_after` / `dismiss_after` | `int`（秒） | 自訂即時動態失聯變橙時間與終態自動解散延遲 |

> 註：`surface_graphics`（迷你折線 `sparkline` 與狀態格 `status_points`）由伺服器端從 `chart` / `status_strip` / `node_grid` 等塊自動衍生並下發給用戶端，無需推播方手填。單次 Live Activity 推播酬載自動裁剪在 `1024` 位元組內，最小背景刷新節流間隔 `2` 秒。

#### （4）26 種內容塊（`blocks`）的 4 檔准入分層

| 分層 | 包含塊類型 | 小工具 / 靈動島與即時動態行為 |
| --- | --- | --- |
| **Tier 1 · 全形態原生直出（8 種）** | `progress`、`countdown`、`hero_kpi`、`metrics`、`stat_grid`、`rings`、`gauge`、`steps` | 桌面小工具、即時動態與靈動島全部原生渲染對應範本 |
| **Tier 2 · 小工具迷你圖 / 靈動島提煉主值（6 種）** | `status_strip`、`bar_stack`、`chart`、`donut`、`rank_bars`、`node_grid` | 中/大號小工具繪製迷你折線圖或狀態色帶；靈動島/即時動態自動提煉為主 KPI 數值 |
| **Tier 3 · 文字摘要降級（4 種）** | `callout`、`timeline`、`bilingual`、`markdown` | 自動擷取為 `status` 單行/短摘要 |
| **Tier 4 · 僅 App 內展示（8 種）** | `html`、`gallery`、`table`、`log_tail`、`heatmap`、`divider`（及版面容器 `section`、`row`） | 不直接外投；其中 `section` 與 `row` 作為透明容器會被投影擷取器遞迴穿透擷取內部子塊 |

### 1.4 靜默撤回、跨端角標同步與 `passive` 角標排除
- 刪除訊息（`DELETE /api/v1/messages/<id>` 或推播 `"delete": true`）時，伺服器端發送 `apns-push-type: background`（`content-available: 1`，優先級 `5`）靜默推播，通知 iOS 用戶端撤回通知中心舊橫幅並刷新未讀角標。
- **角標分級口徑**：App 圖示、底欄與 Dock 紅色未讀角標預設**僅統計 `active` 及以上級別訊息，自動排除 `passive` 靜默訊息**，確保高頻資訊收納不干擾重要通知提醒。

---

## 2. 各端渲染能力與遞減策略

| 渲染介面 | 支援展示內容 | 關鍵邊界 |
| --- | --- | --- |
| **iOS App 清單與詳情頁** | 全部 **7 種基礎塊 + 19 種 Blocks v2 儀表板塊** + 3 種 `actions` + 全螢幕燈箱 + 離線圖庫 | 即時卡清單頁原生外露最多 6 個 v2 視覺化塊（受 `display` 控制）；HTML 統一在停用 JS 的 `WKWebView` 渲染；外連僅放行 HTTPS |
| **iOS 鎖定畫面通知（APNs + NSE）** | 標題、副標題、摘要、通訊錄風格來源頭像、同源首圖附件、`thread-id` 分組、排除 `passive` 的未讀角標 | 不直接渲染結構化塊；`privacy: true` 自動遮罩且略過回源與附件下載；第三方外連圖片預設攔截防 IP 追蹤 |
| **iOS 小工具 / 即時動態 / 靈動島** | Surface v2 統一投影（4 範本 + 迷你折線/狀態色帶 + 5 狀態）與 `surface` 明確覆寫 | 自動篩選 `kind == live_card && !privacy && surface.enabled != false` 的前 12 張活躍/置頂即時卡（支援 18 種 Tier 1~3 塊投影、Push-to-Start 與自動解散） |

---

## 3. SSE 即時事件流（`GET /api/app/stream`）

用戶端連線 `GET /api/app/stream`（攜帶 `X-Poster-Key` 或管理工作階段）即可獲得毫秒級狀態同步：

- **信箱級定向分發**：事件匯流排按 `owner_key_id` 隔離佇列，杜絕跨信箱串話。
- **斷線重連補償（`resync`）與 15s 心跳**：伺服器端每 `15s` 發送 `: ping` 保活；僅 `connected` 與持久化 `sync_delta` 畫面幀推進 `Last-Event-ID`（嚴格對應 `sync_events.seq`，增量日誌留存收斂至最近 500 條輕量摘要，避免資料庫膨脹）；偵測到斷線視窗超出保留範圍時，首幀 `connected` 附帶 `"resync": true`，驅動用戶端自動補償同步。
- **低延遲通訊最佳化（`v1.4.16`~`v1.4.18`）**：HTTP 伺服器端全量啟用 `TCP_NODELAY`、弱 `ETag` / `If-None-Match`（`304 Not Modified`）條件快取、高速 `gzip`（level=1）回應壓縮與入站 `Content-Encoding: gzip` 推播解壓，配合短訊息智慧免裁剪與批次全文預先擷取顯著降低端到端首屏與點開延遲。
- **標準 SSE 事件清單**：
  - `connected`：建連確認、目前權威未讀數、`resync` 標記
  - `message_new`：新訊息入庫
  - `message_update`：訊息狀態變更（已讀 / 未讀 / 收藏 / 置頂 / 覆寫）
  - `message_delete`：訊息或即時卡撤回刪除
  - `card_patch`：即時卡局部刷新（附帶 `changed_metrics` 觸發用戶端指標高亮度動畫）
  - `channel_update`：頻道層級與未讀彙總變更
  - `badge_sync`：多端已讀後的全域未讀角標同步

---

## 4. 頻道級勿擾時段（Quiet Hours）

每個頻道可獨立設定 `quiet_start` 與 `quiet_end`（格式 `HH:MM`，支援跨午夜如 `23:00` - `08:00`，按伺服器端 `TZ` 時區判定）：
- 勿擾視窗內，常規 `level: "active"` 訊息自動降級為 `passive`（靜默入庫不響鈴）；
- `timeSensitive` 與 `critical` 告警正常穿透勿擾提醒；
- 子頻道未單獨設定時自動繼承所屬父頻道的勿擾視窗。
