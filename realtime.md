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
- **自建 `.p8` 直连（独立构建 / 企业自签）**：配置 `POSTER_APNS_KEY_PATH` / `POSTER_APNS_KEY_P8` 后自动切换直连 Apple HTTP/2，采用 Apple **Token-Based Authentication（ES256 JWT）**（每 45 分钟自动轮换），并按设备自报 `apns_env` 自动路由生产/沙盒环境。

### 1.2 4KB 载荷自动裁剪、富媒体扩展（NSE）与外链防追踪
- 构造 APNs 载荷时自动附带 `"mutable-content": 1`，唤醒 iOS 端 `NotificationServiceExtension (NSE)`：
  - 下载并渲染来源头像（`INSendMessageIntent` 通讯录风格图标）；
  - 下载首图作为锁屏通知富媒体附件，并将最多 8 张关联图片预写入 App Group 本地离线图库（支持后续阅后即焚离线阅读）；
  - **外链防 IP 追踪保护**：NSE 默认仅自动拉取本服务器同源 `/media/` 图片，拦截第三方外链后台拉取以防伪造推送探测本机公网 IP（用户可在 App「安全与隐私」手动开启，或推送方先经 `POST /api/v1/media` 上传同源图片）。
- **4KB 载荷安全裁剪顺序**：当序列化载荷超过 Apple 4096 字节上限时，按 `copy → media_urls → body → subtitle → title` 顺序在 UTF-8 字符边界安全截断，绝不因内容过长导致推送被 APNs 拒收。
- **失效令牌自愈**：收到 Apple 返回 `Unregistered`、`BadDeviceToken`、`DeviceTokenNotForTopic` 或 `TopicDisallowed` 时，服务端自动将对应设备标记停用，避免无效重试。

### 1.3 iOS 灵动岛（Live Activity）与桌面小组件 Surface 投影
- 客户端支持 ActivityKit 实时活动更新令牌与 **Push-to-Start** 令牌（`POST /api/app/devices/live-activity` / `live-activity/start-token`），可在 App 完全挂起甚至未启动该活动时由服务端远程拉起并持续刷新灵动岛。
- 实时卡支持可选 `surface` / `surface_preset` / `surface_graphics` 协议字段，驱动桌面小组件与灵动岛展示进度、核心指标、状态徽标与趋势图形，同时保留 `progress + summary` 兜底兼容。
- 当实时卡被删除或置为 `"privacy": true` 时，自动发送结束信号并注销令牌。

### 1.4 静默撤回、跨端角标同步与 `passive` 角标排除
- 删除消息（`DELETE /api/v1/messages/<id>` 或推送 `"delete": true`）时，服务端发送 `apns-push-type: background`（`content-available: 1`，优先级 `5`）静默推送，通知 iOS 客户端撤回通知中心旧横幅并刷新未读角标。
- **角标分级口径**：App 图标、底栏与 Dock 红色未读角标默认**仅统计 `active` 及以上级别消息，自动排除 `passive` 静默消息**，确保高频资讯收纳不干扰重要通知提醒。

---

## 2. 各端渲染能力与递减策略

| 渲染界面 | 支持展示内容 | 关键边界 |
| --- | --- | --- |
| **iOS App 列表与详情页** | 全部 **7 种基础块 + 19 种 Blocks v2 仪表盘块** + 3 种 `actions` + 全屏灯箱 + 离线图库 | 实时卡列表页原生外露最多 6 个 v2 可视化块（受 `display` 控制）；HTML 统一在禁用 JS 的 `WKWebView` 渲染；外链仅放行 HTTPS |
| **iOS 锁屏通知（APNs + NSE）** | 标题、副标题、摘要、通讯录风格来源头像、同源首图附件、`thread-id` 分组、排除 `passive` 的未读角标 | 不直接渲染结构化块；`privacy: true` 自动脱敏且跳过回源与附件下载；第三方外链图片默认拦截防 IP 追踪 |
| **iOS 小组件 / 灵动岛** | `surface` / `surface_preset` / `surface_graphics` 投影 + `progress`（`percent` / `status`）+ `summary` | 仅取 `pinned && !privacy` 的实时卡，支持 ActivityKit 远程更新与 Push-to-Start |

---

## 3. SSE 实时事件流（`GET /api/app/stream`）

客户端连接 `GET /api/app/stream`（携带 `X-Poster-Key` 或管理会话）即可获得毫秒级状态同步：

- **信箱级定向分发**：事件总线按 `owner_key_id` 隔离队列，杜绝跨信箱串话。
- **断线重连补偿（`resync`）与 15s 心跳**：服务端每 `15s` 发送 `: ping` 保活；仅 `connected` 与持久化 `sync_delta` 帧推进 `Last-Event-ID`（严格对应 `sync_events.seq`，杜绝内存事件序号串号污染）；检测到断线窗口超出保留范围时，首帧 `connected` 附带 `"resync": true`，驱动客户端自动补偿同步。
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
