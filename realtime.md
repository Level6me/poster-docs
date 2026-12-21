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

## 1. 原生 iOS APNs（HTTP/2）

### 1.1 Token 认证与长连接复用
- 采用 Apple **Token-Based Authentication（ES256 JWT）**，无需每年手动更新推送证书。
- `.p8` 私钥（EC P-256）启动解析后常驻内存；签发的 JWT 每 **45 分钟**自动轮换（安全低于 Apple 60 分钟上限）。
- 通过 HTTP/2 持久连接池自动按每台设备上报的 `apns_env` 智能路由：
  - 生产环境（Release / TestFlight / App Store）：`https://api.push.apple.com`
  - 开发沙盒环境（Xcode Debug）：`https://api.sandbox.push.apple.com`

### 1.2 4KB 载荷自动裁剪与富媒体扩展（NSE）
- 构造 APNs 载荷时自动附带 `"mutable-content": 1`，唤醒 iOS 端 `NotificationServiceExtension (NSE)`：
  - 下载并渲染来源头像（`INSendMessageIntent` 通讯录风格图标）；
  - 下载首图作为锁屏通知富媒体附件，并将最多 8 张关联图片预写入 App Group 本地离线图库（支持后续阅后即焚离线阅读）。
- **4KB 载荷安全裁剪顺序**：当序列化载荷超过 Apple 4096 字节上限时，按 `copy → media_urls → body → subtitle → title` 顺序在 UTF-8 字符边界安全截断，绝不因内容过长导致推送被 APNs 拒收。
- **失效令牌自愈**：收到 Apple 返回 `Unregistered`、`BadDeviceToken`、`DeviceTokenNotForTopic` 或 `TopicDisallowed` 时，服务端自动将对应设备标记停用，避免无效重试。

### 1.3 iOS 灵动岛（Live Activity）后台更新
- 客户端将进度类实时卡固定至灵动岛后，调用 `POST /api/app/devices/live-activity` 上报 ActivityKit Push Token 与绑定的 `card_key`。
- 服务端收到该 `card_key` 的 `PUT` / `PATCH` 更新时，自动向 `apns-topic: <bundle_id>.push-type.liveactivity` 发送 `apns-push-type: liveactivity` 推送，携带 `progress.percent`、`progress.status` 与 `summary`，在 App 完全挂起时仍能实时更新锁屏进度条。
- 当实时卡被删除或置为 `"privacy": true` 时，自动发送结束信号并注销令牌。

### 1.4 静默撤回与跨端角标同步
- 删除消息（`DELETE /api/v1/messages/<id>` 或推送 `"delete": true`）时，服务端发送 `apns-push-type: background`（`content-available: 1`，优先级 `5`）静默推送，通知 iOS 客户端撤回通知中心旧横幅并刷新未读角标。

---

## 2. 各端渲染能力与递减策略

| 渲染界面 | 支持展示内容 | 关键边界 |
| --- | --- | --- |
| **iOS App 列表与详情页** | 全部 **7 种基础块 + 19 种 Blocks v2 仪表盘块** + 3 种 `actions` + 全屏灯箱 + 离线图库 | 实时卡列表页原生外露最多 6 个 v2 可视化块（受 `display` 控制）；HTML 统一在禁用 JS 的 `WKWebView` 渲染；外链仅放行 HTTPS |
| **iOS 锁屏通知（APNs + NSE）** | 标题、副标题、摘要、通讯录风格来源头像、首图附件、快捷复制、`thread-id` 分组、未读角标 | 不直接渲染结构化块；`privacy: true` 自动脱敏且跳过附件下载 |
| **iOS 小组件 / 灵动岛** | `progress`（`percent` / `status`）+ `summary` | 仅取 `pinned && !privacy` 的实时卡 |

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
