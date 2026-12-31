---
title: 訊息規範與結構化內容塊
section: 協定與內容規範
prev_title: 推播接入指南與程式碼範本
prev_url: ./push-guide.html
next_title: 三級頻道與即時資料卡片
next_url: ./channels-cards.html
---

# 訊息規範與結構化內容塊（`poster.push.v1` + Blocks v2）

本文件是 Poster 推播內容規範 **`poster.push.v1`**（含 v1.3.0 向下相容擴充的 **Blocks v2 儀表板視覺化塊**）的完整技術參考，涵蓋訊息分層模型、全部頂層欄位與別名、4 種推播級別、9 種語意色、7 種基礎塊 + 99 種 Blocks v2/v3/v4 原生視覺化與跨產業元件、`patch_blocks` 局部增量補丁、3 種互動動作、HTML 雙層安全白名單及全量混排範例。

---

## 1. 協定單一事實來源與版本演進

- **執行期自描述契約**：向任意 Poster 服務發起 `GET /api/v1/schema`（免驗證），即可取得與伺服器端執行期完全一致的機器可讀 JSON 契約（含白名單、上限、別名與端點能力）。
- **版本演進原則**：`v1` 內僅允許向後相容的增量擴充（新增可選欄位或新塊類型，舊用戶端靜默忽略）；刪除塊類型、改變欄位語意或收緊上限屬於破壞性變更，需升級至 `v2`。

---

## 2. 訊息資料模型與分層

```text
一則 Poster 推播 (kind: message | live_card)
├── 頂層純量欄位   title / subtitle / summary / body / footer / channel / subchannel / thread / tags / source
├── 頻道中繼資料   channel_name / channel_icon / channel_color / parent_channel_name / parent_channel_icon / parent_channel_color
├── 頂層媒體欄位   image / images / icon / url / copy / auto_copy
├── 頂層控制欄位   mode / card_key / card_mode / card_state / level / tone / notify / privacy / pinned / is_archive / ttl / delay / schedule_at / delete
├── blocks[]       7 種基礎結構化內容塊 + 19 種 Blocks v2 原生儀表板塊（支援自由畫布與按序混排，最多 128 塊）
├── actions[]      3 種互動動作（與 blocks 平級，最多 8 項）
├── history{}      metrics 趨勢歷史採樣點（配合即時卡 PATCH 自動累積，最多 24 點）
└── meta{}         標準中繼資料（schema_version、source、sound、call 及擴充欄位，<= 4KB）
```

### 常見誤解澄清
1. **7 種是「內容塊」，不是「訊息類型」**：訊息 `kind` 只有 `message`（普通訊息）和 `live_card`（即時卡片）兩種；撤回透過布林欄位 `delete: true` 控制。
2. **`kv` 不是第 8 種塊**：它是 `metrics` 的相容別名，入庫正規化後統一為 `type: "metrics"`。
3. **`actions` 不在 `blocks` 中**：互動動作是與 `blocks` 平級的頂層陣列；表格透過 `markdown` 或 `html` 塊表達。

所有推播入口（`POST /api/v1/push`、`GET/POST /p/<key>/...`、`PUT/PATCH /api/v1/cards/<key>`、排程佇列重放）均統一經過伺服器端正規化引擎清洗入庫。

---

## 3. 頂層標準欄位與常用別名

| 標準欄位 | 類型 | 上限 / 列舉 | 常用別名 | 正規化與行為說明 |
| --- | --- | --- | --- | --- |
| `mode` | `string` | `new` / `upsert` / `patch` | `update_mode` | 預設 `new`；`PUT /cards/<key>` 固定為 `upsert` |
| `kind` | `string` | `message` / `live_card` | — | `upsert` / `patch` 預設 `live_card`（不計未讀、預設靜默） |
| `card_key` | `string` | `<= 80` 安全 slug | `id`, `collapse_key`, `collapseKey` | 同信箱同 `card_key` 原地更新並遞增 `revision` |
| `card_mode` | `string` | `persistent` / `process` | `cardMode` | 預設 `persistent`（常駐監控）；`process` 為過程進度卡，達 100% 或到 `ends_at` 自動流轉為 `completed` |
| `card_state` | `string` | `live` / `paused` / `completed` / `failed` | `cardState` | 卡片狀態；超 `stale_after` 自動衍生 `stale`；`PATCH` 回 `live` 自動恢復顯示 |
| `state_label` | `string` | `<= 24` 單行 | `stateLabel` | 可選自訂狀態短文案（如 `已休市`、`已簽收`、`上線成功`） |
| `stale_after` | `int` | 秒（預設 `0`） | `staleAfter` | 超過該秒數未收到更新時，用戶端自動顯示「已過期」徽章 |
| `ends_at` / `ends_in` | `float` / ISO-8601 / `int` | Unix 秒 / 相對秒數 | `endsAt`, `end_at`, `endsIn` | 進度卡計畫結束時間；到點自動視為已結束並觸發自動隱藏 |
| `hide_after` | `int` | 秒（`>=0`，`-1` 不自動隱藏） | `hideAfter` | 進度卡結束後的自動隱藏延遲；預設 `0`（結束後立即收納至「已結束」摺疊區） |
| `channel` | `string` | `<= 48`（支援 `父/子`） | `group` | 預設 `default`；首次出現自動建立頻道；`ops/prod` 自動解析父子層級 |
| `subchannel` | `string` | `<= 48` | `sub_channel`, `subcategory`, `sub_category` | 與 `channel` 組合指定子分類（等價於 `channel: "父/子"`） |
| `channel_name` / `channel_color` | `string` | 名稱 `<= 48` / 語意色 | `channelName`, `channelColor` | 自動建立頻道或回填預設顯示名稱與語意色 |
| `channel_icon` / `channel_icon_force` | `string` / `bool` | Emoji `<= 16` 或安全圖片 URL `<= 512` | `channelIcon`, `channelIconForce` | 推播時設定/更新目標分類圖示；已鎖定圖示預設不覆寫，傳 `force: true` 可強制覆寫 |
| `parent_channel_name` / `parent_channel_icon` / `parent_channel_color` | `string` | 同上 | `parentChannelName`, `parentChannelIcon`, `parentChannelColor` | 為自動建立的父頻道指定中文名稱、圖示與主題色 |
| `thread` | `string` | `<= 120` 單行 | `topic` | 自動剝離前導 `#`，用於話題彙整與通知執行緒分組 |
| `tags` | `string[]` | 最多 16 個 × 32 字 | 支援逗號分隔字串 | 自動剝離前導 `#`、去空白、保序去重 |
| `title` | `string` | `<= 300` 單行 | — | 缺省且 `body` 首行為 `# 標題` 時自動擷取；鎖定畫面缺省回退頻道名稱 |
| `subtitle` | `string` | `<= 300` 單行 | — | 鎖定畫面自動組合為 `副標題\n摘要` 雙行預覽 |
| `summary` | `string` | `<= 280` 單行 | — | 缺省時按 `body → metrics → bilingual → markdown → progress → timeline → [圖片]` 自動衍生（`<= 140` 字） |
| `body` | `string` | `<= 200,000` 多行 | `content`, `markdown`（字串時） | 按 Markdown 渲染，統一 `\n` 換行並剔除 C0 控制字元 |
| `footer` | `string` | `<= 240` 單行 | — | 顯示在詳情頁最底部的註腳說明 |
| `level` | `string` | 4 種級別（見 §4） | 見 §4 別名表 | `silent=1` 強制 `passive` |
| `tone` | `string` | 9 種語意色（見 §4） | `color` | 非法值靜默回退 `accent` |
| `notify` | `bool` | 預設隨 `kind` | — | `message` 預設 `true`；即時卡 `patch` 預設 `false`（靜默更新），傳 `true` 可彈窗提醒 |
| `image` / `images` | `string` / `string[]` | 最多 16 張 | `blocks[type=gallery]` | 僅放行 `http(s)` 與 `/media/<hash>.<ext>`，跨欄位去重；首圖自動作為卡片縮圖與鎖定畫面主圖 |
| `icon` | `string` | URL / Emoji | — | 支援公網 HTTPS 圖片或 `/media/...`，iOS NSE 自動產生通訊錄風格來源頭像 |
| `url` | `string` | `http(s)` | — | 點擊通知跳轉原文連結 |
| `copy` / `auto_copy` | `string` / `bool` | `<= 2,000` 字 | `copy_text`, `autoCopy` | 清單與詳情頁顯示一鍵複製膠囊（支援複製後自動標已讀與剪貼簿定時清空）；iOS 端不再靜默覆寫剪貼簿，由使用者主動確認複製 |
| `privacy` | `bool` | 預設 `false` | — | `true` 時鎖定畫面遮罩為「私密訊息」、禁用 NSE 回源與鎖定畫面附件、不進入小工具與 Spotlight，且支援用戶端「禁止本機快取私密訊息」 |
| `pinned` | `bool` | 預設 `false` | — | 置頂顯示；iOS 桌面小工具優先顯示 `kind == live_card && !privacy && surface.enabled != false` 的前 12 張活躍/置頂即時卡 |
| `surface` | `object` | 可選 | — | Surface v2 投影提示（`enabled` / `live_activity` / `template` / `block_id` / `icon` / `compact_trailing` / `stale_after` / `dismiss_after`），驅動 iOS 桌面與鎖屏小工具（遠端靈動島已於 v1.6.0 因零明文 HPKE 要求取消），詳見 [即時推播與 Surface 規範](./realtime.html) |
| `is_archive` | `bool` | 預設 `true` | `isArchive` | 設為 `false` 時僅下發即時推播、不寫入歷史訊息庫 |
| `ttl` | `int` | 秒 | `ttl_seconds` | 存活時間，到期後伺服器端自動清理 |
| `delay` / `schedule_at` | `int` / 時間戳 | 秒 | `scheduleAt` | 持久化延遲/排程投遞（服務重啟不遺失） |
| `delete` | `bool` | 預設 `false` | — | 傳 `true` 時撤回對應 `card_key` / `id` 訊息並下發靜默撤回推播 |
| `devices` | `string[]` | — | `device_keys` | 可選限定推播目標裝置 |
| `source` / `meta` | `string` / `object` | `<= 4KB` | `sender`, `sound`, `call` | 寫入標準中繼資料（`sound` 用於 APNs 自訂提示音） |

### 頂層控制實用範例

#### 範例 A：驗證碼（隱私遮罩 + 自動複製 + 5 分鐘自動銷毀）

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "security",
    "title": "登入驗證碼",
    "subtitle": "正式環境堡壘機",
    "body": "您的動態驗證碼為 **839201**，5 分鐘內有效，請勿洩漏。",
    "level": "timeSensitive",
    "copy": "839201",
    "auto_copy": true,
    "privacy": true,
    "ttl": 300
  }'
```

#### 範例 B：延遲排程投遞與中途撤回

```bash
# 10 分鐘後（600 秒）準點投遞，指定 card_key 方便撤回
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "card_key": "meeting-1500",
    "channel": "calendar",
    "title": "架構評審會議提醒",
    "body": "15:00 開始，請提前準備展示材料。",
    "delay": 600
  }'

# 撤回已發送訊息（同步清除鎖定畫面橫幅）
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{"card_key": "meeting-1500", "delete": true}'
```

---

## 4. 四種推播通知級別與九種語意色

### 4.1 四種推播級別（`level`）

| 級別 (`level`) | 含義 | 支援別名 | APNs `interruption-level` / 優先級 / `relevance-score` | 實際行為與勿擾規則 |
| --- | --- | --- | --- | --- |
| **`passive`** | 靜默收納 | `silent`、`low` | `passive` / `5` / `0.1` | 不響鈴、不彈橫幅、不亮屏、**預設不計入 App/Dock 紅色未讀角標**；收件匣透過頂部待更新膠囊延遲刷入，強烈推薦用於高頻社群/RSS 資訊流 |
| **`active`** *(預設)* | 普通推播 | `normal`、`info` | `active` / `10` / `0.5` | 正常提醒；若頻道處於**勿擾時段**，後端自動降級為 `passive` |
| **`timeSensitive`** | 時效性高優 | `timesensitive`、`time_sensitive`、`time-sensitive`、`high`、`warning`、`urgent` | `time-sensitive` / `10` / `0.9` | 穿透專注模式與勿擾時段；收件匣顯示「高優」標籤 |
| **`critical`** | 緊急告警 | `emergency`、`fatal` | `critical`（具權限時滿音量）否則降級 `time-sensitive` / `10` / `1.0` | 穿透靜音與勿擾模式；收件匣顯示「緊急」標籤 |

### 4.2 九種標準語意色（`tone`）

`accent`（強調藍，預設）、`success`（成功綠）、`warning`（警告橙）、`danger`（危險紅）、`indigo`（靛藍）、`purple`（紫）、`teal`（青）、`pink`（粉）、`neutral`（中性灰）。全端自動適配淺色、深色與高對比度模式，傳入非法值靜默回退 `accent`。

---

## 5. 七種標準結構化內容塊（`blocks`）逐塊深度規格

`blocks` 按傳入順序保留；空塊或未知 `type` 在入庫前靜默捨棄。

### 5.1 `metrics` 指標卡

- **用途**：展示關鍵 KPI、價格、監控指標及趨勢變化。
- **必填**：`items`（別名 `data`）；塊類型別名 `type: "kv"`。
- **支援 3 種輸入形態**：
  1. 標準物件陣列：`[{"key": "95", "label": "95#汽油", "value": "7.94", "unit": "元", "delta": "+0.09", "tone": "danger"}]`
  2. 精簡鍵值字典：`{"95": "7.94", "92": "7.45"}`
  3. 巢狀物件字典：`{"95": {"label": "95#汽油", "value": "7.94", "unit": "元", "delta": "+0.09", "tone": "danger"}}`
- **上限**：最多 **24** 項；`key` ≤ 48、`label` ≤ 64、`value` ≤ 120、`unit` ≤ 24、`delta` ≤ 32 字。
- **趨勢折線**：配合頂層 `history[key]`（≥ 2 個採樣點），iOS 端使用 Swift Charts 繪製折線圖；即時卡 `PATCH` 按 `key` 深度合併並高亮度跳動變化項。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "monitor",
    "title": "閘道即時效能指標",
    "blocks": [
      {
        "type": "metrics",
        "items": [
          {"key": "qps", "label": "峰值 QPS", "value": "12,480", "unit": "req/s", "delta": "+8%", "tone": "success"},
          {"key": "p99", "label": "P99 延遲", "value": "42", "unit": "ms", "delta": "-5ms", "tone": "accent"}
        ]
      }
    ],
    "history": {
      "qps": [10200, 11050, 11800, 12480],
      "p99": [56, 51, 47, 42]
    }
  }'
```

### 5.2 `progress` 進度條

- **用途**：展示部署、下載、同步、批次處理任務的即時完成度。
- **必填**：`percent`（別名 `value`，也支援頂層簡寫直接傳數字如 `"progress": 75`）。
- **可選**：`label`（≤ 80 字）、`status`（≤ 48 字）、`tone`。
- **特性**：`percent` 自動 clamp 到 `0~100`（布林值視為非法並捨棄）；屬於 **Surface v2 Tier 1 原生直出塊**，可直接投射至 iOS 桌面小工具、即時動態與靈動島（連同 `countdown`、`hero_kpi`、`metrics` 等 18 種 Tier 1~3 塊均支援統一投影，詳見 [Surface v2 規範](./realtime.html)）。

```bash
curl -X PUT "https://poster.example.com/api/v1/cards/docker-sync-01" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "ops",
    "title": "映像檔同步任務",
    "pinned": true,
    "summary": "正在同步 registry.example.com/app:v2.4.0",
    "blocks": [
      {"type": "progress", "label": "拉取映像檔層", "percent": 75, "status": "3/4 層已完成", "tone": "accent"}
    ]
  }'
```

### 5.3 `bilingual` 雙語對照

- **用途**：外文社群、新聞、論文摘要的中英/多語種對照閱讀。
- **必填**：`translation`（別名 `zh`、`target`）與 `original`（別名 `en`、`source`）**至少一個非空**。
- **可選**：`lang`（語種識別，≤ 16 字，如 `"en"` / `"ja"`）。
- **上限**：譯文與原文各 ≤ 100,000 字；兩段皆空時整塊捨棄。iOS 用戶端支援預設檢視切換（雙語 / 僅中文 / 僅原文）。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "rss/ai",
    "title": "新版本推論延遲降低 30%",
    "subtitle": "技術動態",
    "blocks": [
      {
        "type": "bilingual",
        "translation": "新版本已全量上線，推論延遲降低 30%，支援長上下文工具呼叫。",
        "original": "The new release is now live for all users with 30% lower latency and improved long-context tool use.",
        "lang": "en"
      }
    ],
    "url": "https://example.com/post/123"
  }'
```

### 5.4 `timeline` 時間線

- **用途**：事件流、發佈階段、告警處置紀錄。
- **必填**：`items`（陣列，最多 **30** 筆）。
- **每項欄位**：`time`（≤ 32 字；`> 1e9` 的數字時間戳自動格式化為 `HH:MM:SS`）、`title`（≤ 120 字）、`text`（≤ 1,000 字，別名 `message`/`desc`）、`tone`。
- **增量前插**：即時卡支援頂層 `timeline_append` 增量**前插**到最前，超出 30 筆自動截斷舊紀錄。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "release",
    "title": "支付服務故障演練紀錄",
    "blocks": [
      {
        "type": "timeline",
        "items": [
          {"time": 1732953600, "title": "流量切回主區", "text": "錯誤率恢復 0.00%", "tone": "success"},
          {"time": "16:28:12", "title": "觸發熔斷降級", "text": "自動切換至備區叢集", "tone": "warning"},
          {"time": "16:25:00", "title": "注入延遲故障", "text": "模擬資料庫 RTT +500ms", "tone": "neutral"}
        ]
      }
    ]
  }'
```

### 5.5 `markdown` 富文本塊

- **用途**：在任意位置插入多段富文本排版（相較於固定位置的頂層 `body`，`markdown` 塊可出現多次並與其他塊穿插）。
- **必填**：`text`（別名 `markdown`、`content`，≤ 200,000 字）。
- **支援語法**：H1–H3 標題、粗體/斜體/刪除線、GFM 表格、分隔線、任務清單 `- [x]`、程式碼塊、`![圖註](url)`。
- **注意**：無頂層簡寫鍵，必須放進 `blocks` 陣列。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "ops",
    "title": "每日巡檢報告",
    "blocks": [
      {
        "type": "markdown",
        "text": "### 核心服務狀態\n| 服務 | 節點數 | 狀態 |\n| --- | --- | --- |\n| API 閘道 | 6 | 正常 |\n| SQLite WAL | 1 | 正常 |\n\n### 待辦核對\n- [x] 憑證有效期限 > 30 天\n- [x] 磁碟使用率 < 70%"
      }
    ]
  }'
```

### 5.6 `gallery` 多圖畫廊

- **用途**：在正文任意位置插入多圖畫廊並指定排布方式。
- **必填**：`items` / `images` / `urls` 任一（支援陣列或逗號分隔字串）。
- **可選**：`layout` = `grid`（雙欄網格，預設）/ `hero`（首圖大圖 + 其餘堆疊）/ `stack`（逐張縱向堆疊並展示圖註）。
- **每項欄位**：`url`（別名 `src`）、`caption`（別名 `alt`，≤ 160 字）。
- **上限與策略**：最多 **16** 張；僅放行 `http(s)` 與 `/media/<sha256>.<ext>`，自動去重；點擊進入全螢幕燈箱並離線快取。無頂層簡寫鍵，`PATCH` 更新時須整體傳 `blocks`。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "camera",
    "title": "安防抓拍（3 張）",
    "blocks": [
      {
        "type": "gallery",
        "layout": "stack",
        "items": [
          {"url": "/media/0a1b2c3d.jpg", "caption": "前門攝影機 · 18:02:11"},
          {"url": "/media/4e5f6a7b.jpg", "caption": "庭院攝影機 · 18:02:14"}
        ]
      }
    ]
  }'
```

### 5.7 `html` 安全 HTML 排版塊

- **用途**：渲染自訂版面的日報、帳單卡片、複雜表格。
- **必填**：`html`（別名 `content`，≤ 200,000 字）。
- **可選**：`mode` = `inline`（預設）/ `sandbox`。
- **頂層簡寫**：支援頂層 `html` 或 `format: "html"` + `body`，配合 `html_mode` 指定模式。

#### 雙層安全白名單詳解

| 安全維度 | 具體策略 |
| --- | --- |
| **`inline` 允許標籤** | 61 個安全語意與排版標籤：`section`、`div`、`h1-h6`、`p`、`span`、`strong`、`em`、`a`、`img`、`table/thead/tbody/tr/th/td`、`ul/ol/li`、`code/pre`、`blockquote`、`details/summary` 等 |
| **連內容整塊剔除** | `script`、`noscript`、`iframe`、`object`、`embed`、`applet`、`svg`、`math`、`template`、`textarea`、`title`、`head` |
| **`sandbox` 額外禁止** | `form`、`input`、`button`、`select`、`base`、`meta`、`link` 等互動/劫持標籤 |
| **安全內嵌 CSS** | 允許 Flex/Grid、間距、邊框、圓角、字級、顏色；攔截 `url(`、`expression(`、`javascript:`、`vbscript:`、`@import`、`behavior:` |
| **`sandbox` 防點擊劫持** | 額外剝離 `position`、`inset`、`z-index`、`opacity`、`pointer-events`、`top/left/right/bottom`、`transform`、`filter`、`mask` |
| **連結與圖片策略** | 強制 `rel="noopener noreferrer"`；`sandbox` 下的 `<a href>` 與 `<img src>` 僅放行公網 HTTPS；iOS 端統一在停用 JS 的 `WKWebView` 中渲染並自動適配深淺色 |

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "billing",
    "title": "月度雲端資源帳單",
    "blocks": [
      {
        "type": "html",
        "mode": "inline",
        "html": "<section style=\"display:grid;gap:8px;padding:12px;border-radius:12px\"><h3>月度彙整</h3><p>本月總消費 <strong>¥328.50</strong>，較上月下降 12%。</p></section>"
      }
    ]
  }'
```

---

## 6. 頂層簡寫鍵與 `PATCH` / `lite=1` 能力邊界

`POST /api/v1/push` 與 `PUT / PATCH /api/v1/cards/<key>` 支援 5 個頂層簡寫鍵，正規化時自動合併進 `blocks`：
- `metrics`：若已有 `metrics` 塊則按 `key` 合併，否則插入 `blocks` 最前；
- `progress`：替換已有 `progress` 塊（保持位置），否則追加；
- `bilingual`：去重後追加；
- `timeline`：替換已有 `timeline` 塊，否則追加；
- `html`（或 `format="html"` + `body`）：追加 `html` 塊。

### 5.8 Blocks v2：19 種通用原生儀表板視覺化塊（v1.3.0+）

面向伺服器/維運監控、AI API 額度、財經行情、智慧家居、Uptime 巡檢與個人統計等通用場景，Poster 在 `poster.push.v1` 下向後相容擴充了 **19 種純原生視覺化塊**（iOS 端純 SwiftUI `Canvas` / `Path` 繪製，零 WebView 開銷；舊版本用戶端安全忽略不閃退）。

#### 公共可選中繼資料（適用於全部 v2 塊）

| 欄位 | 類型 | 預設值 | 說明 |
| --- | --- | --- | --- |
| `id` | `string` (≤48) | — | 卡片內唯一識別碼，供 `PATCH /api/v1/cards/<key>` 的 `patch_blocks` 定向增量更新 |
| `display` | `"both" \| "list" \| "detail"` | `"both"` | 精準控制該塊外露在即時卡清單頁，還是僅在點開詳情抽屜後展示 |
| `surface` | `"card" \| "plain"` | `"card"` | 是否套用圓角巢狀子卡底板（Nested Surface） |

#### 19 種 Blocks v2 逐塊規格速查

| 分類 | `type` | 核心欄位 | 上限與特性 |
| --- | --- | --- | --- |
| **版面骨架** | `section` | `title`（必填）、`subtitle?`、`icon?`（SF Symbol/Emoji）、`tone?`、`badge?`、`collapsible?` | 彩色圖示分區標頭 |
| **版面骨架** | `row` | `items`（固定 2 個子塊）、`ratio?: [w1, w2]` | Bento 2 欄比例混排（禁止巢狀 `row`，大字級自動折行） |
| **版面骨架** | `callout` | `text`（必填）、`title?`、`icon?`、`tone?` | 語意醒目提示 / 告警條（`text` ≤ 500 字） |
| **版面骨架** | `divider` | `label?`（≤32） | 輕分隔線或置中微標題分隔 |
| **儀表數值** | `hero_kpi` | `label`、`value`、`unit?`、`delta?`、`delta_tone?`、`badge?`、`sparkline?`（≤60 點）、`caption?` | 大字號焦點主指標 + 漲跌膠囊 + 右側迷你折線 |
| **儀表數值** | `stat_grid` | `columns?: 2\|3\|4`、`items: [{label, value, unit?, sub?, tone?}]` | 最多 16 項，左側彩色直條高密度網格 |
| **儀表數值** | `rings` | `style: "single"\|"segmented"\|"concentric"`、`rings: [{label, value, max, tone}]`、`center_text?`、`center_sub?`、`stats?` | 1~4 環，支援單環、多色分段環、Apple Watch 同心三環及左側明細 |
| **儀表數值** | `gauge` | `value`、`min?`、`max`、`label?`、`display_value?`、`unit?`、`tone?`、`zones?: [{to, tone}]` | 210° 半圓刻度儀表板，最多 5 段顏色區間 |
| **儀表數值** | `bar_stack` | `segments: [{label, value, display?, tone}]`、`title?`、`total_label?`、`show_legend?` | 1~8 段單行多色堆疊佔比條 |
| **圖表趨勢** | `chart` | `kind: "line"\|"area"\|"bar"\|"step"`、`series: [{key, label, tone, values?, metric_key?, latest?}]`、`unit?`、`y_min?`、`y_max?`、`height?`(60~220)、`show_grid?`、`x_labels?`、`footer_stats?` | 1~4 系列，每系列 ≤ 120 點；支援 `patch_blocks` 滑動視窗追加 |
| **圖表趨勢** | `donut` | `items: [{label, value, display?, tone}]`、`title?`、`center_text?`、`center_sub?` | 1~8 項分類環形圓餅圖 + 右側圖例 |
| **圖表趨勢** | `heatmap` | `levels: number[]`（每格 `0..4`）、`columns?`(4~24)、`tone?`、`title?`、`legend_min?`、`legend_max?` | 最多 168 格，GitHub 風格強度熱度矩陣 |
| **清單狀態** | `table` | `columns: [{label, align?}]`、`rows: [[cell]]`（cell 支援字串或 `{text, tone?, mono?, badge?, dot?, percent?}`） | 2~6 欄、≤ 25 列（清單頁精簡展示前 4 列） |
| **清單狀態** | `status_strip` | `points: ("ok"\|"warn"\|"down"\|"empty")[]`、`title?`、`uptime?`、`latency?`、`tone?`、`start_label?`、`end_label?` | 最多 60 格 Uptime 心跳狀態條；支援 `patch_blocks` 追加心跳點 |
| **清單狀態** | `node_grid` | `columns?: 2\|3\|4`、`items: [{name, status: "ok"\|"warn"\|"down"\|"idle", value?, sub?}]` | 最多 24 節點的多節點狀態方陣 |
| **清單狀態** | `rank_bars` | `items: [{label, value, max?, display?, tone}]`、`title?` | 最多 12 項，帶水平比例底條排行清單 |
| **執行態** | `steps` | `direction?: "horizontal"\|"vertical"`、`items: [{label, status: "done"\|"active"\|"failed"\|"pending", detail?}]` | 最多 8 步階段流水線 |
| **執行態** | `log_tail` | `lines: [{ts?, level?: "info"\|"warn"\|"error"\|"debug", text}]`、`title?`、`max_lines?`(3~12) | 最多 30 行深色等寬終端機日誌窗；支援 `patch_blocks` 追加日誌 |
| **執行態** | `countdown` | `label`、`target_ts`（Unix 秒或 ISO-8601）、`mode: "countdown"\|"elapsed"`、`tone?`、`finished_text?` | 用戶端本機每秒自驅動正/倒數計時，零網路推播流量 |

---

| 端點 | `blocks` 全量支援 | 頂層簡寫支援 | 邊界說明 |
| --- | --- | --- | --- |
| `POST /api/v1/push` | 26 種（7 基礎 + 19 v2） | 5 種 | `gallery` / `markdown` 及全部 v2 塊放進 `blocks` |
| `PUT /api/v1/cards/<key>` | 26 種（7 基礎 + 19 v2） | 5 種 | 固定 `mode=upsert`，覆寫整張卡片 |
| `PATCH /api/v1/cards/<key>` | 傳入時整體替換 + **`patch_blocks` 按 `id` 局部補丁** | 5 種 + `timeline_append` | 支援 `chart.append` / `log_tail.append_lines` / `status_strip.append_point` / 原地替換 / `remove: true`（含 `row` 子塊） |
| `GET /api/app/messages?lite=1` | `metrics`（前 3 項）+ `progress` + 最多 2 個輕量 v2 預覽塊 | — | 其餘塊與 `display:"detail"` 標記 `truncated=true`，打開詳情拉取 `GET /api/app/messages/<id>` |

---

## 7. 三種標準互動動作（`actions`，最多 8 項）

| `type` | 必填 | 可選 | 別名 / 預設值 | URL 與安全策略 |
| --- | --- | --- | --- | --- |
| `open_url` | `label`、`url` | `tone` | `type:"url"`、`url→value`；缺省 `type` 視為 `open_url`；`tone` 預設 `neutral` | `http(s)`（iOS 外部開啟僅放行 HTTPS） |
| `copy` | `label`、`value` | `tone` | `value→text`；`value` ≤ 4,000 字 | 點擊一鍵複製到剪貼簿 |
| `webhook` | `label`、`url` | `method`、`tone` | `url→value`；`method` ∈ `GET`/`POST`（預設 `POST`） | **僅公網 `http(s)`**，伺服器端代發並強制 SSRF + DNS Pinning 校驗 |

```json
"actions": [
  {"type": "open_url", "label": "打開監控大盤 ↗", "url": "https://grafana.example.com", "tone": "accent"},
  {"type": "copy", "label": "複製發佈單號", "value": "REL-20261214", "tone": "neutral"},
  {"type": "webhook", "label": "確認放量", "url": "https://ci.example.com/api/promote", "method": "POST", "tone": "success"}
]
```

---

## 8. 正規化清洗規則與七塊全量混排範例

### 8.1 非法輸入靜默正規化

```json
// 請求輸入
{"blocks": [
  {"type": "kv", "data": {"95": "7.94"}},
  {"type": "progress", "value": 180},
  {"type": "bilingual"},
  {"type": "unknown_block", "text": "ignored"}
]}

// 後端正規化後入庫的 blocks
[
  {"type": "metrics", "items": [{"key": "95", "label": "95", "value": "7.94", "unit": "", "delta": "", "tone": "accent"}]},
  {"type": "progress", "label": "", "percent": 100, "tone": "accent"}
]
```

### 8.2 七塊全量混排完整範例

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Idempotency-Key: release-v2.4.0-daily" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/release",
    "parent_channel_name": "維運監控",
    "channel_name": "灰階發佈",
    "thread": "發佈日報",
    "title": "v2.4.0 灰階日報",
    "subtitle": "正式叢集 us-east-1",
    "level": "timeSensitive",
    "tone": "accent",
    "tags": ["發佈", "灰階"],
    "copy": "v2.4.0-build.18",
    "blocks": [
      {"type": "markdown", "text": "### 今日概覽\n全部核心節點健康檢查通過，詳見下方指標。"},
      {"type": "metrics", "items": [
        {"key": "qps", "label": "峰值 QPS", "value": "12,480", "unit": "req/s", "delta": "+8%", "tone": "success"},
        {"key": "err", "label": "錯誤率", "value": "0.02", "unit": "%", "delta": "-0.01%", "tone": "success"}
      ]},
      {"type": "progress", "label": "灰階進度", "percent": 75, "status": "3/4 批次", "tone": "accent"},
      {"type": "timeline", "items": [
        {"time": "16:30:00", "title": "第 3 批放量", "text": "75% 流量切換完成", "tone": "success"}
      ]},
      {"type": "bilingual", "translation": "灰階驗證通過，準備全量。", "original": "Canary verified, ready for 100% rollout.", "lang": "en"},
      {"type": "gallery", "layout": "hero", "items": [
        {"url": "https://example.com/dashboard.png", "caption": "即時監控大盤"}
      ]},
      {"type": "html", "mode": "inline", "html": "<section style=\"display:grid;gap:8px\"><h4>發佈結論</h4><p>各項 SLO 指標均優於基準線。</p></section>"}
    ],
    "actions": [
      {"type": "open_url", "label": "檢視大盤 ↗", "url": "https://grafana.example.com", "tone": "accent"},
      {"type": "copy", "label": "複製版本號", "value": "v2.4.0-build.18"},
      {"type": "webhook", "label": "確認全量發佈", "url": "https://ci.example.com/promote", "method": "POST", "tone": "success"}
    ]
  }'
```

---

## 八、自由畫布 `card_layout`、股票 K 線與 Blocks v3 / v4（v1.8–v1.10，共 106 種 Block）

自 `v1.8.0` 至 `v1.10.0`，Poster 擴展至 **106 種跨產業原生 Block 元件**（`max_blocks: 128`）：
- **自由畫布 `card_layout`**：支援 `mode: "free"`、`header: "hidden"`（任意 Block 充當自訂頁頭）、`footer`、`padding`、`span: "full"`、`spacing`、縱列容器 `stack` 與單塊 `full_preview` / `height`。
- **原生互動股票 K 線 `candlestick`（`kline`/`ohlc`）**：支援拖動十字游標查價、縮放、`MA/EMA/BOLL/VWAP`、`volume/macd/rsi`、美/A 股配色與即時 Tick 增量更新。
- **Blocks v3（16 種）**：`ticker_strip`、`order_book`、`allocation`、`radar`、`spark_list`、`waterfall`、`bullet`、`checklist`、`diff`、`code`、`kv_grid`、`weather`、`flight`、`calendar_grid`、`link_card`、`badges`。
- **Blocks v4（跨 11 大產業 62 種）**：涵蓋金融（7）、AI/MLOps（6）、維運/DevOps（7）、高階視覺化（7）、電商物流（5）、智慧家庭/IoT/車載（6）、健康運動（5）、體育媒體（5）、出行票務（4，含原生 QR Code）、辦公教育（6，含翻轉閃卡）與驗證碼/檔案/視覺橫幅（4）。

### 即時卡清單預覽「零裁切 · 整塊容量裝箱」與頭尾規範（硬規定）

- **總容量（零裁切）**：標準模式 **`3U`**（約 `240pt`）；自由畫布 **`4U`**（約 `320pt`，`card_layout.max_preview_units: 1..4`）。放得下整塊顯示，放不下移至詳情頁。
- **四檔容量**：**XL(`4U`)** `candlestick`（獨占 1 個）；**L(`3U`)** 大圖 `chart`/`radar`/`order_book`/`treemap` 等（可配 1 個 `1U` 頁頭）；**M(`2U`)** 標準元件（最多 2 個）；**S(`1U`)** 輕量條形元件（最多 4 個）。
- **頭尾與自動收納**：標題 ≤ 2 行、副標題 ≤ 1 行、唯一狀態徽章與頻道膠囊、頁尾極簡時間 + `+N`；`已完成`、`失敗` 與 **`已過期（stale）`** 卡片預設自動收起至「已結束」摺疊區（傳 `hide_after: -1` 可常駐）。
