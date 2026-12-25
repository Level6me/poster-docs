---
title: 实时推送、APNs 与 SSE
section: 系统架构与安全
prev_title: 核心架构与数据模型
prev_url: ./architecture.html
next_title: 安全架构与最佳实践
next_url: ./security.html
---

# 实时推送、APNs 与 SSE 机制

Poster 服务端同时维护 **原生 iOS APNs（HTTP/2）** 与 **SSE 实时事件流** 两条低延迟通道，兼顾锁屏强提醒、灵动岛后台更新与 App 前台毫秒级状态同步。

---

## 1. 原生 iOS APNs（零配置官方中继 / 自建 `.p8` 双模式）

### 1.1 官方零知识中继与直连 `.p8`
- **默认开箱即用（官方零知识中继）**：部署时只需配置 `POSTER_DOMAIN`，默认通过 `POSTER_APNS_RELAY_URL`（`https://poster-apns.012343210.xyz/v1/apns`）向官方 iOS App 转发唤醒信号，无需任何 Apple Developer 账号与 `.p8` 证书；中继仅透传唤醒与脱敏元数据，不留存正文。
- **自建 `.p8` 直连（独立构建 / 企业自签）**：配置 `POSTER_APNS_KEY_PATH` / `POSTER_APNS_KEY_P8` 后自动切换直连 Apple HTTP/2，采用 Apple **Token-Based Authentication（ES256 JWT）**（每 45 分钟自动轮换），支持并发批量派发、HTTP/2 持久连接与断连自动重建，并按设备自报 `apns_env` 自动路由生产/沙盒环境。

### 1.2 4KB 载荷自动裁剪、多行排版、富媒体扩展（NSE）与外链防追踪
- 构造 APNs 载荷时自动附带 `"mutable-content": 1`（并保留正文/摘要多行换行排版、自动跳过隐藏 HTML 节点），唤醒 iOS 端 `NotificationServiceExtension (NSE)`：
  - 下载并渲染来源头像（`INSendMessageIntent` 通讯录风格图标）；
  - 下载首图作为锁屏通知富媒体附件，并将最多 8 张关联图片预写入 App Group 本地离线图库（支持后续阅后即焚离线阅读）；
  - **外链防 IP 追踪保护**：NSE 默认仅自动拉取本服务器同源 `/media/` 图片，拦截第三方外链后台拉取以防伪造推送探测本机公网 IP（用户可在 App「安全与隐私」手动开启，或推送方先经 `POST /api/v1/media` 上传同源图片）。
- **4KB 载荷安全裁剪顺序**：当序列化载荷超过 Apple 4096 字节上限时，按 `copy → media_urls → body → subtitle → title` 顺序在 UTF-8 字符边界安全截断，绝不因内容过长导致推送被 APNs 拒收。
- **失效令牌自愈**：收到 Apple 返回 `Unregistered`、`BadDeviceToken`、`DeviceTokenNotForTopic` 或 `TopicDisallowed` 时，服务端自动将对应设备标记停用，避免无效重试。

### 1.3 iOS 桌面小组件、锁屏小组件、实时活动与灵动岛（Surface v2 统一规范）

Poster 服务端（`v1.4+`）与 iOS 客户端采用**同构的 Surface v2 投影架构**：推送方只需按标准推送实时卡片（`PUT/PATCH /api/v1/cards/<card_key>`），服务端会依据 `blocks` 自动推导出统一投影（也可通过顶层 `surface` 对象显式覆写），一次同时驱动桌面小组件、锁屏小组件、锁屏实时活动与灵动岛。

#### （1）4 种核心内容模板与 5 种生命周期状态
- **4 种模板（`surface.template`）**：
  - `progress`：百分比数字 + 进度条 + 状态说明（构建、下载、同步流水线）
  - `kpi`：大号主数值 + 涨跌/变化量 `delta` + 最多 **3 项**副指标（紧凑区域展示 2 项，适合行情、油价、服务器负载）
  - `timer`：系统原生零耗电实时 **倒计时**（带倒计时进度条）或 **正计时**（`countdown` / `elapsed`）
  - `status`：SF Symbol 图标 + 状态摘要文本（适合告警、常规看板）
- **5 种状态着色**：`live`（实时主色）、`stale`（过期橙）、`paused`（暂停灰）、`completed`（完成绿）、`failed`（失败红）；开启 `privacy: true` 时统一脱敏为「🔒 私密内容」并自动结束已激活的实时活动。

#### （2）四类客户端展示形态一览

| 展示位置 | 支持尺寸 / 区域 | 支持内容形态 |
| --- | --- | --- |
| **桌面小组件**（`PosterCardWidget`，Pro） | 小号 `systemSmall` | 单张自选/首张置顶实时卡，4 种模板紧凑版 |
| **桌面小组件**（`PosterCardWidget`，Pro） | 中号 `systemMedium` | 单张实时卡，4 种模板（最多 3 项副指标）+ **迷你折线图**（`sparkline` ≤16 点）或 **迷你状态色带**（`status_points` ≤24 格绿/橙/红条） |
| **桌面小组件**（`PosterCardWidget`，Pro） | 大号 `systemLarge` | **多卡看板**：同屏展示前 **4 张**实时卡（图标 + 标题 + 数值/倒计时 + 进度条或迷你折线/状态色带）+ 未读总数，点行直达对应卡片 |
| **锁屏小组件**（`PosterUnreadWidget`） | `accessoryCircular` / `Rectangular` / `Inline` | 圆形未读计数环；矩形未读数 + 最新标题；顶部单行（Pro 展示首张实时卡「图标 + 标题 + 核心短值」，免费版展示未读数 + 最新标题） |
| **锁屏实时活动**（`PosterLiveActivityWidget`） | 锁屏卡片 & iOS 18 Apple Watch `.small` | 完整 4 种模板，支持 APNs **Push-to-Start** 远程拉起与后台原地更新（`POST /api/app/devices/live-activity` / `live-activity/start-token`）；`completed` 默认 30s、`failed` 默认 300s 自动解散 |
| **灵动岛**（`DynamicIsland`） | `compactLeading` / `compactTrailing` / `minimal` / `expanded` | 紧凑左：SF Symbol 图标；紧凑右：原生倒计时 / 百分比 / 核心短值（≤8 字）；最小态：带百分比显示**圆形进度环 `Gauge`**，否则显示图标；展开态：图标+频道、标题、右值 + 底部完整 4 模板（最多 2 项副指标） |

#### （3）`surface` 可选推送入参（不传则服务端全自动推导）

| 字段 | 类型 / 枚举 | 说明 |
| --- | --- | --- |
| `surface.enabled` | `bool` | 默认 `true`；设为 `false` 禁止该卡外投到小组件与实时活动 |
| `surface.live_activity` | `"auto" \| "start" \| "update" \| "end" \| "none"` | 控制 APNs 实时活动行为：`start` 远程 Push-to-Start 直接拉起，`update` 仅刷新已启动活动，`end` 立即结束，`none` 不发活动推送 |
| `surface.template` | `"progress" \| "kpi" \| "timer" \| "status"` | 强制指定投影模板（缺省按 `blocks` 优先级自动判定） |
| `surface.block_id` | `string` | 显式绑定卡片内某个 `block.id` 作为投影源，避免多块看板自动选错主块 |
| `surface.icon` | `string`（SF Symbol 名，≤64 字） | 自定义灵动岛与小组件图标（如 `cpu`、`flame.fill`、`airplane`） |
| `surface.compact_trailing` | `string`（≤8 字） | 显式覆写灵动岛紧凑右侧短文案 |
| `surface.stale_after` / `dismiss_after` | `int`（秒） | 自定义实时活动失联变橙时间与终态自动解散延迟 |

> 注：`surface_graphics`（迷你折线 `sparkline` 与状态格 `status_points`）由服务端从 `chart` / `status_strip` / `node_grid` 等块自动派生并下发给客户端，无需推送方手填。单次 Live Activity 推送载荷自动裁剪在 `1024` 字节内，最小后台刷新节流间隔 `2` 秒。

#### （4）26 种内容块（`blocks`）的 4 档准入分层

| 分层 | 包含块类型 | 小组件 / 灵动岛与实时活动行为 |
| --- | --- | --- |
| **Tier 1 · 全形态原生直出（8 种）** | `progress`、`countdown`、`hero_kpi`、`metrics`、`stat_grid`、`rings`、`gauge`、`steps` | 桌面小组件、实时活动与灵动岛全部原生渲染对应模板 |
| **Tier 2 · 小组件迷你图 / 灵动岛提炼主值（6 种）** | `status_strip`、`bar_stack`、`chart`、`donut`、`rank_bars`、`node_grid` | 中/大号小组件绘制迷你折线图或状态色带；灵动岛/实时活动自动提炼为主 KPI 数值 |
| **Tier 3 · 文本摘要降级（4 种）** | `callout`、`timeline`、`bilingual`、`markdown` | 自动提取为 `status` 单行/短摘要 |
| **Tier 4 · 仅 App 内展示（8 种）** | `html`、`gallery`、`table`、`log_tail`、`heatmap`、`divider`（及布局容器 `section`、`row`） | 不直接外投；其中 `section` 与 `row` 作为透明容器会被投影提取器递归穿透提取内部子块 |

### 1.4 静默撤回、跨端角标同步与 `passive` 角标排除
- 删除消息（`DELETE /api/v1/messages/<id>` 或推送 `"delete": true`）时，服务端发送 `apns-push-type: background`（`content-available: 1`，优先级 `5`）静默推送，通知 iOS 客户端撤回通知中心旧横幅并刷新未读角标。
- **角标分级口径**：App 图标、底栏与 Dock 红色未读角标默认**仅统计 `active` 及以上级别消息，自动排除 `passive` 静默消息**，确保高频资讯收纳不干扰重要通知提醒。

---

## 2. 各端渲染能力与递减策略

| 渲染界面 | 支持展示内容 | 关键边界 |
| --- | --- | --- |
| **iOS App 列表与详情页** | 全部 **7 种基础块 + 19 种 Blocks v2 仪表盘块** + 3 种 `actions` + 全屏灯箱 + 离线图库 | 实时卡列表页原生外露最多 6 个 v2 可视化块（受 `display` 控制）；HTML 统一在禁用 JS 的 `WKWebView` 渲染；外链仅放行 HTTPS |
| **iOS 锁屏通知（APNs + NSE）** | 标题、副标题、摘要、通讯录风格来源头像、同源首图附件、`thread-id` 分组、排除 `passive` 的未读角标 | 不直接渲染结构化块；`privacy: true` 自动脱敏且跳过回源与附件下载；第三方外链图片默认拦截防 IP 追踪 |
| **iOS 小组件 / 实时活动 / 灵动岛** | Surface v2 统一投影（4 模板 + 迷你折线/状态色带 + 5 状态）与 `surface` 显式覆写 | 自动筛选 `kind == live_card && !privacy && surface.enabled != false` 的前 12 张活跃/置顶实时卡（支持 18 种 Tier 1~3 块投影、Push-to-Start 与自动解散） |

---

## 3. SSE 实时事件流（`GET /api/app/stream`）

客户端连接 `GET /api/app/stream`（携带 `X-Poster-Key` 或管理会话）即可获得毫秒级状态同步：

- **信箱级定向分发**：事件总线按 `owner_key_id` 隔离队列，杜绝跨信箱串话。
- **断线重连补偿（`resync`）与 15s 心跳**：服务端每 `15s` 发送 `: ping` 保活；仅 `connected` 与持久化 `sync_delta` 帧推进 `Last-Event-ID`（严格对应 `sync_events.seq`，增量日志留存收敛至最近 500 条轻量摘要，避免数据库膨胀）；检测到断线窗口超出保留范围时，首帧 `connected` 附带 `"resync": true`，驱动客户端自动补偿同步。
- **低延迟通信优化（`v1.4.16`~`v1.4.18`）**：HTTP 服务端全量启用 `TCP_NODELAY`、弱 `ETag` / `If-None-Match`（`304 Not Modified`）条件缓存、高速 `gzip`（level=1）响应压缩与入站 `Content-Encoding: gzip` 推送解压，配合短消息智能免裁剪与批量全文预取显著降低端到端首屏与点开延迟。
- **标准 SSE 事件清单**：
  - `connected`：建连确认、当前权威未读数、`resync` 标记
  - `message_new`：新消息入库
  - `message_update`：消息状态变更（已读 / 未读 / 收藏 / 置顶 / 覆写）
  - `message_delete`：消息或实时卡撤回删除
  - `card_patch`：实时卡局部刷新（附带 `changed_metrics` 触发客户端指标高亮动画）
  - `channel_update`：频道层级与未读汇总变更
  - `badge_sync`：多端已读后的全局未读角标同步

---

## 4. 频道级免打扰时段（Quiet Hours）

每个频道可独立配置 `quiet_start` 与 `quiet_end`（格式 `HH:MM`，支持跨午夜如 `23:00` - `08:00`，按服务端 `TZ` 时区判定）：
- 免打扰窗口内，常规 `level: "active"` 消息自动降级为 `passive`（静默入库不响铃）；
- `timeSensitive` 与 `critical` 告警正常穿透免打扰提醒；
- 子频道未单独配置时自动继承所属父频道的免打扰窗口。
