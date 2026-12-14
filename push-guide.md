# Poster 推送完整接入指南（`poster.push.v1`）

本文档是 Poster 推送接入的**权威单页指南**。无论是开发者手动接入，还是 AI 编程助手自动为任意项目集成 Poster 推送，完整遵循本文档即可一次正确落地。

> 返回目录：[首页](./) ｜ [内容块深度参考](./blocks-reference.html) ｜ [API 全量参考](./api-reference.html)

---

## 1. 快速选型决策

在写代码前，先根据业务场景确定**推送形态**和**调用接口**：

| 场景特征 | 推荐形态 | 推荐端点 | 原因 |
| --- | --- | --- | --- |
| 一次性事件通知（告警、日报、构建完成、订单提醒、RSS 资讯） | 普通消息（`kind: "message"`） | `POST /api/v1/push` | 保留完整历史记录，支持富文本、图片、指标、双语与交互按钮 |
| 极简脚本 / Cron / Webhook 一行通知（只需标题 + 短正文） | 普通消息 | `GET / POST /p/<key>/<title>/<body>` | 无需拼 JSON，一条 `curl` 即可发出 |
| 持续变化的状态看板（任务进度、油价/股价、服务器负载、天气预警） | 实时卡片（`kind: "live_card"`） | `PUT /api/v1/cards/<card_key>` 初始化 + `PATCH /api/v1/cards/<card_key>` 原地刷新 | 同一 `card_key` 覆盖刷新不刷屏，自动记录 `history` 趋势折线，支持 `progress` 进入 iOS 灵动岛 |
| 防止网络重试产生重复通知 | 普通消息 + 幂等头 | `POST /api/v1/push` + `Idempotency-Key` 请求头 | 服务端按 `Idempotency-Key` 自动去重 |

---

## 2. 凭据配置与安全红线

接入任何项目时，**必须遵循以下配置与安全规则**：

1. **统一使用环境变量**（严禁把真实服务器域名或 Push Key 硬编码进代码库）：
   - `POSTER_URL`：Poster 服务端根地址，例如 `https://poster.example.com`（末尾不带斜杠）
   - `POSTER_KEY`：Poster 推送密钥，形如 `pst_xxxxxxxx`
2. **自动检查 `.gitignore`**：若写入本地 `.env` 文件，务必确认 `.env` 已在 `.gitignore` 中，并仅将 `.env.example`（不含真实密钥）提交到版本库。
3. **日志脱敏**：严禁在日志、报错信息或命令行输出中明文打印 `POSTER_KEY` 或包含密钥的 `/p/<key>/...` 完整 URL。
4. **不阻塞主业务**：所有推送请求必须设置合理超时（推荐 `5s`~`10s`）并捕获网络异常（记录警告日志即可，绝不因推送失败拖垮主流程）。

### 鉴权方式（三选一，推荐第一种）

- `Authorization: Bearer <POSTER_KEY>`（**最推荐**，适用于 `/api/v1/*` 所有接口）
- `X-Poster-Key: <POSTER_KEY>`
- URL 路径携带：`/p/<POSTER_KEY>/...`（仅限极简短链入口）

---

## 3. 方式一：极简短链推送（`/p/<key>/...`）

支持 `GET` 与 `POST`，路径支持 1~3 段（中文需 URL 编码）：

- `GET /p/<key>/<body>`
- `GET /p/<key>/<title>/<body>`
- `GET /p/<key>/<title>/<subtitle>/<body>`

常用 Query 参数（`POST` 时也可直接放 JSON Body 中）：

| 参数 | 说明 | 示例 |
| --- | --- | --- |
| `channel` | 频道 ID（支持 `父/子` 层级） | `ops/deploy` |
| `level` | 通知级别：`passive` / `active` / `timeSensitive` / `critical` | `timeSensitive` |
| `copy` | 点击消息或动作一键复制的文本 | `v2.4.0` |
| `auto_copy` | `1` / `true` 时打开详情自动复制 `copy` | `1` |
| `url` | 原文或跳转链接 | `https://example.com/build/42` |
| `image` | 配图 URL（公网 HTTPS 或 `/media/...`） | `https://example.com/shot.png` |
| `icon` | 消息图标（Emoji 或图片 URL） | `🚀` |
| `thread` | 话题线程名（同线程可聚合阅读） | `生产发布` |
| `tags` | 标签（逗号分隔） | `发布,生产` |
| `ttl` | 过期秒数（到期自动清理） | `86400` |
| `silent` | `1` / `true` 时静默入库不弹窗响铃 | `1` |

```bash
curl -G "https://poster.example.com/p/${POSTER_KEY}/发布完成/生产网关已上线" \
  --data-urlencode "channel=ops/deploy" \
  --data-urlencode "level=timeSensitive" \
  --data-urlencode "copy=v2.4.0"
```

---

## 4. 方式二：标准 JSON 推送（`POST /api/v1/push`）

### 4.1 顶层核心字段速查

| 字段 | 类型 | 必填 | 说明与上限 |
| --- | --- | --- | --- |
| `title` | `string` | 推荐 | 标题（≤ 300 字） |
| `subtitle` | `string` | 否 | 副标题 / 来源说明（≤ 300 字） |
| `summary` | `string` | 否 | 列表摘要（≤ 280 字；不传则自动从 `body`/`blocks` 提取前 140 字） |
| `body` | `string` | 否 | Markdown 正文（≤ 200,000 字，支持 GFM 表格、代码块、任务清单） |
| `footer` | `string` | 否 | 底部脚注（≤ 240 字） |
| `channel` | `string` | 否 | 频道 ID（≤ 48 字，默认 `default`）。支持 `父ID/子ID` 直接声明二级目录，如 `"ops/ci"` |
| `subchannel` | `string` | 否 | 若 `channel` 为父频道 ID，可用 `subchannel` 指定子频道 ID |
| `channel_name` | `string` | 否 | 子频道（或当前频道）的展示名称（≤ 48 字），首次建频道或未锁定图标/名称时自动回填 |
| `channel_icon` | `string` | 否 | 当前频道图标（Emoji 或公网图片 URL） |
| `channel_color` | `string` | 否 | 当前频道语义色（见下方 9 种 `tone`） |
| `parent_channel_name` | `string` | 否 | 父频道展示名称（≤ 48 字，如 `"运维监控"`） |
| `parent_channel_icon` | `string` | 否 | 父频道图标（Emoji 或图片 URL，如 `"🛠️"`） |
| `parent_channel_color` | `string` | 否 | 父频道语义色 |
| `thread` | `string` | 否 | 话题线程（≤ 120 字），相同 `thread` 可按线程聚合 |
| `tags` | `string[]` | 否 | 标签数组（最多 16 个，单个 ≤ 32 字） |
| `level` | `string` | 否 | 通知级别：`passive`（静默）/ `active`（默认）/ `timeSensitive`（高优突破专注模式）/ `critical`（紧急） |
| `tone` | `string` | 否 | 语义色：`accent`、`success`、`warning`、`danger`、`indigo`、`purple`、`teal`、`pink`、`neutral` |
| `kind` | `string` | 否 | `"message"`（默认普通消息）或 `"live_card"`（实时卡片） |
| `mode` | `string` | 否 | `"new"`（默认新建）/ `"upsert"`（按 `card_key` 覆盖）/ `"patch"`（按 `card_key` 局部刷新） |
| `card_key` | `string` | 否 | 唯一业务键（≤ 80 字），用于去重、覆盖更新或撤回 |
| `icon` | `string` | 否 | 单条消息头像/来源图标（Emoji 或图片 URL） |
| `image` | `string` | 否 | 主配图 URL（公网 HTTPS 或 `/media/<sha256>.<ext>`） |
| `images` | `string[]` | 否 | 多图 URL 数组（最多 16 张，详情底部展示） |
| `url` | `string` | 否 | 关联原文链接 |
| `copy` | `string` | 否 | 一键复制文本（≤ 2,000 字） |
| `auto_copy` | `bool` | 否 | 打开详情时自动复制 `copy` 内容 |
| `pinned` | `bool` | 否 | 是否置顶 |
| `silent` | `bool` | 否 | `true` 时仅入库不触发弹窗提醒 |
| `notify` | `bool` | 否 | 是否发送推送通知（实时卡 `PATCH` 默认 `false`） |
| `ttl_seconds` | `int` | 否 | 消息生存期（秒），到期自动清理 |
| `burn_after_read` | `bool` | 否 | 阅后即焚开关 |
| `schedule_at` | `int/string` | 否 | 定时投递时间戳或延迟秒数（别名 `delay`） |
| `blocks` | `object[]` | 否 | 7 种标准结构化内容块数组（按顺序渲染） |
| `actions` | `object[]` | 否 | 交互动作按钮（最多 8 个：`open_url` / `copy` / `webhook`） |
| `history` | `object` | 否 | 指标历史采样点字典 `{"metric_key": [10, 12, 15]}`，≥2 点自动绘制折线图 |

### 4.2 频道层级最佳实践

推荐始终为每个项目指定清晰的「一级分类 / 二级项目」频道，并附带中文显示名与 Emoji 图标，这样 Poster 首次收到推送时会自动建好漂亮的二级目录：

```json
{
  "channel": "ops/api-gateway",
  "parent_channel_name": "运维监控",
  "parent_channel_icon": "🛠️",
  "parent_channel_color": "indigo",
  "channel_name": "API 网关",
  "channel_icon": "⚡",
  "channel_color": "accent"
}
```

### 4.3 幂等头（防重试重复发消息）

发起 `POST /api/v1/push` 时可携带请求头：

```http
Idempotency-Key: order-20261214-0001
```

若请求体未传 `card_key`，服务端自动生成稳定哈希作为 `card_key`，重试时自动幂等覆盖，不会重复响铃。

---

## 5. 方式三：实时数据卡片（`live_card`）

适合展示**持续变化的状态**（如构建进度、定时爬虫状态、价格看板、服务健康度）：

- **初始化 / 整体覆盖**：`PUT /api/v1/cards/<card_key>`（固定 `kind="live_card"`, `mode="upsert"`）
- **原地增量静默刷新**：`PATCH /api/v1/cards/<card_key>`（默认 `notify=false`，按 `key` 深度合并 `metrics`、自动追加 `history` 折线、支持 `timeline_append` 前插事件）
- **撤回并清除卡片**：`DELETE /api/v1/cards/<card_key>`

```bash
# 1. 创建实时卡片（含进度条 + 指标）
curl -X PUT "${POSTER_URL}/api/v1/cards/ci-build-main" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "dev/ci",
    "parent_channel_name": "研发流水线",
    "channel_name": "主分支构建",
    "title": "poster-api 构建中",
    "summary": "正在执行单元测试",
    "pinned": true,
    "metrics": [
      {"key": "step", "label": "当前阶段", "value": "Test", "tone": "accent"},
      {"key": "elapsed", "label": "已耗时", "value": "38", "unit": "s", "tone": "neutral"}
    ],
    "progress": {"label": "流水线进度", "percent": 65, "status": "3/5 步骤", "tone": "accent"}
  }'

# 2. 原地静默刷新进度与事件流
curl -X PATCH "${POSTER_URL}/api/v1/cards/ci-build-main" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "summary": "全部测试通过，已发布生产",
    "metrics": {
      "step": {"value": "Done", "tone": "success"},
      "elapsed": {"value": "64", "unit": "s", "tone": "success"}
    },
    "progress": {"percent": 100, "status": "构建完成", "tone": "success"},
    "timeline_append": {"title": "发布完成", "text": "容器滚动升级完毕", "tone": "success"},
    "notify": true
  }'
```

---

## 6. 七种标准结构化内容块（`blocks`）速查

`blocks` 按数组顺序渲染，支持以下 **7 种标准类型**（详细上限与白名单见 [内容块深度参考](./blocks-reference.html)）：

| `type` | 用途 | 顶层简写 | 最小 JSON 示例 |
| --- | --- | --- | --- |
| `metrics` | KPI / 数值 / 涨跌指标（别名 `kv`，最多 24 项） | 支持 `metrics` | `{"type":"metrics","items":[{"key":"qps","label":"QPS","value":"12480","unit":"req/s","delta":"+8%","tone":"success"}]}` |
| `progress` | 任务进度条（唯一同步 iOS 灵动岛与小组件） | 支持 `progress` | `{"type":"progress","label":"同步进度","percent":75,"status":"3/4 完成","tone":"accent"}` |
| `bilingual` | 外文中英/多语种双语对照 | 支持 `bilingual` | `{"type":"bilingual","translation":"中文译文","original":"Original English text","lang":"en"}` |
| `timeline` | 事件时间线（最多 30 条，支持 `timeline_append`） | 支持 `timeline` | `{"type":"timeline","items":[{"time":"14:20","title":"部署完成","text":"错误率 0%","tone":"success"}]}` |
| `markdown` | 多段富文本（支持 GFM 表格/清单/代码块） | 仅放 `blocks` | `{"type":"markdown","text":"### 详情\n- [x] 检查通过\n- 耗时 **1.2s**"}` |
| `gallery` | 多图画廊（`grid`/`hero`/`stack`，最多 16 张） | 仅放 `blocks` | `{"type":"gallery","layout":"stack","items":[{"url":"https://example.com/1.png","caption":"截图 1"}]}` |
| `html` | 安全 HTML 排版（`inline` / `sandbox` 双层白名单） | 支持 `html` | `{"type":"html","mode":"inline","html":"<p>本月消费 <strong>¥328.50</strong></p>"}` |

### 三种交互动作（`actions`，最多 8 项）

```json
"actions": [
  {"type": "open_url", "label": "查看详情 ↗", "url": "https://example.com/report/1", "tone": "accent"},
  {"type": "copy", "label": "复制订单号", "value": "ORD-20261214", "tone": "neutral"},
  {"type": "webhook", "label": "批准放量", "url": "https://ci.example.com/promote", "method": "POST", "tone": "success"}
]
```

> 说明：`webhook` 动作由 Poster 服务端代发并强制公网 SSRF 校验，不允许指向内网/回环地址。

---

## 7. 图片上传与频道查询

### 上传本地图片获取 `/media/...` 路径

```bash
curl -X POST "${POSTER_URL}/api/v1/media" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -F "file=@./chart.png"
# 返回示例：{"ok": true, "url": "/media/<sha256>.png", "size": 48120}
```

将返回的 `url`（如 `"/media/<sha256>.png"`）直接填入推送请求的 `image`、`images` 或 `gallery` 块即可，iOS 客户端会自动离线缓存。

### 查询现有频道（避免重复建频道）

```bash
curl -s "${POSTER_URL}/api/app/channels" \
  -H "X-Poster-Key: ${POSTER_KEY}"
```

### 拉取机器可读的实时 Schema 契约

```bash
curl -s "${POSTER_URL}/api/v1/schema"
```

---

## 8. 多语言零依赖代码模板

以下模板均**零第三方依赖**、**带超时与静默异常兜底**，可直接复制到任意项目中使用。

### 8.1 Python（标准库 `urllib`，Python 3.9+）

```python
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
    """发送一条 Poster 推送。未配置环境变量或网络异常时记录日志并返回 False，不阻塞主业务。"""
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
    headers = {
        "Authorization": f"Bearer {push_key}",
        "Content-Type": "application/json; charset=utf-8",
    }
    if idempotency_key:
        headers["Idempotency-Key"] = idempotency_key

    req = urllib.request.Request(
        f"{base_url}/api/v1/push",
        data=json.dumps(payload, ensure_ascii=False).encode("utf-8"),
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

### 8.2 Node.js / TypeScript（原生 `fetch`，Node 18+）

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
    console.warn("[poster] 缺少 POSTER_URL 或 POSTER_KEY，跳过推送");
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

### 8.3 Shell / CI 脚本（`curl`）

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

  curl -fsS --max-time 8 -X POST "${POSTER_URL%/}/api/v1/push" \
    -H "Authorization: Bearer ${POSTER_KEY}" \
    -H "Content-Type: application/json" \
    -d "$(python3 -c 'import json,sys; print(json.dumps({"channel":sys.argv[1],"title":sys.argv[2],"body":sys.argv[3],"level":sys.argv[4]}, ensure_ascii=False))' "$channel" "$title" "$body" "$level")" \
    >/dev/null || echo "[poster] 推送失败（已忽略，不阻断主流程）" >&2
}
```

### 8.4 Go（标准库 `net/http`）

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

---

## 9. 常见业务场景完整 Payload 示例

### 9.1 服务告警（高优 + 指标 + 动作按钮）

```json
{
  "channel": "ops/alerts",
  "parent_channel_name": "运维监控",
  "parent_channel_icon": "🛠️",
  "channel_name": "服务告警",
  "channel_icon": "🚨",
  "channel_color": "danger",
  "title": "订单服务错误率飙升",
  "subtitle": "prod-hk-01 · 连续 3 分钟超阈值",
  "level": "timeSensitive",
  "tags": ["P1", "订单服务"],
  "metrics": [
    {"key": "err_rate", "label": "5xx 错误率", "value": "4.82", "unit": "%", "delta": "+4.7%", "tone": "danger"},
    {"key": "p99", "label": "P99 延迟", "value": "1,420", "unit": "ms", "tone": "warning"}
  ],
  "body": "检测到上游数据库连接池耗尽，请及时排查慢查询或扩容。",
  "actions": [
    {"type": "open_url", "label": "打开监控大盘", "url": "https://grafana.example.com/d/orders", "tone": "accent"},
    {"type": "copy", "label": "复制排查命令", "value": "kubectl logs -l app=orders --tail=200"}
  ]
}
```

### 9.2 每日汇总报告（Markdown 表格 + 清单）

```json
{
  "channel": "reports/daily",
  "parent_channel_name": "定时报告",
  "parent_channel_icon": "📊",
  "channel_name": "每日汇总",
  "title": "业务日报 · 2026-12-14",
  "level": "passive",
  "metrics": [
    {"key": "orders", "label": "成交单量", "value": "1,284", "delta": "+12%", "tone": "success"},
    {"key": "revenue", "label": "营收", "value": "¥48,920", "delta": "+9.4%", "tone": "accent"}
  ],
  "blocks": [
    {
      "type": "markdown",
      "text": "### 分渠道明细\n| 渠道 | 订单数 | 占比 |\n| --- | --- | --- |\n| iOS | 760 | 59% |\n| Web | 524 | 41% |\n\n- [x] 对账任务已完成\n- [x] 备份校验通过"
    }
  ]
}
```

---

## 10. AI 接入验收清单

若你是 AI 编程助手，在完成项目接入后请逐项核对：

1. **凭据隔离**：确认仅通过 `POSTER_URL` 和 `POSTER_KEY` 环境变量读取，未在任何源码、测试或日志中硬编码或打印真实密钥；如有 `.env.example`，已补充这两个变量名并确认 `.env` 在 `.gitignore` 中。
2. **非侵入容错**：确认推送调用具备超时（`<= 10s`）和异常捕获，不会在无网络或未配置环境变量时导致主流程崩溃。
3. **频道规范**：已设置合理的 `channel`（推荐 `一级/二级`）及中文 `channel_name` / `parent_channel_name`。
4. **实际验证**：若当前运行环境中已配置 `POSTER_URL` 与 `POSTER_KEY`，发一条测试消息验证返回 `200 OK`；若尚未配置，则运行语法/单元测试并在交付回复中告知用户只需填入哪两个环境变量即可生效。
5. **清晰汇报**：向用户简明列出改动的文件路径、触发推送的时机、目标频道以及所需环境变量。
