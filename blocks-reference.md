# Poster 结构化内容块（`blocks`）与交互动作深度参考

> 返回目录：[首页](./) ｜ [完整接入指南](./push-guide.html) ｜ [API 全量参考](./api-reference.html)

Poster 推送协议（`poster.push.v1`）支持 **7 种标准结构化内容块** 与 **3 种交互动作**。服务端在入库前会对所有字段执行统一归一化清洗，空块或未知 `type` 会被静默丢弃。

---

## 1. 字段长度与数量上限

| 字段 / 项目 | 上限 | 字段 / 项目 | 上限 |
| --- | --- | --- | --- |
| `channel` / `channel_name` | 48 字 | `max_tags` / `tag_len` | 16 个 / 32 字 |
| `card_key` | 80 字 | `max_metrics` | 24 项 |
| `title` / `subtitle` | 300 字 | `metric_key` / `label` / `value` | 48 / 64 / 120 字 |
| `summary` | 280 字 | `metric_unit` / `delta` | 24 / 32 字 |
| `body` / `markdown.text` | 200,000 字 | `progress.label` / `status` | 80 / 48 字 |
| `footer` | 240 字 | `bilingual` 译文 / 原文 | 各 100,000 字 |
| `thread` | 120 字 | `max_timeline` / `text` | 30 条 / 1,000 字 |
| `copy` / `action.copy` | 2,000 / 4,000 字 | `max_images` / `caption` | 16 张 / 160 字 |
| `max_actions` / `action.label` | 8 个 / 48 字 | `html` | 200,000 字 |

---

## 2. 九种标准语义色（`tone`）与四种推送级别（`level`）

- **标准语义色**：`accent`、`success`、`warning`、`danger`、`indigo`、`purple`、`teal`、`pink`、`neutral`（非法值静默回落默认值）。
- **四种推送级别**：
  - `passive`（别名 `silent`、`low`）：静默投递，不亮屏不响铃；
  - `active`（别名 `normal`、`info`）：默认常规通知；
  - `timeSensitive`（别名 `high`、`warning`、`urgent`）：高优通知，可突破 iOS 专注模式；
  - `critical`（别名 `emergency`、`fatal`）：紧急通知。

---

## 3. 七种标准结构化内容块详解

### 3.1 `metrics`（别名 `kv`）
- **必填**：`items`（别名 `data`）。
- **三种输入形态均支持**：
  1. 对象数组：`[{"key": "cpu", "label": "CPU", "value": "34", "unit": "%", "delta": "-4%", "tone": "success"}]`
  2. 精简键值字典：`{"92#": "7.45元", "95#": "7.94元"}`
  3. 嵌套对象字典：`{"cpu": {"label": "CPU", "value": "34", "unit": "%", "tone": "success"}}`
- **特性**：
  - 配合顶层 `history[key]`（至少 2 个数字点）自动绘制趋势折线；
  - 实时卡 `PATCH` 按 `key` 深度合并并触发变化高亮。

### 3.2 `progress`
- **必填**：`percent`（别名 `value`，`0~100`，自动 clamp；布尔值视为非法并丢弃）。
- **可选**：`label`、`status`、`tone`。
- **特性**：唯一会同步渲染到 iOS 桌面小组件（Widget）与灵动岛（Live Activity）的内容块；顶层简写支持直接传数字（如 `"progress": 75`）。

### 3.3 `bilingual`
- **必填**：`translation`（别名 `zh`、`target`）与 `original`（别名 `en`、`source`）至少一项非空。
- **可选**：`lang`（语种标识，如 `"en"`、`"ja"`）。
- **特性**：iOS 客户端支持一键切换双语对照 / 仅中文 / 仅原文阅读。

### 3.4 `timeline`
- **必填**：`items`（最多 30 条）。
- **每项字段**：`time`（数字时间戳 `> 1e9` 自动格式化为 `HH:MM:SS`）、`title`、`text`（别名 `message`、`desc`）、`tone`。
- **增量追加**：实时卡 `PATCH` 可传顶层 `timeline_append` 前插一条最新事件，超过 30 条自动截断旧记录。

### 3.5 `markdown`
- **必填**：`text`（别名 `markdown`、`content`）。
- **支持语法**：标题、粗斜体、删除线、GFM 表格、任务清单、代码块、图片。
- **注意**：无顶层简写键，必须放进 `blocks` 数组（顶层 `body` 字段本身即按 Markdown 渲染）。

### 3.6 `gallery`
- **必填**：`items` / `images` / `urls` 任一（支持对象数组、URL 字符串数组或逗号分隔字符串）。
- **可选**：`layout` = `grid`（双列网格，默认）/ `hero`（首图大图 + 其余堆叠）/ `stack`（纵向堆叠并展示图注）。
- **每项字段**：`url`（别名 `src`）、`caption`（别名 `alt`）。
- **注意**：仅放行 `http(s)` 与 `/media/<sha256>.<ext>`，自动去重；无顶层简写键。

### 3.7 `html`
- **必填**：`html`（别名 `content`）。
- **可选**：`mode` = `inline`（默认）/ `sandbox`。
- **顶层简写**：支持顶层 `html` 或 `format: "html"` + `body`，配合 `html_mode`。
- **安全白名单**：
  - 彻底剔除 `script`、`iframe`、`object`、`embed`、`svg`、`math`、`template` 等高危标签；
  - 拦截 `javascript:`、`url(`、`expression(`、`@import` 等危险 CSS；
  - `sandbox` 模式下额外禁止 `form`/`input`/`button` 及定位劫持属性（`position`/`z-index`/`transform` 等），`<a href>` 与 `<img src>` 仅放行公网 HTTPS。

---

## 4. 顶层简写与 `PATCH` 合并顺序

支持 5 个顶层简写键：`metrics`、`progress`、`bilingual`、`timeline`、`html`。

- `POST /api/v1/push` 与 `PUT /api/v1/cards/<key>`：先保留 `blocks`，再合并顶层简写（`metrics` 按 key 合并或插至最前，`progress`/`timeline` 原地替换或追加）。
- `PATCH /api/v1/cards/<key>`：若传入 `blocks` 则先整体替换，再叠加顶层简写与 `timeline_append`；若更新 `gallery` / `markdown` 请整体传入 `blocks`。

---

## 5. 三种标准交互动作（`actions`，最多 8 项）

| `type` | 必填字段 | 可选字段 | 别名与策略 |
| --- | --- | --- | --- |
| `open_url` | `label`、`url` | `tone` | 别名 `type: "url"`、`url → value`；缺省 `type` 视为 `open_url` |
| `copy` | `label`、`value` | `tone` | 别名 `value → text`；点击一键复制到剪贴板 |
| `webhook` | `label`、`url` | `method`、`tone` | `method` ∈ `GET`/`POST`（默认 `POST`）；服务端代发并强制公网 SSRF 校验 |
