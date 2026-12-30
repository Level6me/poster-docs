---
title: 安全架構與最佳實踐
section: 系統架構與安全
prev_title: 即時推播、APNs 與 SSE
prev_url: ./realtime.html
next_title: 部署維運、環境變數與 FAQ
next_url: ./deployment.html
---

# 安全架構與最佳實踐

Poster 伺服器端遵循「**預設安全、最小權限、縱深防禦**」設計原則，涵蓋驗證邊界、裝置證明、可信代理、出站 SSRF 防護、HTML 富文本消毒與媒體閱後即焚全鏈路。

---

## 1. 四層驗證模型與信箱邊界

| 存取身分 | 憑證形式 | 可見資料範圍 | 允許操作 |
| --- | --- | --- | --- |
| **推播呼叫方** | `Authorization: Bearer <pst_key>` / `X-Poster-Key` / URL `<key>` | 僅限該金鑰（及可選 `channel_scope`） | 推播訊息、更新/撤回即時卡、上傳媒體 |
| **普通裝置用戶端** | `X-Poster-Key: <pst_key>` | 僅限本金鑰信箱（`owner_key_id`） | 讀寫本信箱訊息/即時卡/頻道、管理自身裝置訂閱、簽發子金鑰 |
| **Passkey / 管理員工作階段** | 純原生 iOS/iPadOS Passkey + Web 後台 Passkey（設定 `POSTER_DOMAIN` 自動開啟；`v1.4.15` 起已徹底移除 Web 備援跳轉頁與換碼介面）或可選密碼工作階段 | 個人帳號全部信箱（管理員具備全域管理與邀請碼權限，嚴格隔離跨租戶主金鑰） | 讀寫信箱、多裝置工作階段管理、產生/作廢邀請碼、全域設定 |
| **免密公開存取** | 無憑證（需明確 `POSTER_ALLOW_PUBLIC=1`） | 僅預設信箱 | **預設唯讀**（寫入介面一律回傳 403，除非明確開啟 `POSTER_ALLOW_PUBLIC_WRITES=1`） |

### 1.1 子金鑰最小權限（多頻道 `channel_scope` + 有效期限 `expires_at`）
為每個外部專案（CI、爬蟲、監控、指令碼）分別建立獨立子金鑰，並在需要時限定 `channel_scope` 與有效期限（`expires_in_days` / `expires_at`）：
- 支援單一頻道或**逗號分隔的多頻道清單**（如 `ops,ci`），限定父頻道時自動涵蓋其下屬子頻道；
- 一旦某個業務專案外洩金鑰，僅能向限定頻道寫入，**無法修改或刪除其他頻道訊息/即時卡**；
- 到期後自動失效（回傳 `401`），也可在用戶端隨時一鍵撤銷立即止損。

### 1.2 裝置綁定防劫持（`device_id` + `device_secret`）
- 新裝置呼叫 `POST /api/v1/register` 時，伺服器端產生高熵 `device_secret` 並僅將雜湊持久化在 `push_keys.device_secret_hash`。
- 後續複用同一 `pst_` 金鑰重新綁定新的 APNs Token 時，必須回傳原 `device_id` 與 `device_secret` 校驗通過，防止僅外洩推播金鑰的第三方劫持推播接收裝置。

### 1.3 工作階段撤銷與全域強制登出
- 單次登出自動寫入 `revoked_tokens` 黑名單；
- 呼叫 `POST /api/app/auth/revoke-all` 會遞增全域 `session_epoch`，令所有歷史管理工作階段立刻失效。

---

## 2. 反向代理與 `POSTER_TRUSTED_PROXIES`

在 Nginx / Caddy / OpenResty 後方部署時，**務必設定 `POSTER_TRUSTED_PROXIES`**（例如 `127.0.0.1,172.16.0.0/12`）：
- 伺服器端僅信任命中該白名單來源的 `X-Forwarded-For` 與 `X-Forwarded-Proto` 請求標頭；
- 若未設定，所有代理標頭將被忽略，導致：
  1. 伺服器端誤判請求為明文 HTTP，登入 Cookie 不附帶 `Secure` 標記；
  2. 所有外部存取者被識別為同一個反代 IP，導致登入與推播限流令牌桶互相干擾。

---

## 3. 出站 Webhook 的 SSRF 防護與 DNS Pinning

伺服器端代發訊息中的 `webhook` 互動動作（`POST /api/app/actions/webhook`）時，強制執行三步防護：

1. **協定校驗**：僅放行公網 `http` / `https`，攔截 `file://`、`gopher://` 等非 Web 協定。
2. **全量 DNS 解析與私網攔截**：解析目標網域全部 A / AAAA 紀錄，攔截迴環（`127.0.0.0/8`、`::1`）、RFC1918 內網（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）、鏈路本地與雲端中繼資料位址（`169.254.169.254`）、保留位址及 IPv4-mapped IPv6 位址。
3. **DNS Pinning**：校驗通過後直接綁定已驗證 IP 建立連線並保留 SNI / `Host` 標頭，徹底防禦 DNS Rebinding 攻擊。

> **警告**：正式環境嚴禁開啟 `POSTER_ALLOW_PRIVATE_WEBHOOKS`。

---

## 4. 富文本與 HTML 塊安全消毒

- **HTML 雙層白名單**：
  - 連同內容整塊剔除 `script`、`iframe`、`object`、`embed`、`svg`、`math`、`template`、`head`、`title` 等高危標籤；
  - `inline` 模式僅保留 61 個安全排版標籤與白名單 CSS 屬性，剔除 `url(`、`expression(`、`javascript:`、`@import`；
  - `sandbox` 模式額外剝離 `form`/`input`/`button` 及定位劫持 CSS（`position`/`z-index`/`opacity`/`pointer-events`/`transform`），支援郵件安全 `<head><style>`、`rgb()/rgba()` 與安全表格屬性，連結與圖片僅放行公網 HTTPS；
  - iOS 用戶端統一在停用 JavaScript 的 `WKWebView` 中渲染，並透過自訂 `WKURLSchemeHandler` 載入本機離線媒體。

---

## 5. 媒體檔案與隱私保護

- **Capability URL**：`/media/<sha256>.<ext>` 基於內容雜湊不可列舉，回應標頭固定 `Cache-Control: private, no-store`，防止被 CDN 或共用代理快取。
- **鎖定畫面遮罩與用戶端零留痕**：敏感訊息推播時傳 `"privacy": true`，鎖定畫面通知遮罩為「私密訊息」、禁止 NSE 回源與鎖定畫面圖片、不進入小工具/Spotlight（且 APNs 離線通知預設採用 RFC 9180 HPKE 端對端加密，中繼與 Apple 均不可見正文，遠端靈動島已取消）；iOS 用戶端「安全與隱私」還提供**生物辨識應用程式鎖、切背景模糊隱私遮罩、剪貼簿系統原生定時清空、禁止本機快取私密訊息、外連網域二次確認、通知外連防追蹤攔截與一鍵登出其他全部裝置**。
- **伺服器端閱後即焚**：設定 `POSTER_MEDIA_BURN_AFTER_READ_SECONDS`（如 `300`）後，圖片被 iOS 通知擴充功能下載並持久化進本機離線庫後 5 分鐘即從伺服器端磁碟徹底刪除，實現「伺服器端零留圖、手機端永久離線可讀」。
- **宿主機最小權限**：容器預設啟用 `read_only: true` 唯讀根檔案系統、`uid=1000` 非 root 執行、`cap_drop: [ALL]` 與 `no-new-privileges:true`，`.p8` 私鑰建議設為 `chmod 400`。
