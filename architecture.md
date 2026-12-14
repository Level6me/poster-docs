---
title: 核心架构与数据模型
section: 系统架构与安全
prev_title: 推送与 HTTP API 全量手册
prev_url: ./api-reference.html
next_title: 实时推送、APNs 与 SSE
next_url: ./realtime.html
---

# 核心架构与数据模型

Poster 服务端采用**单进程多线程 HTTP + SQLite WAL** 架构，零 Redis / MQ 等外部重中间件依赖，常驻内存占用通常低于 60MB，专为个人与小团队长期稳定自托管设计。

---

## 1. 服务端模块分层

| 核心模块 | 职责说明 |
| --- | --- |
| **CLI 入口层** | 读取环境变量、初始化数据库与后台调度器、监听退出信号优雅停机 |
| **HTTP 协议与路由层** | 路由分发、密钥与会话鉴权、令牌桶限流、SSE 实时长连接分发 |
| **业务编排层** | 推送入库、实时卡 `upsert`/`patch`、延迟定时调度、媒体生命周期清理、多信箱隔离查询、异步推送派发 |
| **协议归一化引擎** | `poster.push.v1` 唯一事实源：顶层与块字段清洗、别名映射、HTML 双层白名单消毒、APNs 4KB 载荷构造 |
| **存储与检索层** | SQLite WAL 线程连接池、幂等 Schema 迁移、FTS5 `trigram` 全文索引维护 |
| **APNs 推送客户端** | 原生 HTTP/2 持久连接、ES256 JWT（45 分钟自动轮换）、灵动岛 Live Activity 推送与失效令牌自动清理 |
| **安全出站客户端** | 统一 Webhook 出站代理，内置公网 SSRF 拦截与 DNS Pinning（防御 DNS Rebinding） |

---

## 2. 独立密钥多信箱隔离机制

Poster 以「**一把 `pst_` 密钥 = 一个独立信箱**」实现原生多设备 / 多租户隔离：

1. **自助注册**：iOS 客户端首次添加服务器时通过 `POST /api/v1/register` 自动获颁唯一 `pst_` 密钥及一次性设备证明 `device_secret`。
2. **写入隔离**：推送请求经由密钥归属到对应 `owner_key_id`。不同信箱允许存在相同 `card_key`（数据库唯一约束为 `UNIQUE(owner_key_id, card_key)`），互不干扰。
3. **读取与 SSE 隔离**：客户端读接口与 `/api/app/stream` 携带 `X-Poster-Key`，服务端严格按 `owner_key_id` 过滤数据并定向投递 SSE 事件；普通设备视角绝不泄露其他信箱数据或全局系统配置。
4. **管理员全局视角**：设置 `POSTER_ADMIN_PASSWORD` 登录后获得管理会话（`is_admin = true`），可全局查看和管理所有信箱、密钥、设备与系统配置。

---

## 3. SQLite WAL 与数据表结构

数据库开启 `PRAGMA journal_mode=WAL`（并发读写互不阻塞），并构建基于 FTS5 `trigram` 的全文检索虚表（原生支持中文任意 3 字以上子串及英文片段高速检索，同步覆盖标题、摘要、正文与结构化块文本）。

| 数据表 | 核心用途 | 关键字段与约束 |
| --- | --- | --- |
| `push_keys` | 推送密钥与信箱主表 | `id` (PK)、`name`、`token` (UNIQUE)、`channel_scope`、`device_secret_hash`、`last_used_at` |
| `messages` | 消息与实时卡片主表 | `id` (PK)、`owner_key_id`、`kind` (`message`/`live_card`)、`card_key`、`channel`、`thread`、`title`、`subtitle`、`summary`、`body`、`blocks_json`、`actions_json`、`history_json`、`images_json`、`level`、`tone`、`is_read`、`starred`、`pinned`、`privacy`、`revision`、`expires_at`；`UNIQUE(owner_key_id, card_key)` |
| `messages_fts` | FTS5 `trigram` 全文虚表 | 索引 `title, subtitle, summary, body, tags, thread`（支持 `contentless_delete=1` 控体积） |
| `channels` | 多级频道与免打扰表 | `id` (PK)、`parent_id`（最多三级层级）、`name`、`icon`（Emoji 或图片 URL，最长 512 字符）、`icon_locked`、`color`、`quiet_start`、`quiet_end`、`retention_days`、`show_in_inbox`、`sort_order` |
| `devices` | 推送设备订阅表 | `id` (PK)、`owner_key_id`、`channel_type`、`endpoint` (UNIQUE)、`apns_token`、`apns_env`、`bundle_id`、`device_id`、`subscribed_channels`、`muted`、`active` |
| `live_activities` | 灵动岛令牌绑定表 | 绑定 `(owner_key_id, card_key, apns_token, apns_env, bundle_id)`，用于后台推送锁屏实时进度 |
| `scheduled_pushes` | 定时/延迟投递队列 | 持久化存储含 `delay` / `schedule_at` 的待投递载荷，服务重启不丢失 |
| `settings` | 系统 KV 配置表 | 系统级参数与 `session_epoch` |
| `revoked_tokens` | 已吊销会话令牌黑名单 | 支撑单点登出与 `revoke-all`，保留 90 天后自动清理 |

---

## 4. 多级分类与统计上卷规则

- **最多三级层级（一级 → 二级 → 三级）**：通过 `channels.parent_id` 建立树状父子关系，禁止四级嵌套与环路引用。
- **统计上卷与下钻查询**：`GET /api/app/channels` 与 `bootstrap` 返回的父频道 `unread` / `total` / `live_cards` 自动聚合自身及全部后代子频道，同时保留直属计数（`direct_unread` / `direct_total` / `direct_live_cards`）；按父频道查询消息流、线程流或一键已读时自动覆盖全部子分类。
- **级联删除与按范围清空**：删除频道会级联删除其下所有多级子频道及名下全部消息、实时卡与卡片历史；清空频道支持按 `scope`（`all` / `inbox` / `live_cards`）精细分流清空。
- **免打扰继承**：子频道未单独配置 `quiet_start` / `quiet_end` 时自动继承所属父频道的免打扰时段。
