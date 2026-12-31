---
title: 推播接入指南與程式碼範本
section: 快速上手
prev_title: Wiki 總覽與 AI 接入
prev_url: ./wiki.html
next_title: 訊息規範與 106 種原生內容塊
next_url: ./blocks-reference.html
---

# 推播接入指南與程式碼範本

> **技術支援與聯絡方式**：如在使用、部署或接入過程中遇到問題，歡迎寄送郵件至 [me@level6.me](mailto:me@level6.me)，或前往 GitHub 提交 Issue：[https://github.com/Level6me/poster](https://github.com/Level6me/poster)。

本頁涵蓋將任意專案快速接入 Poster 推播的全部核心步驟：選型決策、AI 面向使用者的降噪提示紅線、環境變數與安全紅線、極簡短網址與標準 JSON 呼叫、多語言零依賴程式碼範本以及 AI 接入驗收清單。

> **AI 程式設計助手推薦入口**：優先讀取純文字全量規範 [`https://poster.level6.me/llms-full.txt`](https://poster.level6.me/llms-full.txt)，並在已設定 `POSTER_URL` 時探測 `GET ${POSTER_URL}/api/v1/schema` 取得目標伺服器端精確契約。

---

## 1. 快速選型決策

在撰寫推播程式碼前，根據業務特徵選擇最適合的推播形態、通知等級與介面：

| 業務場景 | 推薦形態與通知等級 | 推薦端點 | 核心優勢 |
| --- | --- | --- | --- |
| 一次性事件通知（建置完成、訂單提醒、日報） | 普通訊息（`kind: "message"`，`level: "active"`） | `POST /api/v1/push` | 保留完整歷史紀錄，支援 **26 種**結構化與儀表板內容塊、圖片與互動按鈕 |
| **高頻資訊 / 社群媒體 / RSS / 新聞流** | 普通訊息（`kind: "message"`，**`level: "passive"`** + 可選 `bilingual` 塊） | `POST /api/v1/push` | 不響鈴、不亮屏、**不計入 App/Dock 紅色未讀角標**，收件匣頂部膠囊收納不打斷閱讀 |
| 重要告警 / 驗證碼 / 需穿透勿擾模式 | 普通訊息（`level: "timeSensitive"`；敏感資訊加 `privacy: true` + `ttl`） | `POST /api/v1/push` | 穿透專注模式與頻道勿擾時段；敏感內容鎖定畫面自動去識別化、到期自毀 |
| 極簡指令碼 / Cron / Webhook 一行通知 | 普通訊息 | `GET / POST /p/<key>/<title>/<body>` | 無需組裝 JSON，一條 `curl` 即可發出 |
| 持續變化的狀態看板（任務進度、行情油價、伺服器負載、天氣預警） | 即時卡片（`kind: "live_card"`，`PATCH` 預設 `notify: false`） | `PUT /api/v1/cards/<card_key>` + `PATCH /api/v1/cards/<card_key>` | 同鍵覆寫不洗版，支援 1Hz `patch_blocks` 局部刷新與 iOS 靈動島 |
| 網路不穩定需防止重試產生重複通知 | 普通訊息 + 冪等標頭 | `POST /api/v1/push` + `Idempotency-Key` | 伺服器端依冪等鍵自動去重，不重複響鈴 |

### 1.1 AI 面向使用者的必問與必提示清單（防打擾與體驗紅線）

若你是 AI Bot，在為使用者的專案接入 Poster 前，**必須先結合業務特徵主動向使用者確認通知等級、推播形態（普通訊息 vs 即時卡）、頻道規劃與隱私遮罩方案**，並核對以下事項：

1. **高頻資訊務必降噪**：社群媒體（X/微博）、RSS、新聞與高頻爬蟲預設建議設為 `level: "passive"`（靜音且不計入 App/Dock 角標），僅特別關注或關鍵字命中才升為 `active` / `timeSensitive`，防止手機被洗版轟炸。
2. **持續變動資料優先即時卡**：監控指標、任務進度、行情與倒數計時應使用 `PUT/PATCH /api/v1/cards/<key>` 原地更新，而非迴圈發送普通訊息。
3. **審慎區分告警級別**：日常告警用 `timeSensitive` 即可穿透勿擾與專注模式；`critical` 僅用於極端災難告警且受 iOS 特殊權限約束。
4. **外連配圖防追蹤說明**：iOS 鎖定畫面擴充功能（NSE）預設攔截第三方外連圖片以防公網 IP 追蹤；若需鎖定畫面穩定顯示配圖，應先呼叫 `POST /api/v1/media` 上傳至同源伺服器，或提醒使用者在 App「安全與隱私」手動開啟外連拉取。
5. **敏感內容遮罩與自毀**：驗證碼、金鑰、帳單等推播應主動建議加上 `privacy: true`、`ttl` 與 `copy`（一鍵複製膠囊，支援複製即已讀與剪貼簿定時清空）。
6. **外語內容雙語排版**：海外貼文/外文資訊建議使用 `bilingual` 塊，用戶端支援雙語/僅中文/僅原文一鍵切換。
7. **限流與聚合保護**：單一金鑰預設限流 240 次/分鐘，即時卡更新間隔建議 `>= 1s`；重放/重試務必帶 `Idempotency-Key`；批次項目過多時建議改發彙整日報。
8. **頻道規劃與最小權限子金鑰**：先確認一/二/三級頻道名稱、圖示與歸類，並建議使用者在 App「設定 → 金鑰管理」為本專案單獨建立限定頻道（支援逗號多選如 `ops,ci`）與有效期限的子金鑰，同時告知可設定頻道勿擾時段與自動保留天數。

---

## 2. 憑證設定與安全紅線

接入任何專案時，**必須遵守以下 4 條規範**：

1. **統一透過環境變數注入**（嚴禁將真實伺服器位址或金鑰寫死進原始碼）：
   - `POSTER_URL`：Poster 伺服器端根位址，例如 `https://poster.example.com`（末尾不帶 `/`）
   - `POSTER_KEY`：Poster 推播金鑰，形如 `pst_xxxxxxxx`
2. **保護 `.env` 與版本庫**：若在專案本機寫入 `.env`，必須確認 `.env` 已加入 `.gitignore`，版本庫中僅提交不含真實金鑰的 `.env.example`。
3. **日誌與輸出脫敏**：嚴禁在日誌、終端機輸出或例外堆疊中明文列印 `POSTER_KEY` 或包含金鑰的 `/p/<key>/...` 完整 URL。
4. **逾時與容錯隔離**：所有推播請求必須設定合理逾時（推薦 `5s`~`10s`）並捕捉例外，絕不因通知網路抖動阻塞或拖垮主業務。

### 驗證方式（推薦第一種）

| 驗證方式 | 適用端點 | 範例 |
| --- | --- | --- |
| `Authorization: Bearer <POSTER_KEY>` | `/api/v1/*` 全部端點（最推薦） | `-H "Authorization: Bearer $POSTER_KEY"` |
| `X-Poster-Key: <POSTER_KEY>` | `/api/v1/*` 與 `/api/app/*` | `-H "X-Poster-Key: $POSTER_KEY"` |
| URL 路徑攜帶 `/p/<POSTER_KEY>/...` | 僅極簡短網址入口 | `https://poster.example.com/p/$POSTER_KEY/標題/正文` |

---

## 3. 5 秒發出第一則推播

### 方式 A：極簡短網址（`/p/<key>/...`）

支援 1~3 段路徑（`<body>` / `<title>/<body>` / `<title>/<subtitle>/<body>`）與標準 Query 參數：

```bash
curl -G "${POSTER_URL}/p/${POSTER_KEY}/部署完成/正式環境發佈成功" \
  --data-urlencode "channel=ops/deploy" \
  --data-urlencode "level=timeSensitive" \
  --data-urlencode "copy=v2.4.0" \
  --data-urlencode "url=https://ops.example.com/deploy/240"
```

### 方式 B：標準 JSON 結構化推播（`POST /api/v1/push`）

```bash
curl -X POST "${POSTER_URL}/api/v1/push" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Idempotency-Key: deploy-20261214-01" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/gateway",
    "parent_channel_name": "維運監控",
    "parent_channel_icon": "🛠️",
    "channel_name": "API 閘道",
    "channel_icon": "⚡",
    "channel_color": "accent",
    "thread": "正式環境發佈",
    "title": "API 閘道發佈完成",
    "subtitle": "主叢集滾動升級完畢",
    "level": "timeSensitive",
    "tags": ["發佈", "閘道"],
    "metrics": [
      {"key": "qps", "label": "當前 QPS", "value": "12480", "unit": "req/s", "delta": "+8%", "tone": "success"},
      {"key": "err", "label": "錯誤率", "value": "0.02", "unit": "%", "delta": "-0.01%", "tone": "success"}
    ],
    "actions": [
      {"type": "open_url", "label": "檢視監控", "url": "https://grafana.example.com", "tone": "accent"},
      {"type": "copy", "label": "複製版本號", "value": "v2.4.0"}
    ]
  }'
```

### 方式 C：上傳截圖並附帶推播（兩步法）

```bash
# 1. 上傳本機圖片取得 /media/<sha256>.png 路徑（支援 PNG/JPEG/WebP/GIF，<= 5MB）
MEDIA_URL=$(curl -fsS -X POST "${POSTER_URL}/api/v1/media" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -F "file=@./report.png" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['url'])")

# 2. 發送圖文訊息（iOS 端自動離線快取）
curl -fsS -X POST "${POSTER_URL}/api/v1/push" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"channel\":\"ops\",\"title\":\"每日巡檢截圖\",\"image\":\"${MEDIA_URL}\"}"
```

---

## 4. 多語言零依賴程式碼範本

以下範本均**零第三方依賴**、**帶逾時與靜默降級**、**支援冪等標頭**，可直接複製到任意專案中使用。

### 4.1 Python（標準函式庫 `urllib`，Python 3.9+）

```python
import hashlib
import json
import logging
import os
import urllib.request
from typing import Any

logger = logging.getLogger(__name__)


def send_poster(
    title: str,
    body: str = "",
    *,
    channel: str = "default",
    level: str = "active",
    idempotency_key: str | None = None,
    timeout: float = 8.0,
    **extra: Any,
) -> bool:
    """發送 Poster 推播；未設定憑證或網路異常時記錄日誌並回傳 False，不阻塞主業務。"""
    base_url = os.getenv("POSTER_URL", "").strip().rstrip("/")
    push_key = os.getenv("POSTER_KEY", "").strip()
    if not base_url or not push_key:
        logger.warning("Poster 未設定 POSTER_URL / POSTER_KEY，略過推播")
        return False

    payload: dict[str, Any] = {
        "channel": channel,
        "title": title,
        "body": body,
        "level": level,
        **extra,
    }
    raw = json.dumps(payload, ensure_ascii=False).encode("utf-8")
    headers = {
        "Authorization": f"Bearer {push_key}",
        "Content-Type": "application/json; charset=utf-8",
    }
    if idempotency_key:
        headers["Idempotency-Key"] = idempotency_key
    else:
        headers["Idempotency-Key"] = hashlib.sha256(raw).hexdigest()[:32]

    req = urllib.request.Request(
        f"{base_url}/api/v1/push",
        data=raw,
        headers=headers,
        method="POST",
    )
    try:
        with urllib.request.urlopen(req, timeout=timeout) as resp:
            return 200 <= resp.status < 300
    except Exception as exc:
        logger.warning("Poster 推播失敗: %s", exc)
        return False
```

### 4.2 Node.js / TypeScript（原生 `fetch`，Node 18+）

```javascript
export async function sendPoster({
  title,
  body = "",
  channel = "default",
  level = "active",
  idempotencyKey,
  timeoutMs = 8000,
  ...extra
}) {
  const baseUrl = (process.env.POSTER_URL || "").trim().replace(/\/+$/, "");
  const pushKey = (process.env.POSTER_KEY || "").trim();
  if (!baseUrl || !pushKey) {
    console.warn("[poster] 未設定 POSTER_URL / POSTER_KEY，略過推播");
    return false;
  }

  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), timeoutMs);
  try {
    const headers = {
      Authorization: `Bearer ${pushKey}`,
      "Content-Type": "application/json",
    };
    if (idempotencyKey) headers["Idempotency-Key"] = idempotencyKey;

    const resp = await fetch(`${baseUrl}/api/v1/push`, {
      method: "POST",
      headers,
      body: JSON.stringify({ channel, title, body, level, ...extra }),
      signal: controller.signal,
    });
    return resp.ok;
  } catch (err) {
    console.warn("[poster] 推播失敗:", err?.message || err);
    return false;
  } finally {
    clearTimeout(timer);
  }
}
```

### 4.3 Go（標準函式庫 `net/http`）

```go
package notify

import (
	"bytes"
	"context"
	"encoding/json"
	"net/http"
	"os"
	"strings"
	"time"
)

func SendPoster(ctx context.Context, payload map[string]any, idempotencyKey string) error {
	baseURL := strings.TrimRight(strings.TrimSpace(os.Getenv("POSTER_URL")), "/")
	pushKey := strings.TrimSpace(os.Getenv("POSTER_KEY"))
	if baseURL == "" || pushKey == "" {
		return nil
	}
	raw, err := json.Marshal(payload)
	if err != nil {
		return err
	}
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, baseURL+"/api/v1/push", bytes.NewReader(raw))
	if err != nil {
		return err
	}
	req.Header.Set("Authorization", "Bearer "+pushKey)
	req.Header.Set("Content-Type", "application/json")
	if idempotencyKey != "" {
		req.Header.Set("Idempotency-Key", idempotencyKey)
	}
	client := &http.Client{Timeout: 8 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	return nil
}
```

### 4.4 Shell 指令碼（`curl` + 安全 JSON 編碼）

```bash
poster_push() {
  local title="$1"
  local body="${2:-}"
  local channel="${3:-ops}"
  local level="${4:-active}"

  if [ -z "${POSTER_URL:-}" ] || [ -z "${POSTER_KEY:-}" ]; then
    echo "[poster] 未設定 POSTER_URL / POSTER_KEY，略過推播" >&2
    return 0
  fi

  local payload
  payload=$(python3 -c 'import json,sys; print(json.dumps({"channel":sys.argv[1],"title":sys.argv[2],"body":sys.argv[3],"level":sys.argv[4]}, ensure_ascii=False))' "$channel" "$title" "$body" "$level")

  curl -fsS --max-time 8 -X POST "${POSTER_URL%/}/api/v1/push" \
    -H "Authorization: Bearer ${POSTER_KEY}" \
    -H "Content-Type: application/json" \
    -d "$payload" >/dev/null \
    || echo "[poster] 推播失敗（已忽略，不阻斷主流程）" >&2
}
```

### 4.5 GitHub Actions 整合範例

{% raw %}
```yaml
- name: Notify Poster
  if: always()
  run: |
    curl -fsS --max-time 10 -X POST "${{ secrets.POSTER_URL }}/api/v1/push" \
      -H "Authorization: Bearer ${{ secrets.POSTER_KEY }}" \
      -H "Idempotency-Key: gh-${{ github.run_id }}-${{ github.run_attempt }}" \
      -H "Content-Type: application/json" \
      -d "{
        \"channel\": \"dev/ci\",
        \"parent_channel_name\": \"研發流水線\",
        \"channel_name\": \"CI 建置\",
        \"thread\": \"${{ github.repository }}\",
        \"title\": \"Workflow ${{ job.status }}\",
        \"subtitle\": \"${{ github.workflow }} #${{ github.run_number }}\",
        \"level\": \"${{ job.status == 'failure' && 'timeSensitive' || 'active' }}\",
        \"tone\": \"${{ job.status == 'failure' && 'danger' || 'success' }}\",
        \"url\": \"${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}\"
      }"
```
{% endraw %}

---

## 5. AI 接入驗收清單

若你是 AI 程式設計助手，在完成任意專案的 Poster 接入後，請逐項核對以下 6 條再交付：

1. **憑證隔離**：僅從 `POSTER_URL` 和 `POSTER_KEY` 環境變數讀取，未在任何原始碼、測試或日誌中寫死或列印真實金鑰；已同步 `.env.example` 並確認 `.env` 在 `.gitignore` 中。
2. **容錯與逾時**：推播請求設定了 `<= 10s` 逾時與例外捕捉，無網路或未設定環境變數時靜默略過，絕不中斷主流程。
3. **降噪與通知級別合理**：已根據場景合理選擇訊息 vs 即時卡與通知等級（高頻資訊/社群預設建議 `passive` 且不計角標；持續狀態用即時卡原地更新；重試附帶 `Idempotency-Key`）。
4. **頻道與富媒體規範**：設定了清晰的 `channel`（推薦 `父/子` 結構，如 `ops/alerts`、`social/x/ai`）及繁體中文 `parent_channel_name` / `channel_name` / 圖示；外連配圖與敏感內容已按規範處理或明確提示使用者。
5. **驗證與自測**：若當前環境已設定 `POSTER_URL` 與 `POSTER_KEY`，實測發送一則驗證訊息確認回傳 `200 OK`；若尚未設定，則通過語法與單元測試並明確告知使用者填入哪兩個環境變數即可生效。
6. **清晰彙報與安全建議**：向使用者簡明列出修改的檔案路徑、觸發推播的條件、目標頻道、通知等級與環境變數清單，並建議在 App 為該專案簽發限定頻道與有效期限的獨立子金鑰。
