---
title: コアアーキテクチャとデータモデル
section: アーキテクチャ・セキュリティ
prev_title: プッシュ・HTTP API 全リファレンス
prev_url: ./api-reference.html
next_title: リアルタイム通知・APNs・SSE
next_url: ./realtime.html
---

# コアアーキテクチャとデータモデル

Poster サーバーは **シングルプロセス非同期 ASGI（Uvicorn + Starlette）+ SQLite WAL（ゼロスレッド asyncio SSE）** アーキテクチャを採用しています。Redis や MQ などの重い外部ミドルウェアへの依存は一切なく、常駐メモリ使用量は通常 60MB 未満に収まり、個人および小規模チームによる長期安定セルフホストに特化して設計されています。

---

## 1. サーバーモジュールの階層構成

| コアモジュール | 役割と責務 |
| --- | --- |
| **CLI エントリ層** | 環境変数の読み込み、データベースとバックグラウンドスケジューラの初期化、終了シグナル監視によるグレースフルシャットダウン |
| **HTTP プロトコル・ルーティング層** | ルーティング振り分け、キーおよびセッション認証、トークンバケットによるレート制限、SSE リアルタイム長接続配信 |
| **ビジネスオーケストレーション層** | プッシュの永続化、ライブカード `upsert`/`patch`、遅延・スケジュール配信、メディアライフサイクル削除、マルチメールボックス分離クエリ、非同期プッシュディスパッチ |
| **プロトコル正規化エンジン** | `poster.push.v1` の単一信頼情報源：トップレベルおよびブロックフィールドのクレンジング、エイリアスマッピング、HTML 2 層ホワイトリストサニタイズ、APNs 4KB ペイロード構築 |
| **ストレージ・検索層** | SQLite WAL スレッドコネクションプール、べき等スキーママイグレーション、FTS5 `trigram` 全文検索インデックスの維持 |
| **APNs プッシュクライアント** | ネイティブ HTTP/2 永続接続、ES256 JWT（45 分ごとに自動ローテーション）、ダイナミックアイランド Live Activity プッシュ、および失効トークンの自動クリーンアップ |
| **セキュアアウトバウンドクライアント** | 統合 Webhook 送信プロキシ。パブリック SSRF ブロックおよび DNS Pinning（DNS Rebinding 防御）を内蔵 |

---

## 2. 独立キーによるマルチメールボックス分離機構

Poster は「**1 本の `pst_` キー = 1 つの独立メールボックス**」という設計でネイティブのマルチデバイス／マルチテナント分離を実現しています：

1. **セルフサービス登録**：iOS クライアントがサーバーを初回追加する際、`POST /api/v1/register` により一意の `pst_` キーおよびワンタイムデバイス証明 `device_secret` が自動発行されます。
2. **書き込み分離**：プッシュリクエストはキーを通じて該当する `owner_key_id` に帰属します。異なるメールボックス間では同一の `card_key` が共存でき（DB の一意制約は `UNIQUE(owner_key_id, card_key)`）、互いに干渉しません。
3. **読み取りと SSE の分離**：クライアント読み取り API および `/api/app/stream` は `X-Poster-Key` を付与してリクエストし、サーバーは `owner_key_id` によって厳格にデータをフィルタリングして SSE イベントをピンポイント配信します。通常のデバイスビューから他メールボックスのデータやグローバルシステム設定が漏洩することは決してありません。
4. **管理者グローバルビュー**：`POSTER_ADMIN_PASSWORD` を設定してログインすると管理セッション（`is_admin = true`）を取得でき、すべてのメールボックス、キー、デバイス、システム設定を一括閲覧・管理できます。

---

## 3. SQLite WAL とテーブル構造

データベースは `PRAGMA journal_mode=WAL`（読み書き並行処理が互いにブロックしない）を有効化し、FTS5 `trigram` に基づく全文検索仮想テーブルを構築しています（日本語・中国語などの 3 文字以上の任意部分文字列および英語フレーズの高速検索にネイティブ対応し、タイトル・サマリー・本文・構造化ブロックテキストを横断カバーします）。

| テーブル名 | 主な用途 | 主要フィールドと制約 |
| --- | --- | --- |
| `push_keys` | プッシュキーとメールボックスのマスターテーブル | `id` (PK)、`name`、`token` (UNIQUE)、`channel_scope`、`device_secret_hash`、`last_used_at` |
| `messages` | メッセージとライブカードのマスターテーブル | `id` (PK)、`owner_key_id`、`kind` (`message`/`live_card`)、`card_key`、`channel`、`thread`、`title`、`subtitle`、`summary`、`body`、`blocks_json`、`actions_json`、`history_json`、`images_json`、`level`、`tone`、`is_read`、`starred`、`pinned`、`privacy`、`revision`、`expires_at`、`UNIQUE(owner_key_id, card_key)` |
| `messages_fts` | FTS5 `trigram` 全文検索仮想テーブル | `title, subtitle, summary, body, tags, thread` をインデックス化（`contentless_delete=1` により容量増加を抑制） |
| `channels` | 多階層チャンネルとおやすみ時間テーブル | `id` (PK)、`parent_id`（最大 3 階層）、`name`、`icon`（絵文字または画像 URL、最大 512 文字）、`icon_locked`、`color`、`quiet_start`、`quiet_end`、`retention_days`、`show_in_inbox`、`sort_order` |
| `devices` | プッシュデバイス購読テーブル | `id` (PK)、`owner_key_id`、`channel_type`、`endpoint` (UNIQUE)、`apns_token`、`apns_env`、`bundle_id`、`device_id`、`subscribed_channels`、`muted`、`active` |
| `live_activities` | リモート Live Activity 互換保持テーブル | 後方互換のため保持（デフォルト無効、リレーでの平文通過を防止） |
| `scheduled_pushes` | 定時／遅延配信キュー | `delay` / `schedule_at` を含む配信待ちペイロードを永続保存し、サーバー再起動でも失われない |
| `settings` | システム KV 設定テーブル | システムレベルパラメータおよび `session_epoch` |
| `revoked_tokens` | 失効済みセッショントークンのブラックリスト | 個別ログアウトおよび `revoke-all` を支え、90 日保持後に自動クリーンアップ |

---

## 4. 多階層カテゴリと統計ロールアップ規則

- **最大 3 階層（第 1 → 第 2 → 第 3）**：`channels.parent_id` によってツリー状の親子関係を構築し、4 階層以上のネストおよび循環参照を禁止しています。
- **統計ロールアップとドリルダウン検索**：`GET /api/app/channels` および `bootstrap` が返す親チャンネルの `unread` / `total` / `live_cards` は自身および配下すべてのサブチャンネルの値を自動集約し、同時に直属カウント（`direct_unread` / `direct_total` / `direct_live_cards`）も保持します。親チャンネル指定でのメッセージストリーム照会、スレッド照会、一括既読時は配下の全サブカテゴリが自動的に対象となります。
- **カスケード削除とスコープ別クリア**：チャンネルを削除すると、配下のすべての多階層サブチャンネルおよび所属する全メッセージ・ライブカード・カード履歴が連鎖削除されます。チャンネルクリアは `scope`（`all` / `inbox` / `live_cards`）によるきめ細かな対象指定クリアに対応しています。
- **おやすみ時間帯の継承**：サブチャンネルに個別の `quiet_start` / `quiet_end` が未設定の場合、所属する親チャンネルのおやすみ時間帯を自動的に継承します。

---

## 5. 単一インスタンス境界と SSE 同時接続実測

- **単一プロセス・単一インスタンス設計（`uvicorn --workers 1`）**：SQLite の単一ライターおよびプロセス内 `SSEHub`／レートリミッターのため、複数ワーカーや複数レプリカでの同一 SQLite 共有は非対応です。
- **接続上限と実測値（`tools/bench_sse.py`）**：`SSEHub` のデフォルト上限は `512` 接続（調整可）。2 vCPU Linux / Python 3.12 環境で 500 同時接続時は接続 `0.90s`（RSS 増分 `32.5 MiB`、配信 P99 `74.6ms`）、1,000 同時接続時でもスレッド増分ゼロ（RSS 増分 `53.0 MiB`、5,000 件 `100%` 配信、P99 `152.0ms`）を確認済みです。
- **バックアップと復旧**：SQLite Online Backup API による無停止ホットバックアップに対応し、再接続時は `Last-Event-ID` により `sync_events.seq` から自動補完します。
