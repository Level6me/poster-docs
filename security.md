---
title: 安全架构与最佳实践
section: 系统架构与安全
prev_title: 实时推送、APNs 与 SSE
prev_url: ./realtime.html
next_title: 部署运维、环境变量与 FAQ
next_url: ./deployment.html
---

# 安全架构与最佳实践

Poster 服务端遵循「**默认安全、最小权限、纵深防御**」设计原则，覆盖鉴权边界、设备证明、可信代理、出站 SSRF 防护、HTML 富文本消毒与媒体阅后即焚全链路。

---

## 1. 四层鉴权模型与信箱边界

| 访问身份 | 凭据形式 | 可见数据范围 | 允许操作 |
| --- | --- | --- | --- |
| **推送调用方** | `Authorization: Bearer <pst_key>` / `X-Poster-Key` / URL `<key>` | 仅限该密钥（及可选 `channel_scope`） | 推送消息、更新/撤回实时卡、上传媒体 |
| **普通设备客户端** | `X-Poster-Key: <pst_key>` | 仅限本密钥信箱（`owner_key_id`） | 读写本信箱消息/实时卡/频道、管理自身设备订阅、签发子密钥 |
| **Passkey / 管理员会话** | 纯原生 iOS/iPadOS Passkey + Web 后台 Passkey（配置 `POSTER_DOMAIN` 自动开启；`v1.4.15` 起已彻底移除 Web 兜底跳转页与换码接口）或可选密码会话 | 个人账号全部信箱（管理员具备全局管理与邀请码权限，严格隔离跨租户主密钥） | 读写信箱、多设备会话管理、生成/作废邀请码、全局配置 |
| **免密公开访问** | 无凭据（需显式 `POSTER_ALLOW_PUBLIC=1`） | 仅默认信箱 | **默认只读**（写接口一律返回 403，除非显式开启 `POSTER_ALLOW_PUBLIC_WRITES=1`） |

### 1.1 子密钥最小权限（多频道 `channel_scope` + 有效期 `expires_at`）
为每个外部项目（CI、爬虫、监控、脚本）分别创建独立子密钥，并在需要时限定 `channel_scope` 与有效期（`expires_in_days` / `expires_at`）：
- 支持单个频道或**逗号分隔的多频道列表**（如 `ops,ci`），限定父频道时自动涵盖其下属子频道；
- 一旦某个业务项目泄露密钥，仅能向限定频道写入，**无法修改或删除其他频道消息/实时卡**；
- 到期后自动失效（返回 `401`），也可在客户端随时一键吊销立即止损。

### 1.2 设备绑定防劫持（`device_id` + `device_secret`）
- 新设备调用 `POST /api/v1/register` 时，服务端生成高熵 `device_secret` 并仅将哈希持久化在 `push_keys.device_secret_hash`。
- 后续复用同一 `pst_` 密钥重新绑定新的 APNs Token 时，必须回传原 `device_id` 与 `device_secret` 校验通过，防止仅泄露推送密钥的第三方劫持推送接收设备。

### 1.3 会话吊销与全局踢下线
- 单次登出自动写入 `revoked_tokens` 黑名单；
- 调用 `POST /api/app/auth/revoke-all` 会递增全局 `session_epoch`，令所有历史管理会话立刻失效。

---

## 2. 反向代理与 `POSTER_TRUSTED_PROXIES`

在 Nginx / Caddy / OpenResty 后部署时，**务必配置 `POSTER_TRUSTED_PROXIES`**（例如 `127.0.0.1,172.16.0.0/12`）：
- 服务端仅信任命中该白名单来源的 `X-Forwarded-For` 与 `X-Forwarded-Proto` 请求头；
- 若未配置，所有代理头将被忽略，导致：
  1. 服务端误判请求为明文 HTTP，登录 Cookie 不附带 `Secure` 标记；
  2. 所有外部访问者被识别为同一个反代 IP，导致登录与推送限流令牌桶互相干扰。

---

## 3. 出站 Webhook 的 SSRF 防护与 DNS Pinning

服务端代发消息中的 `webhook` 交互动作（`POST /api/app/actions/webhook`）时，强制执行三步防护：

1. **协议校验**：仅放行公网 `http` / `https`，拦截 `file://`、`gopher://` 等非 Web 协议。
2. **全量 DNS 解析与私网拦截**：解析目标域名全部 A / AAAA 记录，拦截环回（`127.0.0.0/8`、`::1`）、RFC1918 内网（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）、链路本地与云元数据地址（`169.254.169.254`）、保留地址及 IPv4-mapped IPv6 地址。
3. **DNS Pinning**：校验通过后直接绑定已验证 IP 建立连接并保留 SNI / `Host` 头，彻底防御 DNS Rebinding 攻击。

> **警告**：生产环境严禁开启 `POSTER_ALLOW_PRIVATE_WEBHOOKS`。

---

## 4. 富文本与 HTML 块安全消毒

- **HTML 双层白名单**：
  - 连同内容整块剔除 `script`、`iframe`、`object`、`embed`、`svg`、`math`、`template`、`head`、`title` 等高危标签；
  - `inline` 模式仅保留 61 个安全排版标签与白名单 CSS 属性，剔除 `url(`、`expression(`、`javascript:`、`@import`；
  - `sandbox` 模式额外剥离 `form`/`input`/`button` 及定位劫持 CSS（`position`/`z-index`/`opacity`/`pointer-events`/`transform`），支持邮件安全 `<head><style>`、`rgb()/rgba()` 与安全表格属性，链接与图片仅放行公网 HTTPS；
  - iOS 客户端统一在禁用 JavaScript 的 `WKWebView` 中渲染，并通过自定义 `WKURLSchemeHandler` 加载本地离线媒体。

---

## 5. 媒体文件与隐私保护

- **Capability URL**：`/media/<sha256>.<ext>` 基于内容哈希不可枚举，响应头固定 `Cache-Control: private, no-store`，防止被 CDN 或共享代理缓存。
- **锁屏脱敏与客户端零留痕**：敏感消息推送时传 `"privacy": true`，锁屏通知脱敏为「私密消息」、禁止 NSE 回源与锁屏图、不进入小组件/Spotlight（且 APNs 离线通知默认采用 RFC 9180 HPKE 端到端加密，中继与 Apple 均不可见正文，远程灵动岛已取消）；iOS 客户端「安全与隐私」还提供**生物识别应用锁、切后台模糊隐私遮罩、剪贴板系统原生定时清空、禁止本地缓存私密消息、外链域名二次确认、通知外链防追踪拦截与一键下线其他全部设备**。
- **服务端阅后即焚**：配置 `POSTER_MEDIA_BURN_AFTER_READ_SECONDS`（如 `300`）后，图片被 iOS 通知扩展下载并持久化进本地离线库后 5 分钟即从服务端磁盘彻底删除，实现「服务端零留图、手机端永久离线可读」。
- **宿主机最小权限**：容器默认启用 `read_only: true` 只读根文件系统、`uid=1000` 非 root 运行、`cap_drop: [ALL]` 与 `no-new-privileges:true`，`.p8` 私钥建议设为 `chmod 400`。
