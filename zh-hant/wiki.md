---
title: Wiki 總覽與 AI 接入
section: 快速上手
next_title: 推播接入指南與程式碼範本
next_url: ./push-guide.html
---

# Poster 技術 Wiki 總覽

**Poster** 是一套輕量、自託管的個人推播通知與即時資料卡片系統，圍繞原生 **iOS 用戶端** 與自有推播協定 **`poster.push.v1`** 建構。伺服器端已在 GitHub 基於 **Apache-2.0** 授權條款開源（[Level6me/poster](https://github.com/Level6me/poster)），採用單行程 Python + SQLite WAL 架構，零 Redis / MQ 重依賴，支援毫秒級 APNs / SSE 即時觸達、三級頻道自動歸類與獨立金鑰多信箱隔離。

---

## 一行提示詞讓 AI 自動接入任何專案

將下面這行提示詞發給任意 AI 程式設計助手（可在末尾補充你的具體推播需求）：

```text
閱讀 https://poster.level6.me/llms.txt 並按規範為當前專案接入 Poster 推播。
```

> **AI 專用純文字入口**：[`/llms.txt`](./llms.txt)（精簡總綱與防打擾指引） · [`/llms-full.txt`](./llms-full.txt)（單檔案完整接入規範，零 HTML 雜訊，適合所有 AI Agent 一次抓取）。

---

## 文件目錄

### 一、快速上手
1. **[Wiki 總覽與 AI 接入](./wiki.html)**（本頁）：系統定位、AI 一行接入提示詞與全站文件地圖。
2. **[推播接入指南與程式碼範本](./push-guide.html)**：推播形態選型決策、環境變數與安全紅線、5 秒發出第一則推播、Python / Node.js / Go / Shell / GitHub Actions 零依賴完整範本與 AI 驗收清單。

### 二、協定與內容規範
3. **[訊息規範與結構化內容塊](./blocks-reference.html)**：`poster.push.v1` + **Blocks v2** 完整技術參考——資料模型分層、全部頂層欄位與別名、4 種推播級別（`level`）、9 種語意色（`tone`）、7 種基礎內容塊 + **99 種 Blocks v2/v3/v4 原生視覺化與跨產業元件**（`section` / `row` / `hero_kpi` / `stat_grid` / `rings` / `gauge` / `bar_stack` / `chart` / `donut` / `heatmap` / `table` / `status_strip` / `node_grid` / `rank_bars` / `steps` / `log_tail` / `countdown` / `callout` / `divider`）、3 種互動動作（`actions`）與 HTML 安全白名單。
4. **[三級頻道與即時資料卡片](./channels-cards.html)**：一級/二級/三級頻道層級自動建立與中繼資料回填（`parent_channel_*`、`channel_*`）、即時卡片生命週期（`card_mode` / `card_state` / `stale_after` / `ends_in` / `hide_after`）、`PUT / PATCH / DELETE` 與 **`patch_blocks` 按塊 1Hz 局部增量刷新**、Bento 看板外露與 iOS 靈動島連動。
5. **[推播與 HTTP API 全量手冊](./api-reference.html)**：全部推播寫入端點、極簡短網址 `/p/<key>/...`、`Idempotency-Key` 冪等去重、媒體上傳與讀取、契約探針、用戶端應用介面 `/api/app/*` 及回應/錯誤碼排查表。

### 三、系統架構與安全
6. **[核心架構與資料模型](./architecture.html)**：伺服器端模組分層、獨立金鑰多信箱隔離機制、SQLite WAL + FTS5 `trigram` 全文索引、完整資料表結構與多級分類統計上卷規則。
7. **[即時推播、APNs 與 SSE](./realtime.html)**：原生 iOS APNs HTTP/2 連線與 ES256 JWT 自動輪換、4KB 酬載自動裁剪策略、NSE 富媒體附件預先快取、RFC 9180 HPKE 端到端加密、靜默撤回與角標同步、SSE `Last-Event-ID` 斷線補償及頻道勿擾時段。
8. **[安全架構與最佳實踐](./security.html)**：四層驗證邊界、裝置證明（`device_id` + `device_secret`）防劫持、工作階段撤銷與全域強制登出、可信反向代理設定、出站 Webhook 雙階段 SSRF + DNS Pinning 防護、富文本與 HTML 消毒及媒體閱後即焚。

### 四、部署與排障
9. **[部署維運、環境變數與 FAQ](./deployment.html)**：Docker Compose 安全強化部署、本機 Python 執行、Nginx / Caddy HTTPS 反向代理（含 SSE 零緩衝調校）、SQLite WAL 線上熱備還原、全量環境變數參考表與高頻故障排除 FAQ。
