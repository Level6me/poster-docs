---
title: 推送接入指南与代码模板
section: 快速上手
prev_title: Wiki 总览与 AI 接入
prev_url: ./wiki.html
next_title: 消息规范与 106 种原生内容块
next_url: ./blocks-reference.html
---

# 推送接入指南与代码模板

> **技术支持与联系方式**：如在使用、部署或接入过程中遇到问题，欢迎发送邮件至 [me@level6.me](mailto:me@level6.me)，或前往 GitHub 提交 Issue：[https://github.com/Level6me/poster](https://github.com/Level6me/poster)。

本页覆盖将任意项目快速接入 Poster 推送的全部核心步骤：选型决策、AI 面向用户的降噪提示红线、环境变量与安全红线、极简短链与标准 JSON 调用、多语言零依赖代码模板以及 AI 接入验收清单。

> **AI 编程助手推荐入口**：优先读取纯文本全量规范 [`https://poster.level6.me/llms-full.txt`](https://poster.level6.me/llms-full.txt)，并在已配置 `POSTER_URL` 时探测 `GET ${POSTER_URL}/api/v1/schema` 获取目标服务端精确契约。

---

## 1. 快速选型决策

在编写推送代码前，根据业务特征选择最合适的推送形态、通知等级与接口：

| 业务场景 | 推荐形态与通知等级 | 推荐端点 | 核心优势 |
| --- | --- | --- | --- |
| 一次性事件通知（构建完成、订单提醒、日报） | 普通消息（`kind: "message"`，`level: "active"`） | `POST /api/v1/push` | 保留完整历史记录，支持 **106 种**跨行业原生 Block、自由画布与交互式股票 K 线、图片与交互按钮 |
| **高频资讯 / 社交媒体 / RSS / 新闻流** | 普通消息（`kind: "message"`，**`level: "passive"`** + 可选 `bilingual` 块） | `POST /api/v1/push` | 不响铃、不亮屏、**不计入 App/Dock 红色未读角标**，收件箱顶部胶囊收纳不打断阅读 |
| 重要告警 / 验证码 / 需穿透免打扰 | 普通消息（`level: "timeSensitive"`；敏感信息加 `privacy: true` + `ttl`） | `POST /api/v1/push` | 穿透专注模式与频道免打扰时段；敏感内容锁屏自动脱敏、到期自毁 |
| 极简脚本 / Cron / Webhook 一行通知 | 普通消息 | `GET / POST /p/<key>/<title>/<body>` | 无需拼装 JSON，一条 `curl` 即可发出 |
| 持续变化的状态看板（任务进度、行情油价、服务器负载、天气预警） | 实时卡片（`kind: "live_card"`，`PATCH` 默认 `notify: false`） | `PUT /api/v1/cards/<card_key>` + `PATCH /api/v1/cards/<card_key>` | 同键覆盖不刷屏，支持 1Hz `patch_blocks` 局部刷新与 iOS 灵动岛 |
| 网络不稳定需防止重试产生重复通知 | 普通消息 + 幂等头 | `POST /api/v1/push` + `Idempotency-Key` | 服务端按幂等键自动去重，不重复响铃 |

### 1.1 AI 面向用户的必问与必提示清单（防打扰与体验红线）

若你是 AI Bot，在为用户的项目接入 Poster 前，**必须先结合业务特征主动向用户确认通知等级、推送形态（普通消息 vs 实时卡）、频道规划与隐私脱敏方案**，并核对以下事项：

1. **高频资讯务必降噪**：社交媒体（X/微博）、RSS、新闻与高频爬虫默认建议设为 `level: "passive"`（静音且不计入 App/Dock 角标），仅特别关注或关键词命中才升为 `active` / `timeSensitive`，防止手机被刷屏轰炸。
2. **持续变动数据优先实时卡**：监控指标、任务进度、行情与倒计时应使用 `PUT/PATCH /api/v1/cards/<key>` 原地刷新，而非循环发普通消息。
3. **审慎区分告警级别**：日常告警用 `timeSensitive` 即可穿透免打扰与专注模式；`critical` 仅用于极端灾难告警且受 iOS 特殊权限约束。
4. **外链配图防追踪说明**：iOS 锁屏扩展（NSE）默认拦截第三方外链图片以防公网 IP 追踪；若需锁屏稳定显示配图，应先调用 `POST /api/v1/media` 上传至同源服务器，或提醒用户在 App「安全与隐私」手动开启外链拉取。
5. **敏感内容脱敏与自毁**：验证码、密钥、账单等推送应主动建议加 `privacy: true`、`ttl` 与 `copy`（一键复制胶囊，支持复制即已读与剪贴板定时清空）。
6. **外语内容双语排版**：海外推文/外文资讯建议用 `bilingual` 块，客户端支持双语/仅中文/仅原文一键切换。
7. **限流与聚合保护**：单密钥默认限流 240 次/分钟，实时卡刷新间隔建议 `>= 1s`；重放/重试务必带 `Idempotency-Key`；批量条目过多时建议改发汇总日报。
8. **频道规划与最小权限子密钥**：先确认一/二/三级频道名称、图标与归类，并建议用户在 App「设置 → 密钥管理」为本项目单独创建限定频道（支持逗号多选如 `ops,ci`）与有效期的子密钥，同时告知可配置频道免打扰时段与自动保留天数。

---

## 2. 凭据配置与安全红线

接入任何项目时，**必须遵守以下 4 条规范**：

1. **统一通过环境变量注入**（严禁将真实服务器地址或密钥硬编码进源码）：
   - `POSTER_URL`：Poster 服务端根地址，例如 `https://poster.example.com`（末尾不带 `/`）
   - `POSTER_KEY`：Poster 推送密钥，形如 `pst_xxxxxxxx`
2. **保护 `.env` 与版本库**：若在项目本地写入 `.env`，必须确认 `.env` 已加入 `.gitignore`，版本库中仅提交不含真实密钥的 `.env.example`。
3. **日志与输出脱敏**：严禁在日志、终端输出或异常堆栈中明文打印 `POSTER_KEY` 或包含密钥的 `/p/<key>/...` 完整 URL。
4. **超时与容错隔离**：所有推送请求必须设置合理超时（推荐 `5s`~`10s`）并捕获异常，绝不因通知网络抖动阻塞或拖垮主业务。

### 鉴权方式（推荐第一种）

| 鉴权方式 | 适用端点 | 示例 |
| --- | --- | --- |
| `Authorization: Bearer <POSTER_KEY>` | `/api/v1/*` 全部端点（最推荐） | `-H "Authorization: Bearer $POSTER_KEY"` |
| `X-Poster-Key: <POSTER_KEY>` | `/api/v1/*` 与 `/api/app/*` | `-H "X-Poster-Key: $POSTER_KEY"` |
| URL 路径携带 `/p/<POSTER_KEY>/...` | 仅极简短链入口 | `https://poster.example.com/p/$POSTER_KEY/标题/正文` |

---

## 3. 5 秒发出第一条推送

### 方式 A：极简短链（`/p/<key>/...`）

支持 1~3 段路径（`<body>` / `<title>/<body>` / `<title>/<subtitle>/<body>`）与标准 Query 参数：

```bash
curl -G "${POSTER_URL}/p/${POSTER_KEY}/部署完成/生产环境发布成功" \
  --data-urlencode "channel=ops/deploy" \
  --data-urlencode "level=timeSensitive" \
  --data-urlencode "copy=v2.4.0" \
  --data-urlencode "url=https://ops.example.com/deploy/240"
```

### 方式 B：标准 JSON 结构化推送（`POST /api/v1/push`）

```bash
curl -X POST "${POSTER_URL}/api/v1/push" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Idempotency-Key: deploy-20261214-01" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/gateway",
    "parent_channel_name": "运维监控",
    "parent_channel_icon": "🛠️",
    "channel_name": "API 网关",
    "channel_icon": "⚡",
    "channel_color": "accent",
    "thread": "生产发布",
    "title": "API 网关发布完成",
    "subtitle": "主集群滚动升级完毕",
    "level": "timeSensitive",
    "tags": ["发布", "网关"],
    "metrics": [
      {"key": "qps", "label": "当前 QPS", "value": "12480", "unit": "req/s", "delta": "+8%", "tone": "success"},
      {"key": "err", "label": "错误率", "value": "0.02", "unit": "%", "delta": "-0.01%", "tone": "success"}
    ],
    "actions": [
      {"type": "open_url", "label": "查看监控", "url": "https://grafana.example.com", "tone": "accent"},
      {"type": "copy", "label": "复制版本号", "value": "v2.4.0"}
    ]
  }'
```

### 方式 C：上传截图并附带推送（两步法）

```bash
# 1. 上传本地图片获取 /media/<sha256>.png 路径（支持 PNG/JPEG/WebP/GIF，<= 5MB）
MEDIA_URL=$(curl -fsS -X POST "${POSTER_URL}/api/v1/media" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -F "file=@./report.png" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['url'])")

# 2. 发送图文消息（iOS 端自动离线缓存）
curl -fsS -X POST "${POSTER_URL}/api/v1/push" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"channel\":\"ops\",\"title\":\"每日巡检截图\",\"image\":\"${MEDIA_URL}\"}"
```

---

## 4. 多语言零依赖代码模板

以下模板均**零第三方依赖**、**带超时与静默降级**、**支持幂等头**，可直接复制到任意项目中使用。

### 4.1 Python（标准库 `urllib`，Python 3.9+）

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
    """发送 Poster 推送；未配置凭据或网络异常时记录日志并返回 False，不阻塞主业务。"""
    base_url = os.getenv("POSTER_URL", "").strip().rstrip("/")
    push_key = os.getenv("POSTER_KEY", "").strip()
    if not base_url or not push_key:
        logger.warning("Poster 未配置 POSTER_URL / POSTER_KEY，跳过推送")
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
        logger.warning("Poster 推送失败: %s", exc)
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
    console.warn("[poster] 未配置 POSTER_URL / POSTER_KEY，跳过推送");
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
    console.warn("[poster] 推送失败:", err?.message || err);
    return false;
  } finally {
    clearTimeout(timer);
  }
}
```

### 4.3 Go（标准库 `net/http`）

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

### 4.4 Shell 脚本（`curl` + 安全 JSON 编码）

```bash
poster_push() {
  local title="$1"
  local body="${2:-}"
  local channel="${3:-ops}"
  local level="${4:-active}"

  if [ -z "${POSTER_URL:-}" ] || [ -z "${POSTER_KEY:-}" ]; then
    echo "[poster] 未设置 POSTER_URL / POSTER_KEY，跳过推送" >&2
    return 0
  fi

  local payload
  payload=$(python3 -c 'import json,sys; print(json.dumps({"channel":sys.argv[1],"title":sys.argv[2],"body":sys.argv[3],"level":sys.argv[4]}, ensure_ascii=False))' "$channel" "$title" "$body" "$level")

  curl -fsS --max-time 8 -X POST "${POSTER_URL%/}/api/v1/push" \
    -H "Authorization: Bearer ${POSTER_KEY}" \
    -H "Content-Type: application/json" \
    -d "$payload" >/dev/null \
    || echo "[poster] 推送失败（已忽略，不阻断主流程）" >&2
}
```

### 4.5 GitHub Actions 集成示例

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
        \"parent_channel_name\": \"研发流水线\",
        \"channel_name\": \"CI 构建\",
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

## 5. AI 接入验收清单

若你是 AI 编程助手，在完成任意项目的 Poster 接入后，请逐项核对以下 6 条后再交付：

1. **凭据隔离**：仅从 `POSTER_URL` 和 `POSTER_KEY` 环境变量读取，未在任何源码、测试或日志中硬编码或打印真实密钥；已同步 `.env.example` 并确认 `.env` 在 `.gitignore` 中。
2. **容错与超时**：推送请求设置了 `<= 10s` 超时与异常捕获，无网络或未配置环境变量时静默跳过，绝不中断主流程。
3. **降噪与通知级别合理**：已根据场景合理选择消息 vs 实时卡与通知等级（高频资讯/社媒默认建议 `passive` 且不计角标；持续状态用实时卡原地更新；重试附带 `Idempotency-Key`）。
4. **频道与富媒体规范**：设置了清晰的 `channel`（推荐 `父/子` 结构，如 `ops/alerts`、`social/x/ai`）及中文 `parent_channel_name` / `channel_name` / 图标；外链配图与敏感内容已按规范处理或明确提示用户。
5. **验证与自测**：若当前环境已配置 `POSTER_URL` 与 `POSTER_KEY`，实测发一条验证消息确认返回 `200 OK`；若尚未配置，则通过语法与单元测试并明确告知用户填入哪两个环境变量即可生效。
6. **清晰汇报与安全建议**：向用户简明列出修改的文件路径、触发推送的条件、目标频道、通知等级与环境变量清单，并建议在 App 为该项目签发限定频道与有效期的独立子密钥。
