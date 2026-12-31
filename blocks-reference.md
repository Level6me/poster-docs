---
title: 消息规范与结构化内容块
section: 协议与内容规范
prev_title: 推送接入指南与代码模板
prev_url: ./push-guide.html
next_title: 三级频道与实时数据卡片
next_url: ./channels-cards.html
---

# 消息规范与结构化内容块（`poster.push.v1` + Blocks v2）

本文档是 Poster 推送内容规范 **`poster.push.v1`**（含 v1.3.0 向下兼容扩展的 **Blocks v2 仪表盘可视化块**）的完整技术参考，覆盖消息分层模型、全部顶层字段与别名、4 种推送级别、9 种语义色、106 种原生 Block（7 基础 + 21 v2 含自由容器与股票 K 线 + 16 v3 + 62 v4 跨 11 大行业）、`patch_blocks` 局部增量补丁、3 种交互动作、HTML 双层安全白名单及全量混排示例。

---

## 1. 协议单一事实源与版本演进

- **运行时自描述契约**：向任意 Poster 服务发起 `GET /api/v1/schema`（免鉴权），即可获取与服务端运行时完全一致的机器可读 JSON 契约（含白名单、上限、别名与端点能力）。
- **版本演进原则**：`v1` 内仅允许向后兼容的增量扩展（新增可选字段或新块类型，旧客户端静默忽略）；删除块类型、改变字段语义或收紧上限属于破坏性变更，需升级至 `v2`。

---

## 2. 消息数据模型与分层

```text
一条 Poster 推送 (kind: message | live_card)
├── 顶层标量字段   title / subtitle / summary / body / footer / channel / subchannel / thread / tags / source
├── 频道元数据     channel_name / channel_icon / channel_color / parent_channel_name / parent_channel_icon / parent_channel_color
├── 顶层媒体字段   image / images / icon / url / copy / auto_copy
├── 顶层控制字段   mode / card_key / card_mode / card_state / level / tone / notify / privacy / pinned / is_archive / ttl / delay / schedule_at / delete
├── blocks[]       106 种原生结构化内容块（7 基础 + 21 v2 + 16 v3 + 62 v4，支持自由画布与按序混排，最多 128 块）
├── actions[]      3 种交互动作（与 blocks 平级，最多 8 项）
├── history{}      metrics 趋势历史采样点（配合实时卡 PATCH 自动累积，最多 24 点）
└── meta{}         标准元数据（schema_version、source、sound、call 及扩展字段，<= 4KB）
```

### 常见误解澄清
1. **7 种是「内容块」，不是「消息类型」**：消息 `kind` 只有 `message`（普通消息）和 `live_card`（实时卡片）两种；撤回通过布尔字段 `delete: true` 控制。
2. **`kv` 不是第 8 种块**：它是 `metrics` 的兼容别名，入库归一化后统一为 `type: "metrics"`。
3. **`actions` 不在 `blocks` 中**：交互动作是与 `blocks` 平级的顶层数组；表格通过 `markdown` 或 `html` 块表达。

所有推送入口（`POST /api/v1/push`、`GET/POST /p/<key>/...`、`PUT/PATCH /api/v1/cards/<key>`、定时队列重放）均统一经过服务端归一化引擎清洗入库。

---

## 3. 顶层标准字段与常用别名

| 标准字段 | 类型 | 上限 / 枚举 | 常用别名 | 归一化与行为说明 |
| --- | --- | --- | --- | --- |
| `mode` | `string` | `new` / `upsert` / `patch` | `update_mode` | 默认 `new`；`PUT /cards/<key>` 固定为 `upsert` |
| `kind` | `string` | `message` / `live_card` | — | `upsert` / `patch` 默认 `live_card`（不计未读、默认静默） |
| `card_key` | `string` | `<= 80` 安全 slug | `id`, `collapse_key`, `collapseKey` | 同信箱同 `card_key` 原地更新并递增 `revision` |
| `card_mode` | `string` | `persistent` / `process` | `cardMode` | 默认 `persistent`（常驻监控）；`process` 为过程进度卡，达 100% 或到 `ends_at` 自动流转为 `completed` |
| `card_state` | `string` | `live` / `paused` / `completed` / `failed` | `cardState` | 卡片状态；超 `stale_after` 自动派生 `stale`；`PATCH` 回 `live` 自动恢复展示 |
| `state_label` | `string` | `<= 24` 单行 | `stateLabel` | 可选自定义状态短文案（如 `已休市`、`已签收`、`上线成功`） |
| `stale_after` | `int` | 秒（默认 `0`） | `staleAfter` | 超过该秒数未收到更新时，客户端自动展示「已过期」徽标 |
| `ends_at` / `ends_in` | `float` / ISO-8601 / `int` | Unix 秒 / 相对秒数 | `endsAt`, `end_at`, `endsIn` | 进度卡计划结束时间；到点自动视为已结束并触发自动隐藏 |
| `hide_after` | `int` | 秒（`>=0`，`-1` 不自动隐藏） | `hideAfter` | 进度卡结束后的自动隐藏延迟；默认 `0`（结束后立即收纳至「已结束」折叠区） |
| `channel` | `string` | `<= 48`（支持 `父/子`） | `group` | 默认 `default`；首次出现自动建频道；`ops/prod` 自动解析父子层级 |
| `subchannel` | `string` | `<= 48` | `sub_channel`, `subcategory`, `sub_category` | 与 `channel` 组合指定子分类（等价于 `channel: "父/子"`） |
| `channel_name` / `channel_color` | `string` | 名称 `<= 48` / 语义色 | `channelName`, `channelColor` | 自动建频道或回填默认展示名与语义色 |
| `channel_icon` / `channel_icon_force` | `string` / `bool` | Emoji `<= 16` 或安全图片 URL `<= 512` | `channelIcon`, `channelIconForce` | 推送时设置/更新目标分类图标；已锁定图标默认不覆写，传 `force: true` 可强制覆盖 |
| `parent_channel_name` / `parent_channel_icon` / `parent_channel_color` | `string` | 同上 | `parentChannelName`, `parentChannelIcon`, `parentChannelColor` | 为自动创建的父频道指定中文名称、图标与主题色 |
| `thread` | `string` | `<= 120` 单行 | `topic` | 自动剥离前导 `#`，用于话题聚合与通知线程分组 |
| `tags` | `string[]` | 最多 16 个 × 32 字 | 支持逗号分隔字符串 | 自动剥离前导 `#`、去空白、保序去重 |
| `title` | `string` | `<= 300` 单行 | — | 缺省且 `body` 首行为 `# 标题` 时自动提取；锁屏缺省回退频道名 |
| `subtitle` | `string` | `<= 300` 单行 | — | 锁屏自动组合为 `副标题\n摘要` 双行预览 |
| `summary` | `string` | `<= 280` 单行 | — | 缺省时按 `body → metrics → bilingual → markdown → progress → timeline → [图片]` 自动派生（`<= 140` 字） |
| `body` | `string` | `<= 200,000` 多行 | `content`, `markdown`（字符串时） | 按 Markdown 渲染，统一 `\n` 换行并剔除 C0 控制字符 |
| `footer` | `string` | `<= 240` 单行 | — | 显示在详情页最底部的注脚说明 |
| `level` | `string` | 4 种级别（见 §4） | 见 §4 别名表 | `silent=1` 强制 `passive` |
| `tone` | `string` | 9 种语义色（见 §4） | `color` | 非法值静默回退 `accent` |
| `notify` | `bool` | 默认随 `kind` | — | `message` 默认 `true`；实时卡 `patch` 默认 `false`（静默更新），传 `true` 可弹窗提醒 |
| `image` / `images` | `string` / `string[]` | 最多 16 张 | `blocks[type=gallery]` | 仅放行 `http(s)` 与 `/media/<hash>.<ext>`，跨字段去重；首图自动作为卡片缩略图与锁屏主图 |
| `icon` | `string` | URL / Emoji | — | 支持公网 HTTPS 图片或 `/media/...`，iOS NSE 自动生成通讯录风格来源头像 |
| `url` | `string` | `http(s)` | — | 点击通知跳转原文链接 |
| `copy` / `auto_copy` | `string` / `bool` | `<= 2,000` 字 | `copy_text`, `autoCopy` | 列表与详情页显示一键复制胶囊（支持复制后自动标已读与剪贴板定时清空）；iOS 端不再静默覆盖剪贴板，由用户主动确认复制 |
| `privacy` | `bool` | 默认 `false` | — | `true` 时锁屏脱敏为「私密消息」、禁用 NSE 回源与锁屏附件、不进入小组件与 Spotlight，且支持客户端「禁止本地缓存私密消息」 |
| `pinned` | `bool` | 默认 `false` | — | 置顶展示；iOS 桌面小组件优先展示 `kind == live_card && !privacy && surface.enabled != false` 的前 12 张活跃/置顶实时卡 |
| `surface` | `object` | 可选 | — | Surface v2 投影提示（`enabled` / `live_activity` / `template` / `block_id` / `icon` / `compact_trailing` / `stale_after` / `dismiss_after`），驱动 iOS 桌面与锁屏小组件（远程灵动岛已因零明文 HPKE 安全要求于 v1.6.0 取消），详见 [实时推送与 Surface 规范](./realtime.html) |
| `is_archive` | `bool` | 默认 `true` | `isArchive` | 设为 `false` 时仅下发实时推送、不写入历史消息库 |
| `ttl` | `int` | 秒 | `ttl_seconds` | 生存时间，到期后服务端自动清理 |
| `delay` / `schedule_at` | `int` / 时间戳 | 秒 | `scheduleAt` | 持久化延迟/定时投递（服务重启不丢失） |
| `delete` | `bool` | 默认 `false` | — | 传 `true` 时撤回对应 `card_key` / `id` 消息并下发静默撤回推送 |
| `devices` | `string[]` | — | `device_keys` | 可选限定推送目标设备 |
| `source` / `meta` | `string` / `object` | `<= 4KB` | `sender`, `sound`, `call` | 写入标准元数据（`sound` 用于 APNs 自定义提示音） |

### 顶层控制实用示例

#### 示例 A：验证码（隐私脱敏 + 自动复制 + 5 分钟自动销毁）

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "security",
    "title": "登录验证码",
    "subtitle": "生产堡垒机",
    "body": "您的动态验证码为 **839201**，5 分钟内有效，请勿泄露。",
    "level": "timeSensitive",
    "copy": "839201",
    "auto_copy": true,
    "privacy": true,
    "ttl": 300
  }'
```

#### 示例 B：延迟定时投递与中途撤回

```bash
# 10 分钟后（600 秒）准点投递，指定 card_key 方便撤回
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "card_key": "meeting-1500",
    "channel": "calendar",
    "title": "架构评审会议提醒",
    "body": "15:00 开始，请提前准备演示材料。",
    "delay": 600
  }'

# 撤回已发送消息（同步清除锁屏横幅）
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{"card_key": "meeting-1500", "delete": true}'
```

---

## 4. 四种推送通知级别与九种语义色

### 4.1 四种推送级别（`level`）

| 级别 (`level`) | 含义 | 支持别名 | APNs `interruption-level` / 优先级 / `relevance-score` | 实际行为与免打扰规则 |
| --- | --- | --- | --- | --- |
| **`passive`** | 静默收纳 | `silent`、`low` | `passive` / `5` / `0.1` | 不响铃、不弹横幅、不亮屏、**默认不计入 App/Dock 红色未读角标**；收件箱通过顶部待更新胶囊延迟刷入，强烈推荐用于高频社媒/RSS 资讯流 |
| **`active`** *(默认)* | 普通推送 | `normal`、`info` | `active` / `10` / `0.5` | 正常提醒；若频道处于**免打扰时段**，后端自动降级为 `passive` |
| **`timeSensitive`** | 时效性高优 | `timesensitive`、`time_sensitive`、`time-sensitive`、`high`、`warning`、`urgent` | `time-sensitive` / `10` / `0.9` | 穿透专注模式与免打扰时段；收件箱显示「高优」标签 |
| **`critical`** | 紧急告警 | `emergency`、`fatal` | `critical`（具权限时满音量）否则降级 `time-sensitive` / `10` / `1.0` | 穿透静音与免打扰；收件箱显示「紧急」标签 |

### 4.2 九种标准语义色（`tone`）

`accent`（强调蓝，默认）、`success`（成功绿）、`warning`（警告橙）、`danger`（危险红）、`indigo`（靛蓝）、`purple`（紫）、`teal`（青）、`pink`（粉）、`neutral`（中性灰）。全端自动适配浅色、深色与高对比度模式，传入非法值静默回退 `accent`。

---

## 5. 七种标准结构化内容块（`blocks`）逐块深度规格

`blocks` 按传入顺序保留；空块或未知 `type` 在入库前静默丢弃。

### 5.1 `metrics` 指标卡

- **用途**：展示关键 KPI、价格、监控指标及趋势变化。
- **必填**：`items`（别名 `data`）；块类型别名 `type: "kv"`。
- **支持 3 种输入形态**：
  1. 标准对象数组：`[{"key": "95", "label": "95#汽油", "value": "7.94", "unit": "元", "delta": "+0.09", "tone": "danger"}]`
  2. 精简键值字典：`{"95": "7.94", "92": "7.45"}`
  3. 嵌套对象字典：`{"95": {"label": "95#汽油", "value": "7.94", "unit": "元", "delta": "+0.09", "tone": "danger"}}`
- **上限**：最多 **24** 项；`key` ≤ 48、`label` ≤ 64、`value` ≤ 120、`unit` ≤ 24、`delta` ≤ 32 字。
- **趋势折线**：配合顶层 `history[key]`（≥ 2 个采样点），iOS 端使用 Swift Charts 绘制折线图；实时卡 `PATCH` 按 `key` 深度合并并高亮跳动变化项。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "monitor",
    "title": "网关实时性能指标",
    "blocks": [
      {
        "type": "metrics",
        "items": [
          {"key": "qps", "label": "峰值 QPS", "value": "12,480", "unit": "req/s", "delta": "+8%", "tone": "success"},
          {"key": "p99", "label": "P99 延迟", "value": "42", "unit": "ms", "delta": "-5ms", "tone": "accent"}
        ]
      }
    ],
    "history": {
      "qps": [10200, 11050, 11800, 12480],
      "p99": [56, 51, 47, 42]
    }
  }'
```

### 5.2 `progress` 进度条

- **用途**：展示部署、下载、同步、批处理任务的实时完成度。
- **必填**：`percent`（别名 `value`，也支持顶层简写直接传数字如 `"progress": 75`）。
- **可选**：`label`（≤ 80 字）、`status`（≤ 48 字）、`tone`。
- **特性**：`percent` 自动 clamp 到 `0~100`（布尔值视为非法并丢弃）；属于 **Surface v2 Tier 1 原生直出块**，可直接投射至 iOS 桌面与锁屏小组件（连同 `countdown`、`hero_kpi`、`metrics` 等全部 106 种块均已纳入 Surface v2 分层策略，详见 [Surface v2 规范](./realtime.html)）。

```bash
curl -X PUT "https://poster.example.com/api/v1/cards/docker-sync-01" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "ops",
    "title": "镜像同步任务",
    "pinned": true,
    "summary": "正在同步 registry.example.com/app:v2.4.0",
    "blocks": [
      {"type": "progress", "label": "拉取镜像层", "percent": 75, "status": "3/4 层已完成", "tone": "accent"}
    ]
  }'
```

### 5.3 `bilingual` 双语对照

- **用途**：外文社媒、新闻、论文摘要的中英/多语种对照阅读。
- **必填**：`translation`（别名 `zh`、`target`）与 `original`（别名 `en`、`source`）**至少一个非空**。
- **可选**：`lang`（语种标识，≤ 16 字，如 `"en"` / `"ja"`）。
- **上限**：译文与原文各 ≤ 100,000 字；两段皆空时整块丢弃。iOS 客户端支持默认视图切换（双语 / 仅中文 / 仅原文）。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "rss/ai",
    "title": "新版本推理延迟降低 30%",
    "subtitle": "技术动态",
    "blocks": [
      {
        "type": "bilingual",
        "translation": "新版本已全量上线，推理延迟降低 30%，支持长上下文工具调用。",
        "original": "The new release is now live for all users with 30% lower latency and improved long-context tool use.",
        "lang": "en"
      }
    ],
    "url": "https://example.com/post/123"
  }'
```

### 5.4 `timeline` 时间线

- **用途**：事件流、发布阶段、告警处置记录。
- **必填**：`items`（数组，最多 **30** 条）。
- **每项字段**：`time`（≤ 32 字；`> 1e9` 的数字时间戳自动格式化为 `HH:MM:SS`）、`title`（≤ 120 字）、`text`（≤ 1,000 字，别名 `message`/`desc`）、`tone`。
- **增量前插**：实时卡支持顶层 `timeline_append` 增量**前插**到最前，超出 30 条自动截断旧记录。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "release",
    "title": "支付服务故障演练记录",
    "blocks": [
      {
        "type": "timeline",
        "items": [
          {"time": 1732953600, "title": "流量切回主区", "text": "错误率恢复 0.00%", "tone": "success"},
          {"time": "16:28:12", "title": "触发熔断降级", "text": "自动切换至备区集群", "tone": "warning"},
          {"time": "16:25:00", "title": "注入延迟故障", "text": "模拟数据库 RTT +500ms", "tone": "neutral"}
        ]
      }
    ]
  }'
```

### 5.5 `markdown` 富文本块

- **用途**：在任意位置插入多段富文本排版（相比固定位置的顶层 `body`，`markdown` 块可出现多次并与其他块穿插）。
- **必填**：`text`（别名 `markdown`、`content`，≤ 200,000 字）。
- **支持语法**：H1–H3 标题、粗体/斜体/删除线、GFM 表格、分割线、任务清单 `- [x]`、代码块、`![图注](url)`。
- **注意**：无顶层简写键，必须放进 `blocks` 数组。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "ops",
    "title": "每日巡检报告",
    "blocks": [
      {
        "type": "markdown",
        "text": "### 核心服务状态\n| 服务 | 节点数 | 状态 |\n| --- | --- | --- |\n| API 网关 | 6 | 正常 |\n| SQLite WAL | 1 | 正常 |\n\n### 待办核对\n- [x] 证书有效期 > 30 天\n- [x] 磁盘使用率 < 70%"
      }
    ]
  }'
```

### 5.6 `gallery` 多图画廊

- **用途**：在正文任意位置插入多图画廊并指定排布方式。
- **必填**：`items` / `images` / `urls` 任一（支持数组或逗号分隔字符串）。
- **可选**：`layout` = `grid`（双列网格，默认）/ `hero`（首图大图 + 其余堆叠）/ `stack`（逐张纵向堆叠并展示图注）。
- **每项字段**：`url`（别名 `src`）、`caption`（别名 `alt`，≤ 160 字）。
- **上限与策略**：最多 **16** 张；仅放行 `http(s)` 与 `/media/<sha256>.<ext>`，自动去重；点击进入全屏灯箱并离线缓存。无顶层简写键，`PATCH` 更新时须整体传 `blocks`。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "camera",
    "title": "安防抓拍（3 张）",
    "blocks": [
      {
        "type": "gallery",
        "layout": "stack",
        "items": [
          {"url": "/media/0a1b2c3d.jpg", "caption": "前门摄像头 · 18:02:11"},
          {"url": "/media/4e5f6a7b.jpg", "caption": "庭院摄像头 · 18:02:14"}
        ]
      }
    ]
  }'
```

### 5.7 `html` 安全 HTML 排版块

- **用途**：渲染自定义布局的日报、账单卡片、复杂表格。
- **必填**：`html`（别名 `content`，≤ 200,000 字）。
- **可选**：`mode` = `inline`（默认）/ `sandbox`。
- **顶层简写**：支持顶层 `html` 或 `format: "html"` + `body`，配合 `html_mode` 指定模式。

#### 双层安全白名单详解

| 安全维度 | 具体策略 |
| --- | --- |
| **`inline` 允许标签** | 61 个安全语义与排版标签：`section`、`div`、`h1-h6`、`p`、`span`、`strong`、`em`、`a`、`img`、`table/thead/tbody/tr/th/td`、`ul/ol/li`、`code/pre`、`blockquote`、`details/summary` 等 |
| **连内容整块剔除** | `script`、`noscript`、`iframe`、`object`、`embed`、`applet`、`svg`、`math`、`template`、`textarea`、`title`、`head` |
| **`sandbox` 额外禁止** | `form`、`input`、`button`、`select`、`base`、`meta`、`link` 等交互/劫持标签 |
| **安全内联 CSS** | 允许 Flex/Grid、间距、边框、圆角、字号、颜色；拦截 `url(`、`expression(`、`javascript:`、`vbscript:`、`@import`、`behavior:` |
| **`sandbox` 防点击劫持** | 额外剥离 `position`、`inset`、`z-index`、`opacity`、`pointer-events`、`top/left/right/bottom`、`transform`、`filter`、`mask` |
| **链接与图片策略** | 强制 `rel="noopener noreferrer"`；`sandbox` 下的 `<a href>` 与 `<img src>` 仅放行公网 HTTPS；iOS 端统一在禁用 JS 的 `WKWebView` 中渲染并自动适配深浅色 |

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "billing",
    "title": "月度云资源账单",
    "blocks": [
      {
        "type": "html",
        "mode": "inline",
        "html": "<section style=\"display:grid;gap:8px;padding:12px;border-radius:12px\"><h3>月度汇总</h3><p>本月总消费 <strong>¥328.50</strong>，较上月下降 12%。</p></section>"
      }
    ]
  }'
```

---

## 6. 顶层简写键与 `PATCH` / `lite=1` 能力边界

`POST /api/v1/push` 与 `PUT / PATCH /api/v1/cards/<key>` 支持 5 个顶层简写键，归一化时自动合并进 `blocks`：
- `metrics`：若已有 `metrics` 块则按 `key` 合并，否则插入 `blocks` 最前；
- `progress`：替换已有 `progress` 块（保持位置），否则追加；
- `bilingual`：去重后追加；
- `timeline`：替换已有 `timeline` 块，否则追加；
- `html`（或 `format="html"` + `body`）：追加 `html` 块。

### 5.8 Blocks v2：19 种通用原生仪表盘可视化块（v1.3.0+）

面向服务器/运维监控、AI API 额度、财经行情、智能家居、Uptime 巡检与个人统计等通用场景，Poster 在 `poster.push.v1` 下向后兼容扩展了 **99 种纯原生可视化与行业组件块**（iOS 端纯 SwiftUI `Canvas` / `Path` 绘制，零 WebView 开销；旧版本客户端安全忽略不崩溃）。

#### 公共可选元数据（适用于全部 v2 块）

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `id` | `string` (≤48) | — | 卡片内唯一标识，供 `PATCH /api/v1/cards/<key>` 的 `patch_blocks` 定向增量更新 |
| `display` | `"both" \| "list" \| "detail"` | `"both"` | 精准控制该块外露在实时卡列表页，还是仅在点开详情抽屉后展示 |
| `surface` | `"card" \| "plain"` | `"card"` | 是否套用圆角嵌套子卡底板（Nested Surface） |

#### 19 种 Blocks v2 逐块规格速查

| 分类 | `type` | 核心字段 | 上限与特性 |
| --- | --- | --- | --- |
| **布局骨架** | `section` | `title`（必填）、`subtitle?`、`icon?`（SF Symbol/Emoji）、`tone?`、`badge?`、`collapsible?` | 彩色图标分区头 |
| **布局骨架** | `row` | `items`（固定 2 个子块）、`ratio?: [w1, w2]` | Bento 2 列比例混排（禁止嵌套 `row`，大字号自动折行） |
| **布局骨架** | `callout` | `text`（必填）、`title?`、`icon?`、`tone?` | 语义高亮提示 / 告警条（`text` ≤ 500 字） |
| **布局骨架** | `divider` | `label?`（≤32） | 轻分隔线或居中微标题分隔 |
| **仪表数值** | `hero_kpi` | `label`、`value`、`unit?`、`delta?`、`delta_tone?`、`badge?`、`sparkline?`（≤60 点）、`caption?` | 大号焦点主指标 + 涨跌胶囊 + 右侧迷你折线 |
| **仪表数值** | `stat_grid` | `columns?: 2\|3\|4`、`items: [{label, value, unit?, sub?, tone?}]` | 最多 16 项，左侧彩色竖条高密度网格 |
| **仪表数值** | `rings` | `style: "single"\|"segmented"\|"concentric"`、`rings: [{label, value, max, tone}]`、`center_text?`、`center_sub?`、`stats?` | 1~4 环，支持单环、多色分段环、Apple Watch 同心三环及左侧明细 |
| **仪表数值** | `gauge` | `value`、`min?`、`max`、`label?`、`display_value?`、`unit?`、`tone?`、`zones?: [{to, tone}]` | 210° 半圆刻度仪表盘，最多 5 段颜色区间 |
| **仪表数值** | `bar_stack` | `segments: [{label, value, display?, tone}]`、`title?`、`total_label?`、`show_legend?` | 1~8 段单行多色堆叠占比条 |
| **图表趋势** | `chart` | `kind: "line"\|"area"\|"bar"\|"step"`、`series: [{key, label, tone, values?, metric_key?, latest?}]`、`unit?`、`y_min?`、`y_max?`、`height?`(60~220)、`show_grid?`、`x_labels?`、`footer_stats?` | 1~4 系列，每系列 ≤ 120 点；支持 `patch_blocks` 滑动窗口追加 |
| **图表趋势** | `donut` | `items: [{label, value, display?, tone}]`、`title?`、`center_text?`、`center_sub?` | 1~8 项分类环形饼图 + 右侧图例 |
| **图表趋势** | `heatmap` | `levels: number[]`（每格 `0..4`）、`columns?`(4~24)、`tone?`、`title?`、`legend_min?`、`legend_max?` | 最多 168 格，GitHub 风格强度热力矩阵 |
| **列表状态** | `table` | `columns: [{label, align?}]`、`rows: [[cell]]`（cell 支持字符串或 `{text, tone?, mono?, badge?, dot?, percent?}`） | 2~6 列、≤ 25 行（列表页紧凑展示前 4 行） |
| **列表状态** | `status_strip` | `points: ("ok"\|"warn"\|"down"\|"empty")[]`、`title?`、`uptime?`、`latency?`、`tone?`、`start_label?`、`end_label?` | 最多 60 格 Uptime 心跳状态条；支持 `patch_blocks` 追加心跳点 |
| **列表状态** | `node_grid` | `columns?: 2\|3\|4`、`items: [{name, status: "ok"\|"warn"\|"down"\|"idle", value?, sub?}]` | 最多 24 节点的多节点状态方阵 |
| **列表状态** | `rank_bars` | `items: [{label, value, max?, display?, tone}]`、`title?` | 最多 12 项，带水平比例底条排行列表 |
| **运行态** | `steps` | `direction?: "horizontal"\|"vertical"`、`items: [{label, status: "done"\|"active"\|"failed"\|"pending", detail?}]` | 最多 8 步阶段流水线 |
| **运行态** | `log_tail` | `lines: [{ts?, level?: "info"\|"warn"\|"error"\|"debug", text}]`、`title?`、`max_lines?`(3~12) | 最多 30 行深色等宽终端日志窗；支持 `patch_blocks` 追加日志 |
| **运行态** | `countdown` | `label`、`target_ts`（Unix 秒或 ISO-8601）、`mode: "countdown"\|"elapsed"`、`tone?`、`finished_text?` | 客户端本地每秒自驱动正/倒计时，零网络推送流量 |

---

| 端点 | `blocks` 全量支持 | 顶层简写支持 | 边界说明 |
| --- | --- | --- | --- |
| `POST /api/v1/push` | 106 种（7 基础 + 21 v2 + 16 v3 + 62 v4） | 5 种 | `gallery` / `markdown` 及全部 v2 块放进 `blocks` |
| `PUT /api/v1/cards/<key>` | 106 种（7 基础 + 21 v2 + 16 v3 + 62 v4） | 5 种 | 固定 `mode=upsert`，覆盖整张卡片 |
| `PATCH /api/v1/cards/<key>` | 传入时整体替换 + **`patch_blocks` 按 `id` 局部补丁** | 5 种 + `timeline_append` | 支持 `chart.append` / `log_tail.append_lines` / `status_strip.append_point` / 原地替换 / `remove: true`（含 `row` 子块） |
| `GET /api/app/messages?lite=1` | `metrics`（前 3 项）+ `progress` + 最多 2 个轻量 v2 预览块 | — | 其余块与 `display:"detail"` 标记 `truncated=true`，打开详情拉取 `GET /api/app/messages/<id>` |

---

## 7. 三种标准交互动作（`actions`，最多 8 项）

| `type` | 必填 | 可选 | 别名 / 默认值 | URL 与安全策略 |
| --- | --- | --- | --- | --- |
| `open_url` | `label`、`url` | `tone` | `type:"url"`、`url→value`；缺省 `type` 视为 `open_url`；`tone` 默认 `neutral` | `http(s)`（iOS 外部打开仅放行 HTTPS） |
| `copy` | `label`、`value` | `tone` | `value→text`；`value` ≤ 4,000 字 | 点击一键复制到剪贴板 |
| `webhook` | `label`、`url` | `method`、`tone` | `url→value`；`method` ∈ `GET`/`POST`（默认 `POST`） | **仅公网 `http(s)`**，服务端代发并强制 SSRF + DNS Pinning 校验 |

```json
"actions": [
  {"type": "open_url", "label": "打开监控大盘 ↗", "url": "https://grafana.example.com", "tone": "accent"},
  {"type": "copy", "label": "复制发布单号", "value": "REL-20261214", "tone": "neutral"},
  {"type": "webhook", "label": "确认放量", "url": "https://ci.example.com/api/promote", "method": "POST", "tone": "success"}
]
```

---

## 8. 归一化清洗规则与七块全量混排示例

### 8.1 非法输入静默归一化

```json
// 请求输入
{"blocks": [
  {"type": "kv", "data": {"95": "7.94"}},
  {"type": "progress", "value": 180},
  {"type": "bilingual"},
  {"type": "unknown_block", "text": "ignored"}
]}

// 后端归一化后入库的 blocks
[
  {"type": "metrics", "items": [{"key": "95", "label": "95", "value": "7.94", "unit": "", "delta": "", "tone": "accent"}]},
  {"type": "progress", "label": "", "percent": 100, "tone": "accent"}
]
```

### 8.2 七块全量混排完整示例

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Idempotency-Key: release-v2.4.0-daily" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/release",
    "parent_channel_name": "运维监控",
    "channel_name": "灰度发布",
    "thread": "发布日报",
    "title": "v2.4.0 灰度日报",
    "subtitle": "生产集群 us-east-1",
    "level": "timeSensitive",
    "tone": "accent",
    "tags": ["发布", "灰度"],
    "copy": "v2.4.0-build.18",
    "blocks": [
      {"type": "markdown", "text": "### 今日概览\n全部核心节点健康检查通过，详见下方指标。"},
      {"type": "metrics", "items": [
        {"key": "qps", "label": "峰值 QPS", "value": "12,480", "unit": "req/s", "delta": "+8%", "tone": "success"},
        {"key": "err", "label": "错误率", "value": "0.02", "unit": "%", "delta": "-0.01%", "tone": "success"}
      ]},
      {"type": "progress", "label": "灰度进度", "percent": 75, "status": "3/4 批次", "tone": "accent"},
      {"type": "timeline", "items": [
        {"time": "16:30:00", "title": "第 3 批放量", "text": "75% 流量切换完成", "tone": "success"}
      ]},
      {"type": "bilingual", "translation": "灰度验证通过，准备全量。", "original": "Canary verified, ready for 100% rollout.", "lang": "en"},
      {"type": "gallery", "layout": "hero", "items": [
        {"url": "https://example.com/dashboard.png", "caption": "实时监控大盘"}
      ]},
      {"type": "html", "mode": "inline", "html": "<section style=\"display:grid;gap:8px\"><h4>发布结论</h4><p>各项 SLO 指标均优于基线。</p></section>"}
    ],
    "actions": [
      {"type": "open_url", "label": "查看大盘 ↗", "url": "https://grafana.example.com", "tone": "accent"},
      {"type": "copy", "label": "复制版本号", "value": "v2.4.0-build.18"},
      {"type": "webhook", "label": "确认全量发布", "url": "https://ci.example.com/promote", "method": "POST", "tone": "success"}
    ]
  }'
```

---

## 八、自由画布 `card_layout`、股票 K 线与 Blocks v3 / v4（v1.8–v1.10，共 106 种 Block）

自 `v1.8.0` 至 `v1.10.0`，Poster 在原有 7 基础块 + 19 Blocks v2 基础上，新增自由画布、纵列容器 `stack`、原生股票 K 线 `candlestick`、16 种 Blocks v3 与 62 种 Blocks v4，**卡内 Block 总数达到 106 种**，`max_blocks` 上限扩至 **128 块**。

### 8.1 自由实时卡画布 `card_layout`（v1.8.0+）
- `mode`: `"standard" | "free"`（设为 `"free"` 解除列表页强制 `compact` 压缩与 6 块限制）
- `header`: `"standard" | "compact" | "hidden"`（隐藏默认页头后，可用 `banner`、`ticker_strip`、`badges`、`section` 等任意块充当自定义页头）
- `footer`: `"standard" | "hidden"`、`padding`: `"standard" | "compact" | "none"`、`span`: `1 | 2 | "full"`、`spacing`: `0..24`
- 纵列容器 `stack`（别名 `column`/`vstack`）可嵌套进 `row` 实现任意 Bento 拼图；单块支持 `full_preview: true` 与 `height`。

### 8.2 原生交互式股票 K 线 `candlestick`（别名 `kline` / `ohlc`，v1.8.0+）
- 原生 SwiftUI Canvas 渲染 OHLCV 蜡烛、成交量、均线（`MA2–MA200` / `EMA` / `BOLL` / `VWAP`）、副图（`volume` / `macd` / `rsi` / `none`）、美/A股红绿配色（`color_scheme: "us" | "cn"`）、参考线 `reference_lines`、买卖点 `markers` 与辅助统计栏 `stats`。
- 支持手指水平拖动 / 长按十字光标查价与双指缩放；支持 `patch_blocks` 实时推送 `append_candle` / `update_last_candle` Tick。

### 8.3 Blocks v3 专业与生活高阶块（16 种，v1.9.0+）
- **行情交易（3）**：`ticker_strip`、`order_book`、`allocation`
- **高阶图表（4）**：`radar`、`spark_list`、`waterfall`、`bullet`
- **研发与效率（4）**：`checklist`、`diff`、`code`、`kv_grid`
- **生活与富信息（5）**：`weather`、`flight`、`calendar_grid`、`link_card`、`badges`

### 8.4 Blocks v4 跨 11 大行业全覆盖块（62 种，v1.10.0+）
- **金融/量化/理财（7）**：`trade_tape`、`position_card`、`market_breadth`、`funding_rate`、`receipt`、`budget_envelope`、`earnings_event`
- **AI/大模型/Agent/MLOps（6）**：`token_usage`、`agent_trace`、`model_arena`、`eval_matrix`、`training_loss`、`chat_preview`
- **运维/云原生/DevOps（7）**：`topology`、`gantt`、`alert_banner`、`cert_expiry`、`pr_card`、`quota_bars`、`incident_card`
- **高阶通用可视化（7）**：`treemap`、`funnel`、`scatter`、`sankey`、`boxplot`、`year_heatmap`、`mirror_bar`
- **电商/物流/零售（5）**：`package_tracker`、`order_card`、`price_history`、`inventory_grid`、`coupon_pass`
- **智能家居/IoT/能源/车载（6）**：`thermostat`、`energy_flow`、`battery_pack`、`vehicle_status`、`camera_snapshot`、`sensor_strip`
- **医疗/健康/运动（5）**：`vitals_card`、`sleep_stages`、`workout_summary`、`medication_tracker`、`nutrition_macros`
- **体育/媒体/娱乐（5）**：`scoreboard`、`audio_player`、`video_card`、`rating_summary`、`leaderboard`
- **出行/地图/票务（4）**：`map_pin`、`transit_route`、`hotel_booking`、`ticket_qr`（原生二维码）
- **办公/社交/教育（6）**：`approval_card`、`meeting_card`、`poll_results`、`social_post`、`flashcard`（点击翻转）、`kanban_mini`
- **安全/文件/视觉页头（4）**：`otp_code`、`file_attachment`、`quote`、`banner`

### 实时卡列表预览「零裁切 · 整块容量装箱」与头尾规范（硬规定）

实时卡列表采用 **整块容量槽位装箱（1U ≈ 80pt），绝不拦腰裁切组件**——放得下就完整显示，放不下则整块移至详情页：

- **整卡总容量**：标准模式 **`3U`**（约 `240pt`）；自由画布模式 **`4U`**（约 `320pt`，可通过 `card_layout.max_preview_units` 设为 `1..4`）。
- **四档组件容量（106 种 Block 全覆盖）**：
  - **XL（`4U`，独占 1 个）**：`candlestick`（股票 K 线，列表态自动隐藏工具栏与统计格，发了就只完整展示这 1 个 K 线）
  - **L（`3U`，1 个或配 1 个 S）**：大图 `chart`、`radar`、`treemap`、`scatter`、`sankey`、`eval_matrix`、`training_loss`、`topology`、`gantt`、`calendar_grid`、`order_book`
  - **M（`2U`，最多 2 个）**：`hero_kpi`、`stat_grid`、`rings`、`gauge`、`donut`、`heatmap`、`table`、`node_grid`、`rank_bars`、`log_tail`、`weather`、`flight`、`allocation`、`spark_list`、`waterfall`、`bullet`、`checklist`、`diff`、`code`、`kv_grid`、`row`、`stack` 等
  - **S（`1U`，最多 4 个）**：`ticker_strip`、`badges`、`callout`、`section`、`divider`、`bar_stack`、`status_strip`、`steps`、`countdown`、`progress`、`link_card`、`otp_code`、`quote`、`banner`、`alert_banner` 等
- **头尾与徽章规范**：标题固定 `15.5pt` ≤ 2 行，副标题 `12pt` ≤ 1 行；状态徽章固定唯一 1 枚（`22pt` 高度，文案 ≤ 4 字：`实时`/`进度`/`已过期`/`已暂停`/`已完成`/`失败`）；页头频道胶囊 ≤ 1 枚（最大宽 `112pt`）；页脚单行仅保留相对时间与极简 `+N` 详情角标。
- **自动收纳规则**：`已完成（completed）`、`失败（failed）` 与 **`已过期/超时未更新（stale）`** 实时卡均默认立即自动收起至「已结束」折叠区（仅传 `hide_after: -1` 时常驻活跃列表）。
