---
title: リアルタイム通知・HPKE 暗号化 APNs・SSE
section: アーキテクチャとセキュリティ
prev_title: コアアーキテクチャとデータモデル
prev_url: ./architecture.html
next_title: セキュリティ設計とベストプラクティス
next_url: ./security.html
---

# リアルタイム通知・APNs エンドツーエンド暗号化・SSE

Poster サーバーは **ネイティブ iOS APNs（HTTP/2 + RFC 9180 HPKE エンドツーエンド暗号化）** と **SSE リアルタイムイベントストリーム** の 2 系統を維持し、オフライン通知のプライバシー保護、ウィジェット表示、アプリ内ミリ秒同期を両立します。

---

## 1. ネイティブ iOS APNs とエンドツーエンド暗号化（RFC 9180 HPKE）

### 1.1 設計概要：サーバー暗号化 → リレー盲目転送 → 端末オフライン復号
- **ゼロ設定デフォルト（公式暗号文リレー＋自動 HPKE 暗号化）**：`POSTER_DOMAIN` を設定するだけ（LAN / NAS 環境でも可）で、Apple Developer アカウントや `.p8` 証明書なしで利用できます。iOS アプリ初回登録時に端末公開鍵を交換し、セルフホストサーバー側で端末ごとに暗号化するため、**リレーも Apple も平文を閲覧できません**。
- **独自 `.p8` 直結 / APNs 無効化**：`POSTER_APNS_KEY_PATH` / `POSTER_APNS_KEY_P8` を設定すると Apple HTTP/2 へ直接接続（ES256 JWT を 45 分ごとに自動ローテーション）、`POSTER_APNS_RELAY_URL=off` で APNs を完全に無効化できます。

### 1.2 暗号仕様と鍵管理（機密除外概要）
- **標準暗号スイート**：**RFC 9180 HPKE Base Mode**（`DHKEM(X25519, HKDF-SHA256) + HKDF-SHA256 + AES-256-GCM`）、`info = poster-apns-e2e-v1`、`AAD = poster-e2e-v1|{kid}|alert` により改ざん・ダウングレードを防止。
- **秘密鍵は端末外へ一切出ない**：iOS 17+ のアプリ本体＋NSE 共有 Keychain（`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`、クラウドバックアップ対象外）で端末固有の `X25519` 鍵ペアを生成し、鍵更新時の進行中通知に備えて直近 2 世代を保持。公開鍵（32 バイト）と `kid` のみをユーザー自身のサーバーへ送信します。
- **端末別暗号化と 4KB 制限**：端末ごとに独立暗号化し、内部 JSON を `<= 2700` バイトへ安全トリミングすることで外層ペイロードを常に `<= 4096` バイト以内に収めます。
- **透明なプライバシー境界**：タイトル、サブタイトル、本文、チャンネル、`thread-id`、メッセージ ID、`card_key`、OTP `copy`、タグ、メディア URL はすべて暗号文内。リレー／APNs に見えるのは配送に必要なデバイストークン（平文ログ非出力）、送信時刻・頻度、バッジ数、暗号文サイズ帯（≤ 4KB）のみです。
- **暗号ポリシー**：`POSTER_APNS_E2E_MODE` は `auto`（デフォルト、公開鍵登録済み端末を自動暗号化し旧クライアントとも互換）、`strict`（暗号化強制、平文フォールバック禁止）、`off` を選択可能。NSE が `<1ms` でローカル復号するため、公衆ドメインのない LAN / NAS サーバーでも完全な通知本文を表示できます。

### 1.3 Dynamic Island / リモート Live Activity 廃止の理由
- iOS の仕様上、NSE は `apns-push-type: liveactivity` 通知を復号できません。リレー経由の平文漏えい経路を **100% 排除** するため、サーバー（`v1.6.0+`）と iOS クライアント双方でリモート Live Activity / Dynamic Island を廃止しました。
- **アプリ内ライブカード** および **ホーム画面／ロック画面ウィジェット** はユーザー自身のサーバーへ直接同期するため、100% そのまま利用できます。

### 1.4 ウィジェット・Outbox リトライ・デバイス別 APNs 転送数・バッジ仕様
- ウィジェット（`PosterCardWidget` / `PosterUnreadWidget`）は Surface v2 の 4 テンプレート、ミニ折れ線グラフ、ステータス帯に対応。
- **永続 Outbox & デバイス別 APNs 転送数（`v1.7.2`–`v1.10.3`）**：一時的な通信エラーは `delivery_outbox` で `5s → 30s → 120s` 自動リトライ（既定 TTL `600s`）。デバイスごとの累計転送成功／最終失敗数（`push_sent_count` / `push_failed_count`）は Web 管理画面 `/admin` の「デバイス」一覧に表示されます。
- **暗号化通知タップ遷移**：HPKE 暗号化通知をタップすると、iOS アプリ本体が共有キーチェーンの秘密鍵で `<1ms` ローカル復号し、該当メッセージまたはライブカードへ直接遷移します（未キャッシュのライブカードは自動取得）。
- メッセージ削除時はサイレント `background` 通知でバナーを取消し、`passive` 通知を除外した未読バッジを同期します。

---

## 2. SSE ストリームとチャンネルおやすみ時間

- `GET /api/app/stream` によるメールボックス単位のリアルタイム配信、15 秒ハートビート、`Last-Event-ID` 差分補完、`TCP_NODELAY`、弱 `ETag`、`gzip` 圧縮に対応。
- チャンネルごとの `quiet_start` / `quiet_end`（日またぎ対応）では `active` を `passive` へ自動降格し、`timeSensitive` / `critical` は貫通通知します。
