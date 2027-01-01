---
title: 推送与 HTTP API 全量手册
section: 协议与内容规范
prev_title: 三级频道与实时数据卡片
prev_url: ./channels-cards.html
next_title: 核心架构与数据模型
next_url: ./architecture.html
---

# 推送与 HTTP API 全量手册

Poster 服务端提供三组清晰分层的 HTTP API：
- **推送与开放接口（`/api/v1/*`、`/p/*`）**：使用推送密钥鉴权（`Authorization: Bearer <PUSH_KEY>`、`X-Poster-Key: <PUSH_KEY>` 或短链路径携带）。
- **客户端应用接口（`/api/app/*`）**：供原生 iOS 客户端与集成脚本使用，支持 `X-Poster-Key`（信箱视图）或管理会话 Token（全局管理视图）。
- **基础探针与契约接口（`/health`、`/api/v1/schema`）**：免鉴权开放。

---

## 1. 推送写入与实时卡片接口

| 方法与路径 | 说明 |
| --- | --- |
| `POST /api/v1/push` | 标准 JSON 富文本/结构化推送入口，支持幂等头 `Idempotency-Key` 与入站 `Content-Encoding: gzip` 压缩请求体 |
| `GET / POST /p/<key>/<body>` | 极简 1 段路径推送 |
| `GET / POST /p/<key>/<title>/<body>` | 极简 2 段路径推送 |
| `GET / POST /p/<key>/<title>/<subtitle>/<body>` | 极简 3 段路径推送，均支持 Query/JSON 标准参数（`channel`/`subchannel`/`copy`/`auto_copy`/`icon`/`image`/`url`/`level`/`ttl`/`delay`/`silent`/`card_mode`/`ends_in`/`hide_after` 等） |
| `PUT /api/v1/cards/<card_key>` | 创建或覆盖实时数据卡片（固定 `mode=upsert`、`kind=live_card`） |
| `PATCH /api/v1/cards/<card_key>` | 原地增量刷新实时卡片：按 `key` 深度合并 `metrics`、支持 **`patch_blocks` 按 `block.id` 定向更新/追加图表与日志**、追加 `timeline_append`，默认 `notify=false` 静默更新 |
| `DELETE /api/v1/cards/<card_key>` | 按 `card_key` 撤回并删除实时卡片（同步下发静默撤回推送清除锁屏横幅） |
| `DELETE /api/v1/messages/<id_or_card_key>` | 按消息 ID 或 `card_key` 撤回并删除普通消息 |

### 幂等推送机制（`Idempotency-Key`）

调用 `POST /api/v1/push` 时可附带请求头 `Idempotency-Key: <任意唯一串>`：
- 若请求体未显式传 `card_key`，服务端自动生成 `idem-<sha256(Idempotency-Key)[:32]>` 作为 `card_key`；
- 网络重试触发相同 `Idempotency-Key` 时自动按 `UNIQUE(owner_key_id, card_key)` 执行幂等 upsert，避免重复消息与重复响铃。

---

## 2. 设备注册、媒体上传与契约探针接口

| 方法与路径 | 鉴权 | 说明 |
| --- | --- | --- |
| `POST /api/v1/register` | 免登录自助 | 零登录设备注册：自动签发/复用 `pst_` 密钥，绑定 APNs Token 并返回一次性 `device_secret` 与设备会话令牌 |
| `POST /api/v1/media` | Push Key | 上传图片（PNG/JPEG/WebP/GIF/AVIF，单图 `<= 5MB`），支持 `multipart/form-data`、原始二进制流与 JSON Base64；按 SHA-256 去重返回 `/media/<sha256>.<ext>`（限流返回 `Retry-After`） |
| `GET /media/<id>` | Capability URL | 读取已上传媒体（响应头 `Cache-Control: private, no-store`，若启用阅后即焚则从首次读取开始计时销毁） |
| `GET /api/v1/schema` | 免鉴权 | 返回机器可读的 `poster.push.v1` 完整 JSON 契约 |
| `GET /health` | 免鉴权 | 服务健康检查，返回 `{"status":"ok","version":...,"schema_version":1}` |

---

## 3. 客户端应用接口（`/api/app/*`）

### 3.1 认证与会话

| 方法与路径 | 说明 |
| --- | --- |
| `GET /api/app/auth/status` | 查询当前鉴权模式、是否需要登录、当前会话角色 |
| `POST /api/app/auth/login` | 使用 `POSTER_ADMIN_PASSWORD` 登录获取管理会话（HttpOnly Cookie + Bearer Token） |
| `POST /api/app/auth/refresh` | 续期当前有效会话令牌 |
| `POST /api/app/auth/logout` | 登出并吊销当前令牌 |
| `POST /api/app/auth/revoke-all` | 递增全局 `session_epoch`，一键令所有历史管理会话失效 |
| `GET / POST / DELETE /api/app/auth/invites[/<id>]` | 管理员查看未过期邀请码、生成 15 分钟一次性注册邀请码或立即作废 |

### 3.2 数据读取与实时流

| 方法与路径 | 说明 |
| --- | --- |
| `GET /api/app/bootstrap` | 首屏聚合接口（参数 `include_feed=1&limit=30`），一次性返回 `channels`、`devices`、`keys`、`unread`、`apns`、`settings`、`mailbox` 及首批消息/实时卡（实时卡保留完整块结构；支持 `ETag` / `304` 条件缓存） |
| `GET /api/app/stream` | SSE 实时事件流（支持 `Last-Event-ID` 断线重连补偿） |
| `GET /api/app/messages` | 分页查询消息列表，支持 `channel`（传父分类自动包含全部后代子分类）、`thread`、`tag`、`kind`、`unread=1`、`starred=1`、`read_later=1`、`include_hidden=1`、`q`（FTS5 全文检索与中文多词检索）、`limit`、`offset`、`lite=1`（`<=600` 字短消息智能免裁剪直接返回完整正文）与 `ETag` / `304` 条件缓存 |
| `GET /api/app/messages/batch` | 批量获取最多 20 条完整消息正文（`?ids=1,2,3`），供客户端静默预取实现详情 0ms 秒开 |
| `GET /api/app/threads` | 按话题线程聚合查询消息流（返回 `is_thread`、`count`、`unread`、`latest`） |
| `GET /api/app/messages/<id>` | 获取单条完整消息（含全部未裁剪的 `blocks`、`body`、`history`，支持 `ETag` / `304`） |
| `GET /api/app/cards` | 获取全部实时数据卡片列表（支持 `ETag` / `304`） |
| `GET /api/app/channels` | 获取频道列表及多级层级统计（含 `parent_id`、`icon_locked`、聚合 `unread`/`total`/`live_cards` 与直属 `direct_unread`） |
| `GET /api/app/devices` | 获取当前可见设备订阅列表（含 `e2e_enabled`、`last_push_ok_at`、`last_push_status`、`push_sent_count`、`push_failed_count`、`apns_sent_count`、`apns_failed_count`） |
| `GET /api/admin/devices` | 管理员查看全站设备订阅与每台设备累计 **`APNs 转发`** 成功/失败数（Web 管理后台 `/admin` → 「设备」页实时展示） |
| `GET /api/app/keys` | 获取推送密钥列表及按 `sent_key_id` 统计的实际推送频道/消息数（设备视角仅返回自身密钥） |

### 3.3 写操作与管理接口

| 方法与路径 | 说明 |
| --- | --- |
| `POST /api/app/messages/<id>/(read\|unread\|star\|pin\|read-later)` | 单条消息已读/未读/收藏/置顶/稍后阅读变更，返回权威 `unread` 与 `channels` |
| `POST /api/app/messages/read-all` | 一键全部已读（可选按 `channel` 限定；传父分类同步标已读全部子分类） |
| `DELETE /api/app/messages/<id_or_key>` | 删除消息或实时卡 |
| `POST /api/app/channels` / `DELETE /api/app/channels/<id>` | 创建/更新频道（支持 `parent_id`、Emoji/图片图标、`icon_locked`、免打扰、保留天数）或级联删除频道及其下全部内容 |
| `POST /api/app/channels/batch-delete` | 批量删除多个频道及其下属子分类与内容（极速分块清理，支持 `ids` 数组） |
| `POST /api/app/channels/<id>/clear` | 按 `scope`（`all` / `inbox` / `live_cards`）清空频道及其下多级子分类内容，返回 `{ok, channel, scope, deleted, unread, channels}` |
| `POST /api/app/devices` / `PUT / DELETE /api/app/devices/<id>` | 注册/修改/删除 APNs 设备订阅 |
| `POST /api/app/devices/live-activity` / `live-activity/start-token` / `live-activity/unregister` | （历史兼容保留，v1.6.0+ 已取消远程灵动岛推送以确保中继 100% 零明文 HPKE） |
| `POST /api/app/devices/<id>/test` / `POST /api/app/push-test` | 发送设备/链路诊断测试推送（带 5 次/30 秒防刷限流） |
| `POST /api/app/keys` / `DELETE /api/app/keys/<id>` | 创建（支持逗号分隔多频道 `channel_scope` 与可选 `expires_in_days`/`expires_at` 有效期）或吊销推送密钥 |
| `POST /api/app/actions/webhook` | 服务端代发消息内 `webhook` 交互动作（强制公网 SSRF + DNS Pinning 校验） |

---

## 4. 响应示例与错误码速查

### 成功写入响应示例（`POST /api/v1/push`）

```json
{
  "ok": true,
  "id": 1024,
  "card_key": "ops-deploy-42",
  "channel": "ops.deploy",
  "kind": "message"
}
```

### 常见错误码

| HTTP 状态码 | 常见原因 | 排查方式 |
| --- | --- | --- |
| `400 Bad Request` | JSON 语法错误、内容为空或上传图片格式非法 | 检查请求体是否为 UTF-8 合法 JSON 对象 |
| `401 Unauthorized` | 未传或传错 `POSTER_KEY` | 核对 `Authorization: Bearer <POSTER_KEY>` 或 `X-Poster-Key` |
| `403 Forbidden` | 子密钥配置了 `channel_scope` 且目标频道越权，或免密公开模式禁止写入 | 核对子密钥允许范围或登录管理会话 |
| `413 Payload Too Large` | 请求体或上传媒体超限（单图 `<= 5MB`） | 压缩图片后先经 `POST /api/v1/media` 上传再引用 |
| `429 Too Many Requests` | 触发令牌桶限流 | 高频监控改用 `PATCH /api/v1/cards/<key>` 并合理合并节流 |
