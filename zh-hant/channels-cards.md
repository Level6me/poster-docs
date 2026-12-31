---
title: 三級頻道與即時資料卡片
section: 協定與內容規範
prev_title: 訊息規範與 7 種內容塊
prev_url: ./blocks-reference.html
next_title: 推播與 HTTP API 全量手冊
next_url: ./api-reference.html
---

# 三級頻道與即時資料卡片

Poster 原生支援**三級父子頻道目錄自動歸類**與**可原地靜默刷新的即時資料卡片（Live Cards）**，適用於把大量專案通知按業務域井井有條地組織起來，並將高頻變化的狀態看板與 iOS 靈動島連動。

---

## 1. 三級頻道層級與自動歸類

Poster 的頻道表透過 `parent_id` 維護最多**三級層級（一級分類 → 二級分類 → 三級分類）**，並在首次收到推播時自動建立不存在的頻道。

### 1.1 兩種宣告方式

#### 方式 1：斜線路徑寫法（推薦）
在 `channel` 中直接用 `/` 分隔父子頻道，同時傳入父子顯示名稱、圖示與語意色：

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/prod",
    "parent_channel_name": "維運監控",
    "parent_channel_icon": "🛠️",
    "parent_channel_color": "indigo",
    "channel_name": "正式叢集",
    "channel_icon": "https://cdn.example.com/icons/k8s.png",
    "channel_color": "danger",
    "title": "節點記憶體告警",
    "body": "node-03 記憶體使用率達到 92%，請及時排查。",
    "level": "timeSensitive"
  }'
```

#### 方式 2：獨立 `subchannel` 欄位（同樣相容極簡 URL）

```bash
curl -G "https://poster.example.com/p/pst_your_push_key/CI建置完成/main分支測試通過" \
  --data-urlencode "channel=dev" \
  --data-urlencode "subchannel=ci" \
  --data-urlencode "channel_icon=🚀"
```

### 1.2 頻道層級彙整與圖示保護規則

1. **自動統計上卷**：查詢頻道清單時，父頻道的 `unread`、`total`、`live_cards` 自動彙整自身及全部後代子頻道，同時保留直屬計數（`direct_unread`、`direct_total`、`direct_live_cards`）。
2. **下鑽查詢與批次已讀**：按父頻道篩選訊息流、執行緒流、執行一鍵已讀或按範圍清空時，伺服器端自動涵蓋其下所有多級子頻道。
3. **預設名稱/圖示自動回填與鎖定保護**：
   - 推播時攜帶的 `channel_name` / `channel_icon` / `parent_channel_name` / `parent_channel_icon` 會在新建頻道或頻道仍處於預設佔位狀態時自動回填；
   - 若使用者已在 iOS 用戶端手動編輯並鎖定圖示（`icon_locked = 1`），後續推播預設不覆寫，除非本次請求明確傳入 `"channel_icon_force": true`。
4. **勿擾繼承**：子頻道未單獨設定 `quiet_start` / `quiet_end` 時，自動繼承所屬父頻道的勿擾時段。
5. **級聯刪除**：刪除一個父頻道會級聯刪除其下所有多級子頻道及名下全部訊息、即時卡與歷史紀錄。

---

## 2. 即時資料卡片（`live_card`）全生命週期

與普通訊息不同，即時資料卡片以 **`card_key`** 為唯一主鍵（同信箱內 `UNIQUE(owner_key_id, card_key)`），持續原地刷新而不產生多則重複訊息，預設不計入未讀數。

### 2.1 兩種卡片模式（`card_mode`）

| `card_mode` | 適用場景 | 用戶端徽章 | 自動流轉規則 |
| --- | --- | --- | --- |
| **`persistent`** *(預設)* | 常駐監控看板（油價、股價、伺服器負載、天氣） | 綠色「即時」 | 持續展示；若設定 `stale_after` 且逾時未更新，自動衍生 `stale`（已過期）提示 |
| **`process`** | 有明確終點的過程任務（CI 建置、映像檔同步、批次匯入、天氣預警倒數計時） | 藍色「進度」 | 進度達 `100%` 或到達 `ends_at` 自動流轉為 `completed`，並按 `hide_after` 自動收納進「已結束」摺疊區 |

### 2.2 卡片狀態與自動隱藏控制

| 欄位 | 說明 |
| --- | --- |
| `card_state` | `live`（進行中）/ `paused`（已暫停）/ `completed`（已完成）/ `failed`（失敗） |
| `state_label` | 自訂短狀態文案（≤ 24 字，如 `已休市`、`已簽收`、`發佈完成`） |
| `stale_after` | 秒數；超過該時間無新推播時自動顯示「資料陳舊」狀態 |
| `ends_at` / `ends_in` | 進度卡計畫結束時間（Unix 時間戳、ISO-8601 或相對秒數 `ends_in`） |
| `hide_after` | 進度卡結束後的自動隱藏延遲秒數（預設 `0` 立即收納，`-1` 永不自動隱藏） |
| `complete_ttl` | 進入終態後自動從資料庫徹底清理的秒數 |

> **恢復活躍**：對已結束/已隱藏的卡片再次 `PATCH` 為 `"card_state": "live"`（或將 `ends_at` 延後至未來），卡片會立刻恢復顯示並清除舊的結束時間。

### 2.3 刷新頻率規範（推播端主導 · 最低 1 秒間隔）

- **刷新節奏由推播端自行控制**：不同業務的即時卡可依實際需求決定推播頻率（如行情/建置進度 `1~5 秒`、服務監控 `10~60 秒`、油價/天氣按小時更新），用戶端不額外限制業務節拍。
- **協定最低刷新間隔為 `1 秒`（1 次/秒/卡）**：低於 `1 秒` 的高頻連續 `PATCH` 會按 `1 秒` 週期自動合併最新畫面幀，防止行動端過度重繪與耗電；關鍵狀態切換（如 `live → completed / failed`）與新增卡片不受延遲影響、即時生效。

### 2.4 按塊局部增量更新（`patch_blocks`）與 Bento 清單外露

結合 **Blocks v2（99 種 Blocks v2/v3/v4 原生視覺化與跨產業元件）**，即時卡不再侷限於單一指標磚塊，清單頁直接以 Bento 巢狀子卡原生渲染最多 6 個視覺化塊（自動略過 `display: "detail"`），點開詳情抽屜展示完整分區。

在 1Hz 高頻監控場景下，無需每次 `PATCH` 重傳整張卡片的 `blocks` 陣列，只需提交 **`patch_blocks`** 按 `block.id` 定向更新：

- **圖表滑動視窗追加**：`{"id": "net-eth0", "append": {"up": 6.7, "down": 5.5}, "latest": {"up": "6.7 K/s", "down": "5.5 K/s"}}`（自動保留最近 120 點）
- **終端機日誌追加**：`{"id": "deploy-log", "append_lines": [{"ts": "11:32:01", "level": "info", "text": "healthy"}]}`（自動保留最近 30 行）
- **心跳格追加**：`{"id": "api-up", "append_point": "ok", "uptime": "99.98%", "latency": "28 ms"}`（自動保留最近 60 格）
- **原地替換欄位 / 移除塊**：支援直接覆寫同 `id` 塊的任意欄位（含 `row` 內部子塊），或傳 `{"id": "...", "remove": true}` 動態移除。

---

## 3. 實戰場景完整範例

### 場景 A：行情 / 油價常駐即時看板（自動繪製趨勢折線 + 閾值彈窗）

```bash
# 1. 首次建立置頂即時卡（PUT 固定 kind=live_card, mode=upsert）
curl -X PUT "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "market/oil",
    "parent_channel_name": "行情監測",
    "channel_name": "今日油價",
    "title": "汽油價格看板",
    "pinned": true,
    "stale_after": 86400,
    "metrics": [
      {"key": "92", "label": "92#汽油", "value": "7.45", "unit": "元/公升", "tone": "accent"},
      {"key": "95", "label": "95#汽油", "value": "7.94", "unit": "元/公升", "tone": "danger"}
    ]
  }'

# 2. 定時靜默刷新（預設 notify=false 不打擾鎖定畫面，自動追加 history 折線採樣點）
curl -X PATCH "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "metrics": {"95": {"value": "7.88", "delta": "-0.06", "tone": "success"}},
    "timeline_append": {"title": "例行調價", "text": "95# 汽油下調至 7.88 元/公升", "tone": "success"}
  }'

# 3. 突破預警閾值時，明確傳 notify=true + level=timeSensitive 觸發鎖定畫面提醒
curl -X PATCH "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "notify": true,
    "level": "timeSensitive",
    "summary": "95# 汽油跌破 7.80 元預警線",
    "metrics": {"95": {"value": "7.76", "delta": "-0.12", "tone": "success"}}
  }'
```

### 場景 B：過程任務進度卡 + Surface v2 桌面/鎖屏小工具連動

```bash
# 1. 啟動過程任務並經 surface.live_activity="start" 遠端直接拉起靈動島與即時動態
curl -X PUT "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/ci",
    "title": "正式叢集發佈 #42",
    "card_mode": "process",
    "ends_in": 600,
    "hide_after": 300,
    "pinned": true,
    "summary": "正在建置容器映像檔",
    "progress": {"label": "發佈流水線", "percent": 25, "status": "1/4 建置映像檔", "tone": "accent"},
    "surface": {
      "live_activity": "start",
      "template": "progress",
      "icon": "shippingbox.fill",
      "compact_trailing": "25%"
    }
  }'

# 2. 背景推進進度（同步原地刷新 iOS 靈動島、鎖定畫面即時動態與桌面小工具，完成後 30s 自動解散）
curl -X PATCH "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "card_state": "completed",
    "summary": "全部節點滾動升級完成",
    "progress": {"percent": 100, "status": "4/4 已完成", "tone": "success"},
    "state_label": "上線成功",
    "surface": {"live_activity": "end", "dismiss_after": 30},
    "notify": true
  }'

# 3. 如需手動撤回卡片
curl -X DELETE "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key"
```

### 場景 C：Blocks v2 多分區監控即時看板（Bento + 1Hz 按塊局部追加）

```bash
# 1. 建立含三環負載 + 分段環 + 雙折線網卡 + 詳情頁磁碟表的 Bento 即時看板
curl -X PUT "https://poster.example.com/api/v1/cards/server-node-01" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/servers",
    "title": "node-01.example.com",
    "subtitle": "2C 1.1G · Linux",
    "pinned": true,
    "blocks": [
      {"type": "section", "title": "CPU", "icon": "cpu", "tone": "accent", "badge": "2 C"},
      {
        "type": "rings",
        "id": "ring-cpu",
        "style": "segmented",
        "center_text": "16%",
        "rings": [
          {"label": "系統", "value": 7.4, "max": 100, "tone": "warning"},
          {"label": "使用者", "value": 5.7, "max": 100, "tone": "danger"},
          {"label": "I/O", "value": 2.8, "max": 100, "tone": "success"}
        ],
        "stats": [
          {"label": "系統", "value": "7.4%", "tone": "warning"},
          {"label": "使用者", "value": "5.7%", "tone": "danger"},
          {"label": "I/O", "value": "2.8%", "tone": "success"},
          {"label": "閒置", "value": "83.8%", "tone": "neutral"}
        ]
      },
      {"type": "section", "title": "磁碟分割區", "icon": "internaldrive", "tone": "warning", "display": "detail"},
      {
        "type": "table",
        "id": "disk-tbl",
        "display": "detail",
        "columns": [{"label": "名稱"}, {"label": "已用", "align": "trailing"}, {"label": "大小", "align": "trailing"}, {"label": "已用%", "align": "trailing"}],
        "rows": [[{"text": "/dev/sda2", "mono": true}, {"text": "9 G", "mono": true}, {"text": "21 G", "mono": true}, {"text": "44%", "percent": 44, "tone": "success"}]]
      },
      {"type": "section", "title": "網卡 eth0", "icon": "network", "tone": "indigo"},
      {
        "type": "chart",
        "id": "net-eth0",
        "kind": "area",
        "height": 100,
        "unit": "KB/s",
        "y_min": 0,
        "series": [
          {"key": "up", "label": "UP ↑", "tone": "success", "latest": "6.7 K/s", "values": [0.2, 0.4, 6.2, 3.1, 6.7]},
          {"key": "down", "label": "DOWN ↓", "tone": "accent", "latest": "5.5 K/s", "values": [0.1, 0.3, 2.8, 2.1, 5.5]}
        ]
      }
    ]
  }'

# 2. 1Hz 極輕增量刷新：僅更新 CPU 環並給網卡曲線追加最新 1 個採樣點
curl -X PATCH "https://poster.example.com/api/v1/cards/server-node-01" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "patch_blocks": [
      {"id": "ring-cpu", "center_text": "21%", "rings": [{"label": "系統", "value": 9.1, "max": 100, "tone": "warning"}, {"label": "使用者", "value": 8.4, "max": 100, "tone": "danger"}, {"label": "I/O", "value": 3.5, "max": 100, "tone": "success"}]},
      {"id": "net-eth0", "append": {"up": 8.2, "down": 6.1}, "latest": {"up": "8.2 K/s", "down": "6.1 K/s"}}
    ]
  }'
```

### 即時卡清單預覽「零裁切 · 整塊容量裝箱」與頭尾規範（硬規定）

- **總容量（零裁切）**：標準模式 **`3U`**（約 `240pt`）；自由畫布 **`4U`**（約 `320pt`，`card_layout.max_preview_units: 1..4`）。放得下整塊顯示，放不下移至詳情頁。
- **四檔容量**：**XL(`4U`)** `candlestick`（獨占 1 個）；**L(`3U`)** 大圖 `chart`/`radar`/`order_book`/`treemap` 等（可配 1 個 `1U` 頁頭）；**M(`2U`)** 標準元件（最多 2 個）；**S(`1U`)** 輕量條形元件（最多 4 個）。
- **頭尾與自動收納**：標題 ≤ 2 行、副標題 ≤ 1 行、唯一狀態徽章與頻道膠囊、頁尾極簡時間 + `+N`；`已完成`、`失敗` 與 **`已過期（stale）`** 卡片預設自動收起至「已結束」摺疊區（傳 `hide_after: -1` 可常駐）。
