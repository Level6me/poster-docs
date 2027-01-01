---
title: 即時推播、APNs 端對端加密與 SSE
section: 系統架構與安全
prev_title: 核心架構與資料模型
prev_url: ./architecture.html
next_title: 安全架構與最佳實踐
next_url: ./security.html
---

# 即時推播、APNs 端對端加密與 SSE 機制

Poster 伺服器端同時維護 **原生 iOS APNs（HTTP/2 + RFC 9180 HPKE 端對端加密）** 與 **SSE 即時事件流** 兩條低延遲通道，兼顧離線推播的端對端隱私保護、桌面小工具展示與 App 前景毫秒級同步。

---

## 1. 原生 iOS APNs 與端對端加密（RFC 9180 HPKE）

### 1.1 架構設計：伺服器加密 → 中繼盲轉發 → 手機本機離線解密
- **預設開箱即用（內建官方密文中繼 + 自動 HPKE 加密）**：部署時只需設定 `POSTER_DOMAIN`（純內網／NAS 亦可用），無需 Apple Developer 帳號與 `.p8` 憑證。用戶端首次連線自動交換裝置公鑰後，通知內容於使用者自建伺服器端加密，**中繼與 Apple 均無法讀取明文**。
- **自建 `.p8` 直連 / 關閉 APNs**：設定 `POSTER_APNS_KEY_PATH` / `POSTER_APNS_KEY_P8` 即自動直連 Apple HTTP/2（ES256 JWT 每 45 分鐘自動輪換）；或設 `POSTER_APNS_RELAY_URL=off` 徹底關閉 APNs。

### 1.2 密碼學規範與金鑰管理（去敏說明）
- **加密套件**：標準 **RFC 9180 HPKE Base Mode**（`DHKEM(X25519, HKDF-SHA256) + HKDF-SHA256 + AES-256-GCM`），`info = poster-apns-e2e-v1`，`AAD = poster-e2e-v1|{kid}|alert`（防止竄改與降級攻擊）。
- **私鑰永不離機**：iOS 17+ 於主 App 與 NSE 共享鑰匙圈（`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`，不隨雲端備份遷移）產生裝置專屬 `X25519` 金鑰對，保留最近 2 代歷史金鑰支援平滑換鑰；僅上傳 32 位元組公鑰與 `kid` 至使用者自己的伺服器。
- **逐裝置獨立加密與 4KB 預算**：多裝置分別以各自公鑰加密；內部明文 JSON 裁剪至 `<= 2700` 位元組，確保外層 Base64url 酬載嚴格 `<= 4096` 位元組。
- **透明隱私邊界**：標題、副標題、正文、頻道、`thread-id`、訊息 ID、`card_key`、驗證碼 `copy`、標籤與媒體路徑全數位於密文內；中繼與 APNs 僅見傳輸所需的裝置路由權杖（不寫入明文日誌）、推播時間／頻率、未讀角標與密文體積區間（≤ 4KB）。
- **加密策略**：`POSTER_APNS_E2E_MODE` 支援 `auto`（預設，自動加密並相容舊版 App）、`strict`（強制加密，嚴禁明文回退）與 `off`；NSE 於本機 `<1ms` 離線解密，純內網部署亦能即時顯示完整通知。

### 1.3 為何取消靈動島／遠端 Live Activity
- iOS 系統限制 NSE 無法攔截或解密 `apns-push-type: liveactivity` 推播；為確保中繼 **100% 零業務明文過境**，伺服器（`v1.6.0+`）與 iOS 用戶端均已取消遠端靈動島與即時動態推播。
- **App 內即時狀態卡片（Live Card）**與**桌面／鎖定畫面小工具（Widget）**皆直連使用者自建伺服器，100% 完整保留。

### 1.4 桌面小工具、Outbox 重試、每裝置 APNs 轉發計數與角標口徑
- 桌面與鎖定畫面小工具（`PosterCardWidget` / `PosterUnreadWidget`）支援 Surface v2 4 種範本、迷你折線圖與狀態色帶。
- **持久化 Outbox 與每裝置 APNs 轉發統計（`v1.7.2`–`v1.10.3`）**：瞬時錯誤透過輕量 `delivery_outbox` 按 `5s → 30s → 120s` 退避重試（預設 TTL `600s`）；每台裝置累計成功／最終失敗次數記錄於 `devices.push_sent_count` / `push_failed_count`，並於 Web 管理後台 `/admin` → 裝置清單即時顯示。
- **端到端加密通知點擊跳轉**：點擊 HPKE 密文通知時，iOS 主 App 直接透過共享鑰匙圈私鑰 `<1ms` 本地離線解包並精準跳轉對應訊息或即時卡（未快取即時卡自動遠端補拉）。
- 刪除訊息時發送靜默 `background` 推播撤回舊橫幅並同步角標（自動排除 `passive` 靜默訊息）。

---

## 2. SSE 即時事件流與頻道免打擾

- 直連 `GET /api/app/stream` 提供信箱級定向分發、15s 心跳、`Last-Event-ID` 增量補同步、`TCP_NODELAY`、弱 `ETag` 與 `gzip` 壓縮。
- 每個頻道支援獨立 `quiet_start` / `quiet_end` 免打擾時段（`active` 降級為 `passive`，`timeSensitive` / `critical` 正常穿透）。
