---
title: プッシュ・HTTP API 全リファレンス
section: プロトコル・ブロック仕様
prev_title: 3階層チャンネルとライブカード
prev_url: ./channels-cards.html
next_title: コアアーキテクチャとデータモデル
next_url: ./architecture.html
---

# プッシュ・HTTP API 全リファレンス

Poster サーバーは、明確に階層化された 3 グループの HTTP API を提供しています：
- **プッシュ・公開エンドポイント（`/api/v1/*`、`/p/*`）**：プッシュキーで認証します（`Authorization: Bearer <PUSH_KEY>`、`X-Poster-Key: <PUSH_KEY>`、または短リンクパス内指定）。
- **クライアントアプリ用エンドポイント（`/api/app/*`）**：ネイティブ iOS クライアントおよび連携スクリプト向けであり、`X-Poster-Key`（メールボックスビュー）または管理セッショントークン（グローバル管理ビュー）に対応しています。
- **基本プローブ・コントラクトエンドポイント（`/health`、`/api/v1/schema`）**：認証なしで公開されています。

---

## 1. プッシュ書き込み・ライブカード API

| メソッドとパス | 説明 |
| --- | --- |
| `POST /api/v1/push` | 標準 JSON リッチテキスト／構造化プッシュの入口。べき等ヘッダー `Idempotency-Key` および受信側 `Content-Encoding: gzip` 圧縮ボディに対応 |
| `GET / POST /p/<key>/<body>` | 極短 1 セグメントパスによるプッシュ |
| `GET / POST /p/<key>/<title>/<body>` | 極短 2 セグメントパスによるプッシュ |
| `GET / POST /p/<key>/<title>/<subtitle>/<body>` | 極短 3 セグメントパスによるプッシュ。いずれも Query / JSON 標準パラメータ（`channel`/`subchannel`/`copy`/`auto_copy`/`icon`/`image`/`url`/`level`/`ttl`/`delay`/`silent`/`card_mode`/`ends_in`/`hide_after` 等）に対応 |
| `PUT /api/v1/cards/<card_key>` | ライブデータカードの作成または上書き（`mode=upsert`、`kind=live_card` 固定） |
| `PATCH /api/v1/cards/<card_key>` | ライブカードのその場差分更新：`key` 単位で `metrics` をディープマージし、**`patch_blocks` による `block.id` 指定のチャート・ログ更新／追記**や `timeline_append` 追記に対応。デフォルト `notify=false` でサイレント更新 |
| `DELETE /api/v1/cards/<card_key>` | `card_key` 指定でライブカードを取り消し・削除（サイレント取り消し通知を配信し、ロック画面バナーも消去） |
| `DELETE /api/v1/messages/<id_or_card_key>` | メッセージ ID または `card_key` 指定で通常メッセージを取り消し・削除 |

### べき等プッシュ機構（`Idempotency-Key`）

`POST /api/v1/push` の呼び出し時にリクエストヘッダー `Idempotency-Key: <任意のユニーク文字列>` を付与できます：
- リクエストボディで `card_key` が明示されていない場合、サーバーが自動的に `idem-<sha256(Idempotency-Key)[:32]>` を `card_key` として生成します。
- ネットワークリトライ等で同一の `Idempotency-Key` が再送された場合、`UNIQUE(owner_key_id, card_key)` に従ってべき等 upsert を実行し、重複メッセージや二重鳴動を防止します。

---

## 2. デバイス登録・メディアアップロード・コントラクトプローブ API

| メソッドとパス | 認証 | 説明 |
| --- | --- | --- |
| `POST /api/v1/register` | ログイン不要のセルフサービス | ゼロログインのデバイス登録：`pst_` キーを自動発行／再利用し、APNs トークンを紐づけてワンタイム `device_secret` とデバイスセッショントークンを返却 |
| `POST /api/v1/media` | Push Key | 画像アップロード（PNG/JPEG/WebP/GIF/AVIF、1 枚あたり `<= 5MB`）。`multipart/form-data`、生バイナリストリーム、JSON Base64 に対応。SHA-256 で重複排除し `/media/<sha256>.<ext>` を返却（レート制限時は `Retry-After` を返却） |
| `GET /media/<id>` | Capability URL | アップロード済みメディアを取得（レスポンスヘッダー `Cache-Control: private, no-store`。閲覧後自動削除が有効な場合は初回取得時からタイマー開始） |
| `GET /api/v1/schema` | 認証不要 | 機械可読な `poster.push.v1` 完全 JSON コントラクトを返却 |
| `GET /health` | 認証不要 | サービスヘルスチェック。`{"status":"ok","version":...,"schema_version":1}` を返却 |

---

## 3. クライアントアプリ用 API（`/api/app/*`）

### 3.1 認証とセッション

| メソッドとパス | 説明 |
| --- | --- |
| `GET /api/app/auth/status` | 現在の認証モード、ログイン要否、現在のセッションロールを照会 |
| `POST /api/app/auth/login` | `POSTER_ADMIN_PASSWORD` を用いてログインし管理セッション（HttpOnly Cookie + Bearer Token）を取得 |
| `POST /api/app/auth/refresh` | 現在有効なセッショントークンを更新延長 |
| `POST /api/app/auth/logout` | ログアウトし現在のトークンを失効 |
| `POST /api/app/auth/revoke-all` | グローバル `session_epoch` をインクリメントし、過去のすべての管理セッションを一括失効 |
| `GET / POST / DELETE /api/app/auth/invites[/<id>]` | 管理者が未期限切れの招待コードを参照、15 分有効のワンタイム登録招待コードを発行、または即時無効化 |

### 3.2 データ取得とリアルタイムストリーム

| メソッドとパス | 説明 |
| --- | --- |
| `GET /api/app/bootstrap` | 初期表示用集約エンドポイント（パラメータ `include_feed=1&limit=30`）。`channels`、`devices`、`keys`、`unread`、`apns`、`settings`、`mailbox` および初回分のメッセージ／ライブカードを一括返却（ライブカードは完全なブロック構造を保持、`ETag` / `304` 条件付きキャッシュ対応） |
| `GET /api/app/stream` | SSE リアルタイムイベントストリーム（`Last-Event-ID` による切断再接続補償に対応） |
| `GET /api/app/messages` | ページネーション付きメッセージ一覧取得。`channel`（親カテゴリ指定で配下の全サブカテゴリを自動包含）、`thread`、`tag`、`kind`、`unread=1`、`starred=1`、`read_later=1`、`include_hidden=1`、`q`（FTS5 全文検索・CJK 複数語検索）、`limit`、`offset`、`lite=1`（`<=600` 文字の短文メッセージはトリミングせず完全本文を返却）、および `ETag` / `304` 条件付きキャッシュに対応 |
| `GET /api/app/messages/batch` | 最大 20 件の完全メッセージ本文を一括取得（`?ids=1,2,3`）。クライアントのバックグラウンド事前取得による詳細画面 0ms 即時表示用 |
| `GET /api/app/threads` | スレッド単位で集約したメッセージストリームを取得（`is_thread`、`count`、`unread`、`latest` を返却） |
| `GET /api/app/messages/<id>` | 単一の完全メッセージを取得（トリミングされていない全 `blocks`、`body`、`history` を含み、`ETag` / `304` に対応） |
| `GET /api/app/cards` | 全ライブデータカード一覧を取得（`ETag` / `304` に対応） |
| `GET /api/app/channels` | チャンネル一覧と多階層統計を取得（`parent_id`、`icon_locked`、集約 `unread`/`total`/`live_cards`、直属 `direct_unread` を含む） |
| `GET /api/app/devices` | 現在可視のデバイス購読一覧を取得（`e2e_enabled`、`last_push_ok_at`、`last_push_status`、`push_sent_count`、`push_failed_count`、`apns_sent_count`、`apns_failed_count` を含む） |
| `GET /api/admin/devices` | 管理者向けに全デバイス購読とデバイス別 **APNs 転送**累計成功／失敗数を取得（Web 管理画面 `/admin` → デバイスに表示） |
| `GET /api/app/keys` | プッシュキー一覧および `sent_key_id` 別に集計された実際のプッシュチャンネル／メッセージ数を取得（デバイスビューでは自身のキーのみ返却） |

### 3.3 書き込み操作・管理 API

| メソッドとパス | 説明 |
| --- | --- |
| `POST /api/app/messages/<id>/(read\|unread\|star\|pin\|read-later)` | 単一メッセージの既読／未読／お気に入り／ピン留め／あとで読むを変更し、最新の `unread` と `channels` を返却 |
| `POST /api/app/messages/read-all` | 一括すべて既読（任意で `channel` 指定可。親カテゴリ指定時は配下サブカテゴリも一括既読） |
| `DELETE /api/app/messages/<id_or_key>` | メッセージまたはライブカードを削除 |
| `POST /api/app/channels` / `DELETE /api/app/channels/<id>` | チャンネルの作成／更新（`parent_id`、絵文字／画像アイコン、`icon_locked`、おやすみ時間、保持日数に対応）またはチャンネルおよび配下の全コンテンツをカスケード削除 |
| `POST /api/app/channels/batch-delete` | 複数チャンネルおよび配下サブカテゴリとコンテンツを一括削除（高速チャンク削除、`ids` 配列対応） |
| `POST /api/app/channels/<id>/clear` | `scope`（`all` / `inbox` / `live_cards`）指定でチャンネルおよび配下の多階層サブカテゴリ内容をクリアし、`{ok, channel, scope, deleted, unread, channels}` を返却 |
| `POST /api/app/devices` / `PUT / DELETE /api/app/devices/<id>` | APNs デバイス購読の登録／変更／削除 |
| `POST /api/app/devices/live-activity` / `live-activity/start-token` / `live-activity/unregister` | （後方互換のみ保持。v1.6.0+ では HPKE ゼロ平文方針によりリモート Live Activity プッシュを廃止） |
| `POST /api/app/devices/<id>/test` / `POST /api/app/push-test` | デバイス／配信経路診断用のテストプッシュを送信（5 回 / 30 秒の連打防止レート制限あり） |
| `POST /api/app/keys` / `DELETE /api/app/keys/<id>` | プッシュキーの作成（カンマ区切り複数チャンネル `channel_scope` および任意の `expires_in_days`/`expires_at` 有効期限に対応）または失効 |
| `POST /api/app/actions/webhook` | メッセージ内の `webhook` インタラクションアクションをサーバー経由で代理送信（パブリック SSRF + DNS Pinning 検証を強制） |

---

## 4. レスポンス例とエラーコード早見表

### 書き込み成功レスポンス例（`POST /api/v1/push`）

```json
{
  "ok": true,
  "id": 1024,
  "card_key": "ops-deploy-42",
  "channel": "ops.deploy",
  "kind": "message"
}
```

### 主なエラーコード

| HTTP ステータスコード | 主な原因 | 確認方法 |
| --- | --- | --- |
| `400 Bad Request` | JSON 構文エラー、内容が空、またはアップロード画像の形式が不正 | リクエストボディが UTF-8 の有効な JSON オブジェクトか確認してください |
| `401 Unauthorized` | `POSTER_KEY` が未送信または誤っている | `Authorization: Bearer <POSTER_KEY>` または `X-Poster-Key` を確認してください |
| `403 Forbidden` | サブキーに `channel_scope` が設定されており対象チャンネルが権限外、またはパスワードなし公開モードで書き込み禁止 | サブキーの許可範囲を確認するか管理セッションでログインしてください |
| `413 Payload Too Large` | リクエストボディまたはアップロードメディアが上限超過（画像 1 枚 `<= 5MB`） | 画像を圧縮した上で先に `POST /api/v1/media` でアップロードしてから参照してください |
| `429 Too Many Requests` | トークンバケットによるレート制限に到達 | 高頻度監視は `PATCH /api/v1/cards/<key>` に切り替え、適切にスロットリング・集約してください |
