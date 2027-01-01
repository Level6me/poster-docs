---
title: 实时推送、APNs 端到端加密与 SSE
section: 系统架构与安全
prev_title: 核心架构与数据模型
prev_url: ./architecture.html
next_title: 安全架构与最佳实践
next_url: ./security.html
---

# 实时推送、APNs 端到端加密与 SSE 机制

Poster 服务端同时维护 **原生 iOS APNs（HTTP/2 + RFC 9180 HPKE 端到端加密）** 与 **SSE 实时事件流** 两条低延迟通道，兼顾离线强提醒的端到端隐私保护、桌面小组件展示与 App 前台毫秒级状态同步。

---

## 1. 原生 iOS APNs 与端到端加密（RFC 9180 HPKE）

### 1.1 架构设计：服务端加密 → 中继盲转发 → 手机本地离线解密
- **默认开箱即用（官方密文中继 + 自动 HPKE 加密）**：部署时只需配置 `POSTER_DOMAIN`（纯内网部署亦可用），服务端默认通过内置官方 APNs 中继转发离线推送，无需 Apple Developer 账号与 `.p8` 证书。客户端首次接入自动交换设备公钥后，通知内容在用户自建服务端完成端到端加密，**中继与 Apple 均无法读取明文**。
- **自建 `.p8` 直连（独立构建 / 企业自签）**：配置 `POSTER_APNS_KEY_PATH` / `POSTER_APNS_KEY_P8` 后自动切换直连 Apple HTTP/2（ES256 JWT 每 45 分钟自动轮换），按设备自报 `apns_env` 自动路由生产/沙盒环境；也可设 `POSTER_APNS_RELAY_URL=off` 彻底关闭 APNs。

### 1.2 密码学规范与密钥管理（脱敏说明）
- **加密套件**：标准 **RFC 9180 HPKE Base Mode**（`DHKEM(X25519, HKDF-SHA256) + HKDF-SHA256 + AES-256-GCM`），`info = poster-apns-e2e-v1`，`AAD = poster-e2e-v1|{kid}|alert`（防止篡改与协议降级）。
- **私钥永不出手机**：iOS 17+ 客户端在主 App 与 `NotificationServiceExtension (NSE)` 共享钥匙串分组（`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`，不随云备份迁移）内生成设备专属 `X25519` 密钥对，保留最近 2 代历史密钥以平滑过渡换钥窗口；仅 32 字节原始公钥与 `kid` 上报给用户自己的服务端。
- **逐设备独立加密与 4KB 预算控制**：多台设备绑定同一信箱时，服务端分别使用每台设备的公钥加密（各设备密文互不相同）；加密前自动将内部明文 JSON 裁剪至 `<= 2700` 字节，确保 Base64url 封装后的整包 APNs 载荷严格 `<= 4096` 字节。
- **外层密文载荷示例（脱敏）**：
  ```json
  {
    "aps": {
      "alert": { "title": "Poster", "body": "收到一条新消息" },
      "mutable-content": 1,
      "badge": 2,
      "sound": "default"
    },
    "poster": {
      "v": 2,
      "e2e": 1,
      "alg": "hpke-x25519-sha256-aes256gcm",
      "kid": "k_a1b2c3d4e5f6",
      "enc": "<base64url-32B-ephemeral-key>",
      "ct": "<base64url-aes256gcm-ciphertext>"
    }
  }
  ```

### 1.3 隐私边界与元数据透明披露
| 数据分类 | 经中继与 APNs 时是否可见 | 说明 |
| --- | --- | --- |
| 标题、副标题、正文、频道名、`thread-id`、消息 ID、`card_key`、`copy` 验证码、标签、链接与媒体路径 | **不可见（全部位于 HPKE 密文内）** | 仅目标设备持有对应私钥可解密，中继与 Apple 均无法解析 |
| APNs 目标设备路由令牌、推送时间/频率、未读角标数值、声音/中断级别、密文体积区间（≤ 4KB） | **传输层必然可见** | Apple APNs 路由投递所必需；中继不落明文日志，遥测 IP 哈希按日轮换加盐且唯一值留存缩短至 7 天 |

### 1.4 加密策略开关与纯内网可用性
- **`POSTER_APNS_E2E_MODE`**：
  - `auto`（默认）：设备已上报公钥即自动启用 HPKE 加密；未上报公钥的旧版客户端平滑兼容；
  - `strict`：强制端到端加密，未上报公钥或加密异常时严禁回退明文；
  - `off`：关闭端到端加密。
- **本地 `<1ms` 离线解密**：NSE 使用原生 `CryptoKit.HPKE` 本地解密并还原标题、副标题、正文、频道分组与一键复制，同时增量刷新桌面未读小组件。**即使自建服务端位于家庭 NAS 或纯内网且无公网域名，外网也能秒显完整通知正文**（托管在内网服务器的图片附件受物理网络限制外网不可拉取）。
- **锁屏防偷窥与外链防追踪**：即使密文解密成功，若单条消息标记 `privacy: true` 或用户在本地开启「锁屏隐藏预览」，NSE 仍严格展示脱敏占位并跳过图片下载；NSE 默认仅拉取本服务器同源 `/media/` 图片，拦截第三方外链后台请求防公网 IP 追踪。
- **失效令牌自愈**：收到 Apple 返回 `Unregistered`、`BadDeviceToken`、`DeviceTokenNotForTopic` 或 `TopicDisallowed` 时，服务端自动将对应设备标记停用。

### 1.5 关于取消灵动岛 / 远程 Live Activity 的说明
- iOS 系统机制严格禁止 NSE 拦截或解密 `apns-push-type: liveactivity` 推送，导致远程灵动岛更新无法纳入端到端加密；
- 为实现推送中继 **100% 零业务明文过境**，服务端（`v1.6.0+`）与 iOS 客户端均已取消远程灵动岛/实时活动推送（`POSTER_APNS_LIVE_ACTIVITY_ENABLED` 与中继 `ALLOW_LIVE_ACTIVITY` 默认均为 `0`）；
- **App 内实时状态卡片（Live Card）**与**桌面/锁屏小组件（Widget）**均直连用户自建服务器（不经中继传输明文），**100% 完整保留**。

### 1.6 iOS 桌面小组件与锁屏小组件（Surface v2 统一投影）

Poster 服务端与 iOS 客户端采用**同构的 Surface v2 投影架构**：推送方只需按标准推送实时卡片（`PUT/PATCH /api/v1/cards/<card_key>`），服务端会依据 `blocks` 自动推导出统一投影（也可通过顶层 `surface` 对象显式覆写），直连驱动桌面与锁屏小组件。

#### （1）4 种核心内容模板与 5 种状态着色
- **4 种模板（`surface.template`）**：`progress`（进度条）、`kpi`（主数值 + 涨跌 `delta` + 最多 3 项副指标）、`timer`（原生零耗电倒计时/正计时）、`status`（SF Symbol 图标 + 状态摘要）。
- **5 种状态着色**：`live`（主色）、`stale`（过期橙）、`paused`（暂停灰）、`completed`（完成绿）、`failed`（失败红）；`privacy: true` 自动排除出小组件。

#### （2）客户端小组件形态一览

| 展示位置 | 支持尺寸 / 区域 | 支持内容形态 |
| --- | --- | --- |
| **桌面小组件**（`PosterCardWidget`，Pro） | 小号 `systemSmall` | 单张自选/首张置顶实时卡，4 种模板紧凑版 |
| **桌面小组件**（`PosterCardWidget`，Pro） | 中号 `systemMedium` | 单张实时卡，4 种模板（最多 3 项副指标）+ **迷你折线图**（`sparkline` ≤16 点）或 **迷你状态色带**（`status_points` ≤24 格绿/橙/红条） |
| **桌面小组件**（`PosterCardWidget`，Pro） | 大号 `systemLarge` | **多卡看板**：同屏展示前 **4 张**实时卡（图标 + 标题 + 数值/倒计时 + 进度条或迷你折线/状态色带）+ 未读总数，点行直达对应卡片 |
| **锁屏小组件**（`PosterUnreadWidget`） | `accessoryCircular` / `Rectangular` / `Inline` | 圆形未读计数环；矩形未读数 + 最新标题；顶部单行展示未读数/首张实时卡短值 |

### 1.7 静默撤回、Outbox 重试、每设备 APNs 转发计数与角标口径
- 删除消息（`DELETE /api/v1/messages/<id>` 或推送 `"delete": true`）时，服务端发送 `apns-push-type: background`（`content-available: 1`，优先级 `5`）静默推送，撤回通知中心旧横幅并刷新角标。
- **持久化 Outbox 与每设备转发统计（`v1.7.2`–`v1.10.3`）**：瞬时 5xx/超时通过轻量 `delivery_outbox` 按 `5s → 30s → 120s` 退避重试（默认有效窗口 `600s`）；每台设备的累计成功/最终失败次数持久化记录在 `devices.push_sent_count` / `push_failed_count`，可在 Web 管理后台 `/admin` → 「设备」页的 **`APNs 转发`** 列实时查看。
- **端到端加密通知点击跳转**：点击 HPKE 密文通知时，iOS 主 App 直接通过共享钥匙串私钥 `<1ms` 本地离线解包并精准跳转对应消息或实时卡（未缓存实时卡自动远端拉取兜底，零加密降级）。
- **角标分级口径**：App 图标、底栏与 Dock 红色未读角标默认**仅统计 `active` 及以上级别消息，自动排除 `passive` 静默消息**。

---

## 2. 各端渲染能力与递减策略

| 渲染界面 | 支持展示内容 | 关键边界 |
| --- | --- | --- |
| **iOS App 列表与详情页** | 全部 **106 种原生 Block（7 基础 + 21 v2 + 16 v3 + 62 v4）** + 3 种 `actions` + 全屏灯箱 + 离线图库 | 实时卡列表页实行零裁切整块槽位装配（标准模式 `3U` / 自由画布 `4U`，过期 `stale` / 已完成 / 失败卡片自动折叠收纳），支持 `card_layout.mode: "free"` 自定义页头、无压缩大图与交互式股票 K 线；HTML 统一在禁用 JS 的 `WKWebView` 渲染；外链仅放行 HTTPS |
| **iOS 锁屏通知（APNs HPKE + NSE）** | 本地解密后的标题、副标题、摘要、通讯录风格来源头像、同源首图附件、`thread-id` 分组、排除 `passive` 的未读角标 | 内部明文预算 ≤ 2700B（确保加密整包 ≤ 4096B）；`privacy: true` 自动脱敏且跳过附件下载；第三方外链图片默认拦截防 IP 追踪 |
| **iOS 桌面与锁屏小组件（Widget）** | Surface v2 统一投影（4 模板 + 迷你折线/状态色带 + 5 状态）与 `surface` 显式覆写 | 数据直连自建服务器与本地 App Group 快照，不经过 APNs 中继；自动筛选 `kind == live_card && !privacy && surface.enabled != false` 的活跃/置顶实时卡 |

---

## 3. SSE 实时事件流（`GET /api/app/stream`）

客户端直连自建服务器 `GET /api/app/stream` 即可获得毫秒级状态同步：

- **信箱级定向分发**：事件总线按 `owner_key_id` 隔离队列，杜绝跨信箱串话。
- **断线重连补偿（`resync`）与 15s 心跳**：服务端每 `15s` 发送 `: ping` 保活；仅 `connected` 与持久化 `sync_delta` 帧推进 `Last-Event-ID`（增量日志留存收敛至最近 500 条轻量摘要）；超出窗口自动触发补偿同步。
- **低延迟通信优化**：全量启用 `TCP_NODELAY`、弱 `ETag` / `304 Not Modified` 条件缓存、高速 `gzip`（level=1）响应压缩与入站 `Content-Encoding: gzip` 解压。
- **标准 SSE 事件清单**：`connected`、`message_new`、`message_update`、`message_delete`、`card_patch`、`channel_update`、`badge_sync`。

---

## 4. 频道级免打扰时段（Quiet Hours）

每个频道可独立配置 `quiet_start` 与 `quiet_end`（格式 `HH:MM`，支持跨午夜如 `23:00` - `08:00`，按服务端 `TZ` 时区判定）：
- 免打扰窗口内，常规 `level: "active"` 消息自动降级为 `passive`（静默入库不响铃）；
- `timeSensitive` 与 `critical` 告警正常穿透免打扰提醒；
- 子频道未单独配置时自动继承所属父频道的免打扰窗口。
