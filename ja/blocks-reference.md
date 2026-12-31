---
title: メッセージ仕様と構造化ブロック
section: プロトコル・ブロック仕様
prev_title: プッシュ導入ガイドとコード例
prev_url: ./push-guide.html
next_title: 3階層チャンネルとライブカード
next_url: ./channels-cards.html
---

# メッセージ仕様と構造化ブロック（`poster.push.v1` + Blocks v2）

本文書は、Poster のプッシュコンテンツ仕様 **`poster.push.v1`**（v1.3.0 で後方互換拡張された **Blocks v2 ダッシュボード可視化ブロック**を含む）の完全な技術リファレンスです。メッセージの階層モデル、すべてのトップレベルフィールドとエイリアス、4種類のプッシュレベル、9種類のセマンティックカラー、7種類の基本ブロック＋99種類の Blocks v2/v3/v4 ネイティブ可視化ブロック、`patch_blocks` による部分増分パッチ、3種類のインタラクティブアクション、HTML 二層セキュリティホワイトリスト、および全ブロック混在の完全なサンプルを網羅しています。

---

## 1. プロトコルの信頼できる唯一の情報源（SSOT）とバージョン進化

- **ランタイム自己記述コントラクト**：任意の Poster サーバーに対して `GET /api/v1/schema`（認証不要）を実行すると、サーバーのランタイムと完全に一致する機械可読な JSON コントラクト（ホワイトリスト、上限値、エイリアス、エンドポイント機能を含む）を取得できます。
- **バージョン進化の原則**：`v1` 内では後方互換性のある増分拡張のみが許可されます（任意の新しいフィールドやブロックタイプの追加は可能で、旧クライアントはサイレントに無視します）。ブロックタイプの削除、フィールドの意味の変更、上限の厳格化は破壊的変更にあたり、`v2` へのアップグレードが必要です。

---

## 2. メッセージデータモデルと階層

```text
Poster プッシュ 1件 (kind: message | live_card)
├── トップレベルスカラーフィールド   title / subtitle / summary / body / footer / channel / subchannel / thread / tags / source
├── チャンネルメタデータ             channel_name / channel_icon / channel_color / parent_channel_name / parent_channel_icon / parent_channel_color
├── トップレベルメディアフィールド   image / images / icon / url / copy / auto_copy
├── トップレベル制御フィールド       mode / card_key / card_mode / card_state / level / tone / notify / privacy / pinned / is_archive / ttl / delay / schedule_at / delete
├── blocks[]                         7種類の基本構造化ブロック + 19種類の Blocks v2 ネイティブダッシュボードブロック（指定順で混在配置、最大 128 ブロック）
├── actions[]                        3種類のインタラクティブアクション（blocks と同階層、最大 8 件）
├── history{}                        metrics トレンド履歴のサンプリングポイント（ライブカードの PATCH に合わせて自動蓄積、最大 24 点）
└── meta{}                           標準メタデータ（schema_version、source、sound、call および拡張フィールド、<= 4KB）
```

### よくある誤解の整理
1. **7種類は「コンテンツブロック」であり、「メッセージタイプ」ではありません**：メッセージの `kind` は `message`（通常メッセージ）と `live_card`（ライブカード）の2種類のみです。取り消しはブール値フィールド `delete: true` で制御します。
2. **`kv` は8番目のブロックではありません**：`metrics` の互換エイリアスであり、データベース格納前の正規化処理で `type: "metrics"` に統一されます。
3. **`actions` は `blocks` の中には入りません**：インタラクティブアクションは `blocks` と同階層のトップレベル配列です。テーブルは `markdown` または `html` ブロック（あるいは Blocks v2 の `table` ブロック）で表現します。

すべてのプッシュ入り口（`POST /api/v1/push`、`GET/POST /p/<key>/...`、`PUT/PATCH /api/v1/cards/<key>`、スケジュールキューの再送）は、サーバー側の正規化エンジンによって統一的にサニタイズ・格納されます。

---

## 3. トップレベル標準フィールドと主なエイリアス

| 標準フィールド | 型 | 上限 / 列挙値 | 主なエイリアス | 正規化と動作仕様 |
| --- | --- | --- | --- | --- |
| `mode` | `string` | `new` / `upsert` / `patch` | `update_mode` | デフォルト `new`。`PUT /cards/<key>` は `upsert` 固定 |
| `kind` | `string` | `message` / `live_card` | — | `upsert` / `patch` のデフォルトは `live_card`（未読数に加算せず、デフォルトでサイレント） |
| `card_key` | `string` | `<= 80` 安全な slug | `id`, `collapse_key`, `collapseKey` | 同一受信箱・同一 `card_key` をその場で更新し、`revision` をインクリメント |
| `card_mode` | `string` | `persistent` / `process` | `cardMode` | デフォルト `persistent`（常駐監視）。`process` は進捗カードで、100% 到達または `ends_at` 到来で自動的に `completed` へ遷移 |
| `card_state` | `string` | `live` / `paused` / `completed` / `failed` | `cardState` | カード状態。`stale_after` を超過すると自動的に `stale` へ派生。`PATCH` で `live` に戻すと自動的に表示復帰 |
| `state_label` | `string` | `<= 24` 単一行 | `stateLabel` | 任意のカスタム状態ラベル（例：`取引終了`、`配達完了`、`デプロイ成功`） |
| `stale_after` | `int` | 秒（デフォルト `0`） | `staleAfter` | 指定秒数を超えて更新がない場合、クライアント側で自動的に「期限切れ（Stale）」バッジを表示 |
| `ends_at` / `ends_in` | `float` / ISO-8601 / `int` | Unix 秒 / 相対秒数 | `endsAt`, `end_at`, `endsIn` | 進捗カードの終了予定時刻。時刻到来で自動的に終了とみなされ、自動非表示をトリガー |
| `hide_after` | `int` | 秒（`>=0`、`-1` で自動非表示しない） | `hideAfter` | 進捗カード終了後の自動非表示遅延。デフォルト `0`（終了後直ちに「終了済み」折りたたみセクションへ収納） |
| `channel` | `string` | `<= 48`（`親/子` 形式対応） | `group` | デフォルト `default`。初回出現時にチャンネル自動作成。`ops/prod` は親子階層を自動解析 |
| `subchannel` | `string` | `<= 48` | `sub_channel`, `subcategory`, `sub_category` | `channel` と組み合わせてサブカテゴリを指定（`channel: "親/子"` と等価） |
| `channel_name` / `channel_color` | `string` | 名称 `<= 48` / セマンティックカラー | `channelName`, `channelColor` | チャンネル自動作成時や未設定時に表示名とセマンティックカラーを補完 |
| `channel_icon` / `channel_icon_force` | `string` / `bool` | Emoji `<= 16` または安全な画像 URL `<= 512` | `channelIcon`, `channelIconForce` | プッシュ時に対象カテゴリのアイコンを設定・更新。ロック済みアイコンはデフォルトで上書きせず、`force: true` で強制上書き可能 |
| `parent_channel_name` / `parent_channel_icon` / `parent_channel_color` | `string` | 同上 | `parentChannelName`, `parentChannelIcon`, `parentChannelColor` | 自動作成される親チャンネルの表示名・アイコン・テーマカラーを指定 |
| `thread` | `string` | `<= 120` 単一行 | `topic` | 先頭の `#` を自動除去し、トピック集約や通知スレッドのグループ化に使用 |
| `tags` | `string[]` | 最大 16 個 × 32 文字 | カンマ区切り文字列に対応 | 先頭 `#` の除去、空白トリミング、順序保持の重複排除を自動実行 |
| `title` | `string` | `<= 300` 単一行 | — | 省略され、かつ `body` の1行目が `# タイトル` の場合は自動抽出。ロック画面で省略時はチャンネル名へフォールバック |
| `subtitle` | `string` | `<= 300` 単一行 | — | ロック画面では自動的に `サブタイトル\n要約` の2行プレビューとして構成 |
| `summary` | `string` | `<= 280` 単一行 | — | 省略時は `body → metrics → bilingual → markdown → progress → timeline → [画像]` の順で自動生成（`<= 140` 文字） |
| `body` | `string` | `<= 200,000` 複数行 | `content`, `markdown`（文字列の場合） | Markdown としてレンダリング。改行を `\n` に統一し C0 制御文字を除去 |
| `footer` | `string` | `<= 240` 単一行 | — | 詳細画面の最下部に表示される注釈テキスト |
| `level` | `string` | 4種類（§4 参照） | §4 エイリアス表を参照 | `silent=1` の場合は強制的に `passive` |
| `tone` | `string` | 9種類のセマンティックカラー（§4 参照） | `color` | 不正な値はサイレントに `accent` へフォールバック |
| `notify` | `bool` | デフォルトは `kind` に依存 | — | `message` はデフォルト `true`、ライブカードの `patch` はデフォルト `false`（サイレント更新）。`true` を渡すと通知バナーを表示 |
| `image` / `images` | `string` / `string[]` | 最大 16 枚 | `blocks[type=gallery]` | `http(s)` と `/media/<hash>.<ext>` のみ許可し、フィールド間で重複排除。1枚目は自動的にカードサムネイルおよびロック画面メイン画像になる |
| `icon` | `string` | URL / Emoji | — | パブリック HTTPS 画像または `/media/...` に対応。iOS NSE が連絡先風の送信元アバターを自動生成 |
| `url` | `string` | `http(s)` | — | 通知タップ時の遷移先リンク |
| `copy` / `auto_copy` | `string` / `bool` | `<= 2,000` 文字 | `copy_text`, `autoCopy` | 一覧・詳細画面にワンタップコピーカプセルを表示（コピー後の自動既読化とクリップボードのタイマー消去に対応）。iOS 側では無断でクリップボードを上書きせず、ユーザーの明示操作でコピーを実行 |
| `privacy` | `bool` | デフォルト `false` | — | `true` の場合、ロック画面を「プライベートメッセージ」にマスクし、NSE によるオリジン取得・ロック画面添付を無効化、ウィジェット／Dynamic Island／Spotlight へ非表示化。クライアント側の「プライベートメッセージのローカルキャッシュ禁止」にも対応 |
| `pinned` | `bool` | デフォルト `false` | — | ピン留め表示。iOS ホーム画面ウィジェットは `kind == live_card && !privacy && surface.enabled != false` を満たす上位 12 件のアクティブ／ピン留めライブカードを優先表示 |
| `surface` | `object` | 任意 | — | Surface v2 投影ヒント（`enabled` / `live_activity` / `template` / `block_id` / `icon` / `compact_trailing` / `stale_after` / `dismiss_after`）。ウィジェット、ライブアクティビティ、Dynamic Island を駆動。詳細は[リアルタイム通知・Surface 仕様](./realtime.html)を参照 |
| `is_archive` | `bool` | デフォルト `true` | `isArchive` | `false` に設定するとリアルタイムプッシュのみ配信し、履歴データベースへ保存しない |
| `ttl` | `int` | 秒 | `ttl_seconds` | 有効期間（TTL）。期限到来後にサーバー側で自動クリーンアップ |
| `delay` / `schedule_at` | `int` / タイムスタンプ | 秒 | `scheduleAt` | 永続化された遅延／予約配信（サーバー再起動時も消失しない） |
| `delete` | `bool` | デフォルト `false` | — | `true` を渡すと対応する `card_key` / `id` のメッセージを取り消し、サイレント取り消しプッシュを配信 |
| `devices` | `string[]` | — | `device_keys` | 任意の配信先デバイス限定指定 |
| `source` / `meta` | `string` / `object` | `<= 4KB` | `sender`, `sound`, `call` | 標準メタデータへ書き込み（`sound` は APNs カスタム通知音に使用） |

### トップレベル制御の実用サンプル

#### サンプル A：認証コード（プライバシーマスク + コピー支援 + 5分で自動削除）

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "security",
    "title": "ログイン認証コード",
    "subtitle": "本番踏み台サーバー",
    "body": "ワンタイム認証コードは **839201** です。5分間有効ですので他人に共有しないでください。",
    "level": "timeSensitive",
    "copy": "839201",
    "auto_copy": true,
    "privacy": true,
    "ttl": 300
  }'
```

#### サンプル B：遅延予約配信と途中取り消し

```bash
# 10分後（600秒後）に定時配信。取り消しやすいよう card_key を指定
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "card_key": "meeting-1500",
    "channel": "calendar",
    "title": "アーキテクチャレビュー会議リマインダー",
    "body": "15:00 開始です。事前にデモ資料をご準備ください。",
    "delay": 600
  }'

# 送信済みメッセージの取り消し（ロック画面バナーも同期消去）
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{"card_key": "meeting-1500", "delete": true}'
```

---

## 4. 4種類のプッシュ通知レベルと9種類のセマンティックカラー

### 4.1 4種類のプッシュレベル（`level`）

| レベル (`level`) | 意味 | 対応エイリアス | APNs `interruption-level` / 優先度 / `relevance-score` | 実際の挙動とおやすみモード（Quiet Hours）ルール |
| --- | --- | --- | --- | --- |
| **`passive`** | サイレント収納 | `silent`、`low` | `passive` / `5` / `0.1` | 通知音・バナー・画面点灯なし。**デフォルトでは App / Dock の赤い未読バッジに加算されません**。受信箱では上部の保留更新カプセル経由で遅延反映され、高頻度の SNS / RSS フィードに強く推奨されます |
| **`active`** *(デフォルト)* | 通常プッシュ | `normal`、`info` | `active` / `10` / `0.5` | 通常の通知表示。チャンネルが**おやすみモード時間帯**の場合、バックエンドで自動的に `passive` へダウングレードされます |
| **`timeSensitive`** | 即時性・高優先 | `timesensitive`、`time_sensitive`、`time-sensitive`、`high`、`warning`、`urgent` | `time-sensitive` / `10` / `0.9` | 集中モードやおやすみモードを貫通して通知。受信箱に「高優先」バッジを表示 |
| **`critical`** | 緊急アラート | `emergency`、`fatal` | `critical`（権限あり時は最大音量）、未取得時は `time-sensitive` へ降格 / `10` / `1.0` | マナーモード・おやすみモードを貫通。受信箱に「緊急」バッジを表示 |

### 4.2 9種類の標準セマンティックカラー（`tone`）

`accent`（アクセントブルー、デフォルト）、`success`（成功グリーン）、`warning`（警告オレンジ）、`danger`（危険レッド）、`indigo`（インディゴ）、`purple`（パープル）、`teal`（ティール）、`pink`（ピンク）、`neutral`（ニュートラルグレー）。すべてのクライアントでライト・ダーク・高コントラストモードに自動適応し、不正な値が渡された場合はサイレントに `accent` へフォールバックします。

---

## 5. 7種類の標準構造化コンテンツブロック（`blocks`）詳細仕様

`blocks` は渡された順序を保持します。空のブロックや未知の `type` はデータベース格納前にサイレントに破棄されます。

### 5.1 `metrics` メトリクスカード

- **用途**：主要 KPI、価格、監視メトリクスおよびその推移を表示します。
- **必須**：`items`（エイリアス `data`）。ブロックタイプのエイリアスとして `type: "kv"` も使用可能です。
- **3種類の入力形式に対応**：
  1. 標準オブジェクト配列：`[{"key": "95", "label": "95#ガソリン", "value": "7.94", "unit": "元", "delta": "+0.09", "tone": "danger"}]`
  2. 簡易 Key-Value 辞書：`{"95": "7.94", "92": "7.45"}`
  3. ネストオブジェクト辞書：`{"95": {"label": "95#ガソリン", "value": "7.94", "unit": "元", "delta": "+0.09", "tone": "danger"}}`
- **上限**：最大 **24** 項目。`key` ≤ 48、`label` ≤ 64、`value` ≤ 120、`unit` ≤ 24、`delta` ≤ 32 文字。
- **トレンド折れ線グラフ**：トップレベルの `history[key]`（2点以上のサンプリングポイント）と組み合わせることで、iOS 側で Swift Charts による折れ線グラフを描画します。ライブカードの `PATCH` では `key` 単位でディープマージされ、変化した項目がアニメーションでハイライトされます。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "monitor",
    "title": "ゲートウェイリアルタイム性能指標",
    "blocks": [
      {
        "type": "metrics",
        "items": [
          {"key": "qps", "label": "ピーク QPS", "value": "12,480", "unit": "req/s", "delta": "+8%", "tone": "success"},
          {"key": "p99", "label": "P99 レイテンシ", "value": "42", "unit": "ms", "delta": "-5ms", "tone": "accent"}
        ]
      }
    ],
    "history": {
      "qps": [10200, 11050, 11800, 12480],
      "p99": [56, 51, 47, 42]
    }
  }'
```

### 5.2 `progress` プログレスバー

- **用途**：デプロイ、ダウンロード、同期、バッチ処理タスクのリアルタイム完了率を表示します。
- **必須**：`percent`（エイリアス `value`）。トップレベル省略記法として数値の直接指定（例：`"progress": 75`）にも対応します。
- **任意**：`label`（≤ 80 文字）、`status`（≤ 48 文字）、`tone`。
- **特性**：`percent` は自動的に `0~100` にクランプされます（ブール値は不正値として破棄）。**Surface v2 Tier 1 ネイティブ出力ブロック**に属し、iOS ホーム画面ウィジェット、ライブアクティビティ、Dynamic Island へ直接投影されます（`countdown`、`hero_kpi`、`metrics` など全 18 種類の Tier 1〜3 ブロックが統一投影に対応。詳細は [Surface v2 仕様](./realtime.html) を参照）。

```bash
curl -X PUT "https://poster.example.com/api/v1/cards/docker-sync-01" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "ops",
    "title": "イメージ同期タスク",
    "pinned": true,
    "summary": "registry.example.com/app:v2.4.0 を同期中",
    "blocks": [
      {"type": "progress", "label": "レイヤー取得", "percent": 75, "status": "3/4 レイヤー完了", "tone": "accent"}
    ]
  }'
```

### 5.3 `bilingual` 対訳表示

- **用途**：外国語の SNS 投稿、ニュース、論文要約の翻訳＋原文対照表示。
- **必須**：`translation`（エイリアス `zh`、`target`）と `original`（エイリアス `en`、`source`）の**少なくとも一方が非空**であること。
- **任意**：`lang`（言語コード、≤ 16 文字、例：`"en"` / `"ja"`）。
- **上限**：訳文・原文とも各 ≤ 100,000 文字。両方が空の場合はブロック全体が破棄されます。iOS クライアントではデフォルト表示モードの切り替え（対訳 / 翻訳のみ / 原文のみ）に対応しています。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "rss/ai",
    "title": "新バージョンの推論レイテンシが 30% 低減",
    "subtitle": "技術ニュース",
    "blocks": [
      {
        "type": "bilingual",
        "translation": "新バージョンが全ユーザー向けにリリースされ、推論レイテンシが 30% 低減し、長文脈でのツール呼び出しが強化されました。",
        "original": "The new release is now live for all users with 30% lower latency and improved long-context tool use.",
        "lang": "en"
      }
    ],
    "url": "https://example.com/post/123"
  }'
```

### 5.4 `timeline` タイムライン

- **用途**：イベントストリーム、リリース工程、障害対応履歴の可視化。
- **必須**：`items`（配列、最大 **30** 件）。
- **各項目フィールド**：`time`（≤ 32 文字。`> 1e9` の数値タイムスタンプは自動的に `HH:MM:SS` へフォーマット）、`title`（≤ 120 文字）、`text`（≤ 1,000 文字、エイリアス `message`/`desc`）、`tone`。
- **増分先頭挿入**：ライブカードではトップレベル `timeline_append` により先頭への増分**前挿入**が可能で、30件を超えると古い履歴から自動トリミングされます。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "release",
    "title": "決済サービス障害訓練ログ",
    "blocks": [
      {
        "type": "timeline",
        "items": [
          {"time": 1732953600, "title": "トラフィックを主系へ切り戻し", "text": "エラー率 0.00% に回復", "tone": "success"},
          {"time": "16:28:12", "title": "サーキットブレーカー発動", "text": "予備クラスタへ自動フェイルオーバー", "tone": "warning"},
          {"time": "16:25:00", "title": "遅延障害インジェクション", "text": "DB RTT +500ms を模擬", "tone": "neutral"}
        ]
      }
    ]
  }'
```

### 5.5 `markdown` リッチテキストブロック

- **用途**：任意の位置に複数のリッチテキスト段落を配置します（位置固定のトップレベル `body` とは異なり、`markdown` ブロックは複数回出現させて他のブロックと交互に配置できます）。
- **必須**：`text`（エイリアス `markdown`、`content`、≤ 200,000 文字）。
- **対応記法**：H1–H3 見出し、太字・斜体・打ち消し線、GFM テーブル、水平線、タスクリスト `- [x]`、コードブロック、`![キャプション](url)`。
- **注意**：トップレベル省略記法はなく、`blocks` 配列内に配置する必要があります。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "ops",
    "title": "日次点検レポート",
    "blocks": [
      {
        "type": "markdown",
        "text": "### コアサービス状態\n| サービス | ノード数 | 状態 |\n| --- | --- | --- |\n| API ゲートウェイ | 6 | 正常 |\n| SQLite WAL | 1 | 正常 |\n\n### チェック項目\n- [x] 証明書有効期限 > 30日\n- [x] ディスク使用率 < 70%"
      }
    ]
  }'
```

### 5.6 `gallery` マルチ画像ギャラリー

- **用途**：本文の任意の位置に複数画像のギャラリーを挿入し、レイアウトを指定します。
- **必須**：`items` / `images` / `urls` のいずれか（配列またはカンマ区切り文字列に対応）。
- **任意**：`layout` = `grid`（2列グリッド、デフォルト）/ `hero`（1枚目大画像＋残りスタック）/ `stack`（縦方向に順次配置しキャプション表示）。
- **各項目フィールド**：`url`（エイリアス `src`）、`caption`（エイリアス `alt`、≤ 160 文字）。
- **上限とポリシー**：最大 **16** 枚。`http(s)` と `/media/<sha256>.<ext>` のみ許可し、自動重複排除。タップで全画面ライトボックスが開きオフラインキャッシュされます。トップレベル省略記法はなく、`PATCH` 更新時は `blocks` 全体を渡す必要があります。

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "camera",
    "title": "防犯カメラキャプチャ（3枚）",
    "blocks": [
      {
        "type": "gallery",
        "layout": "stack",
        "items": [
          {"url": "/media/0a1b2c3d.jpg", "caption": "玄関カメラ · 18:02:11"},
          {"url": "/media/4e5f6a7b.jpg", "caption": "中庭カメラ · 18:02:14"}
        ]
      }
    ]
  }'
```

### 5.7 `html` 安全な HTML レイアウトブロック

- **用途**：カスタムレイアウトの日報、請求カード、複雑なテーブルのレンダリング。
- **必須**：`html`（エイリアス `content`、≤ 200,000 文字）。
- **任意**：`mode` = `inline`（デフォルト）/ `sandbox`。
- **トップレベル省略記法**：トップレベル `html`、または `format: "html"` + `body` に対応し、`html_mode` でモードを指定できます。

#### 二層セキュリティホワイトリスト詳細

| セキュリティ項目 | 具体的なポリシー |
| --- | --- |
| **`inline` 許可タグ** | 61種類の安全なセマンティック・レイアウトタグ：`section`、`div`、`h1-h6`、`p`、`span`、`strong`、`em`、`a`、`img`、`table/thead/tbody/tr/th/td`、`ul/ol/li`、`code/pre`、`blockquote`、`details/summary` など |
| **中身ごと完全除去するタグ** | `script`、`noscript`、`iframe`、`object`、`embed`、`applet`、`svg`、`math`、`template`、`textarea`、`title`、`head` |
| **`sandbox` で追加禁止するタグ** | `form`、`input`、`button`、`select`、`base`、`meta`、`link` などのインタラクティブ／乗っ取り系タグ |
| **安全なインライン CSS** | Flex/Grid、余白、枠線、角丸、文字サイズ、色を許可。`url(`、`expression(`、`javascript:`、`vbscript:`、`@import`、`behavior:` をブロック |
| **`sandbox` クリックジャッキング対策** | `position`、`inset`、`z-index`、`opacity`、`pointer-events`、`top/left/right/bottom`、`transform`、`filter`、`mask` を追加で除去 |
| **リンクと画像のポリシー** | `rel="noopener noreferrer"` を強制付与。`sandbox` 内の `<a href>` と `<img src>` はパブリック HTTPS のみ許可。iOS 側では JS 無効の `WKWebView` で統一レンダリングし、ライト／ダークモードに自動適応 |

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" -H "Content-Type: application/json" \
  -d '{
    "channel": "billing",
    "title": "月次クラウドリソース請求書",
    "blocks": [
      {
        "type": "html",
        "mode": "inline",
        "html": "<section style=\"display:grid;gap:8px;padding:12px;border-radius:12px\"><h3>月次サマリー</h3><p>今月の合計利用額は <strong>¥328.50</strong>（前月比 12% 減）です。</p></section>"
      }
    ]
  }'
```

---

## 6. トップレベル省略記法と `PATCH` / `lite=1` の機能境界

`POST /api/v1/push` および `PUT / PATCH /api/v1/cards/<key>` は 5つのトップレベル省略記法をサポートし、正規化時に自動的に `blocks` へ統合されます：
- `metrics`：既存の `metrics` ブロックがあれば `key` ごとにマージし、なければ `blocks` の先頭に挿入。
- `progress`：既存の `progress` ブロックを置換（位置を保持）し、なければ末尾に追加。
- `bilingual`：重複排除後に末尾へ追加。
- `timeline`：既存の `timeline` ブロックを置換し、なければ末尾に追加。
- `html`（または `format="html"` + `body`）：`html` ブロックを末尾に追加。

### 5.8 Blocks v2：19種類の汎用ネイティブダッシュボード可視化ブロック（v1.3.0+）

サーバー・運用監視、AI API クォータ、金融相場、スマートホーム、Uptime 巡回、個人統計などの汎用ユースケース向けに、Poster は `poster.push.v1` 配下で後方互換性を保ちつつ **19種類の純ネイティブ可視化ブロック** を拡張しました（iOS 側では純 SwiftUI `Canvas` / `Path` で描画され、WebView のオーバーヘッドはゼロです。旧バージョンのクライアントは安全に無視しクラッシュしません）。

#### 共通オプションメタデータ（すべての v2 ブロックに適用）

| フィールド | 型 | デフォルト値 | 説明 |
| --- | --- | --- | --- |
| `id` | `string` (≤48) | — | カード内の一意識別子。`PATCH /api/v1/cards/<key>` の `patch_blocks` によるピンポイント増分更新に使用 |
| `display` | `"both" \| "list" \| "detail"` | `"both"` | ライブカード一覧に表示するか、詳細ドロワーを開いたときのみ表示するかを制御 |
| `surface` | `"card" \| "plain"` | `"card"` | 角丸のネストされたサブカード背景（Nested Surface）を適用するかどうか |

#### 19種類の Blocks v2 ブロック別仕様クイックリファレンス

| カテゴリ | `type` | 主要フィールド | 上限と特徴 |
| --- | --- | --- | --- |
| **レイアウト骨格** | `section` | `title`（必須）、`subtitle?`、`icon?`（SF Symbol/Emoji）、`tone?`、`badge?`、`collapsible?` | カラーアイコン付きセクション見出し |
| **レイアウト骨格** | `row` | `items`（固定 2 個の子ブロック）、`ratio?: [w1, w2]` | Bento 2カラム比率混在レイアウト（`row` のネスト不可、大文字サイズ時は自動折り返し） |
| **レイアウト骨格** | `callout` | `text`（必須）、`title?`、`icon?`、`tone?` | セマンティック強調ヒント／アラートバー（`text` ≤ 500 文字） |
| **レイアウト骨格** | `divider` | `label?`（≤32） | 薄い区切り線または中央ラベル付き区切り線 |
| **ゲージ・数値** | `hero_kpi` | `label`、`value`、`unit?`、`delta?`、`delta_tone?`、`badge?`、`sparkline?`（≤60 点）、`caption?` | 大型フォーカス主指標＋増減カプセル＋右側ミニ折れ線 |
| **ゲージ・数値** | `stat_grid` | `columns?: 2\|3\|4`、`items: [{label, value, unit?, sub?, tone?}]` | 最大 16 項目、左側にカラー縦線を備えた高密度グリッド |
| **ゲージ・数値** | `rings` | `style: "single"\|"segmented"\|"concentric"`、`rings: [{label, value, max, tone}]`、`center_text?`、`center_sub?`、`stats?` | 1〜4 リング。単一リング、多色セグメントリング、Apple Watch 風同心リングおよび左側明細に対応 |
| **ゲージ・数値** | `gauge` | `value`、`min?`、`max`、`label?`、`display_value?`、`unit?`、`tone?`、`zones?: [{to, tone}]` | 210° 半円目盛りゲージ、最大 5 区間のカラーゾーン |
| **ゲージ・数値** | `bar_stack` | `segments: [{label, value, display?, tone}]`、`title?`、`total_label?`、`show_legend?` | 1〜8 セグメントの単一行多色積み上げ割合バー |
| **チャート・推移** | `chart` | `kind: "line"\|"area"\|"bar"\|"step"`、`series: [{key, label, tone, values?, metric_key?, latest?}]`、`unit?`、`y_min?`、`y_max?`、`height?`(60~220)、`show_grid?`、`x_labels?`、`footer_stats?` | 1〜4 系列、各系列 ≤ 120 点。`patch_blocks` によるスライディングウィンドウ追記に対応 |
| **チャート・推移** | `donut` | `items: [{label, value, display?, tone}]`、`title?`、`center_text?`、`center_sub?` | 1〜8 項目のカテゴリ別ドーナツグラフ＋右側凡例 |
| **チャート・推移** | `heatmap` | `levels: number[]`（各マス `0..4`）、`columns?`(4~24)、`tone?`、`title?`、`legend_min?`、`legend_max?` | 最大 168 マス、GitHub スタイルの強度ヒートマップマトリックス |
| **リスト・状態** | `table` | `columns: [{label, align?}]`、`rows: [[cell]]`（cell は文字列または `{text, tone?, mono?, badge?, dot?, percent?}` に対応） | 2〜6 列、≤ 25 行（一覧画面では先頭 4 行をコンパクト表示） |
| **リスト・状態** | `status_strip` | `points: ("ok"\|"warn"\|"down"\|"empty")[]`、`title?`、`uptime?`、`latency?`、`tone?`、`start_label?`、`end_label?` | 最大 60 マスの Uptime ハートビートステータスバー。`patch_blocks` での追記に対応 |
| **リスト・状態** | `node_grid` | `columns?: 2\|3\|4`、`items: [{name, status: "ok"\|"warn"\|"down"\|"idle", value?, sub?}]` | 最大 24 ノードのマルチノード状態グリッド |
| **リスト・状態** | `rank_bars` | `items: [{label, value, max?, display?, tone}]`、`title?` | 最大 12 項目、水平割合バー付きランキングリスト |
| **ランタイム** | `steps` | `direction?: "horizontal"\|"vertical"`、`items: [{label, status: "done"\|"active"\|"failed"\|"pending", detail?}]` | 最大 8 ステップのフェーズパイプライン |
| **ランタイム** | `log_tail` | `lines: [{ts?, level?: "info"\|"warn"\|"error"\|"debug", text}]`、`title?`、`max_lines?`(3~12) | 最大 30 行のダーク背景・等幅フォントターミナルログビュー。`patch_blocks` によるログ追記に対応 |
| **ランタイム** | `countdown` | `label`、`target_ts`（Unix 秒または ISO-8601）、`mode: "countdown"\|"elapsed"`、`tone?`、`finished_text?` | クライアント側で毎秒自走するカウントダウン／経過時間タイマー（通信トラフィックゼロ） |

---

| エンドポイント | `blocks` フルサポート | トップレベル省略記法 | 境界仕様 |
| --- | --- | --- | --- |
| `POST /api/v1/push` | 106種類（基本 7 + v2 21 + v3 16 + v4 62） | 5種類 | `gallery` / `markdown` およびすべての v2/v3/v4 ブロックは `blocks` 内に配置 |
| `PUT /api/v1/cards/<key>` | 106種類（基本 7 + v2 21 + v3 16 + v4 62） | 5種類 | `mode=upsert` 固定でカード全体を上書き |
| `PATCH /api/v1/cards/<key>` | 指定時は全体置換 + **`patch_blocks` による `id` 指定の部分パッチ** | 5種類 + `timeline_append` | `chart.append` / `log_tail.append_lines` / `status_strip.append_point` / その場置換 / `remove: true`（`row` 子ブロック含む）に対応 |
| `GET /api/app/messages?lite=1` | `metrics`（先頭 3 項目）+ `progress` + 最大 2 個の軽量 v2 プレビューブロック | — | 残りのブロックと `display:"detail"` は `truncated=true` が付与され、詳細表示時に `GET /api/app/messages/<id>` で全量取得 |

---

## 7. 3種類の標準インタラクティブアクション（`actions`、最大 8 件）

| `type` | 必須 | 任意 | エイリアス / デフォルト値 | URL とセキュリティポリシー |
| --- | --- | --- | --- | --- |
| `open_url` | `label`、`url` | `tone` | `type:"url"`、`url→value`。`type` 省略時は `open_url` 扱い。`tone` デフォルト `neutral` | `http(s)`（iOS 外部ブラウザ起動は HTTPS のみ許可） |
| `copy` | `label`、`value` | `tone` | `value→text`。`value` ≤ 4,000 文字 | タップでクリップボードへワンタッチコピー |
| `webhook` | `label`、`url` | `method`、`tone` | `url→value`。`method` ∈ `GET`/`POST`（デフォルト `POST`） | **パブリック `http(s)` のみ**。サーバー側で代理送信し、SSRF + DNS Pinning 検証を強制適用 |

```json
"actions": [
  {"type": "open_url", "label": "監視ダッシュボードを開く ↗", "url": "https://grafana.example.com", "tone": "accent"},
  {"type": "copy", "label": "リリース番号をコピー", "value": "REL-20261214", "tone": "neutral"},
  {"type": "webhook", "label": "ロールアウト承認", "url": "https://ci.example.com/api/promote", "method": "POST", "tone": "success"}
]
```

---

## 8. 正規化サニタイズルールと7ブロック全量混在サンプル

### 8.1 不正入力のサイレント正規化

```json
// リクエスト入力
{"blocks": [
  {"type": "kv", "data": {"95": "7.94"}},
  {"type": "progress", "value": 180},
  {"type": "bilingual"},
  {"type": "unknown_block", "text": "ignored"}
]}

// バックエンドで正規化され格納される blocks
[
  {"type": "metrics", "items": [{"key": "95", "label": "95", "value": "7.94", "unit": "", "delta": "", "tone": "accent"}]},
  {"type": "progress", "label": "", "percent": 100, "tone": "accent"}
]
```

### 8.2 7ブロック全量混在の完全サンプル

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Idempotency-Key: release-v2.4.0-daily" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/release",
    "parent_channel_name": "運用監視",
    "channel_name": "カナリアリリース",
    "thread": "リリース日報",
    "title": "v2.4.0 カナリアリリース日報",
    "subtitle": "本番クラスタ us-east-1",
    "level": "timeSensitive",
    "tone": "accent",
    "tags": ["リリース", "カナリア"],
    "copy": "v2.4.0-build.18",
    "blocks": [
      {"type": "markdown", "text": "### 本日の概要\nすべてのコアノードのヘルスチェックに合格しました。詳細は以下の指標をご確認ください。"},
      {"type": "metrics", "items": [
        {"key": "qps", "label": "ピーク QPS", "value": "12,480", "unit": "req/s", "delta": "+8%", "tone": "success"},
        {"key": "err", "label": "エラー率", "value": "0.02", "unit": "%", "delta": "-0.01%", "tone": "success"}
      ]},
      {"type": "progress", "label": "カナリア進捗", "percent": 75, "status": "3/4 バッチ", "tone": "accent"},
      {"type": "timeline", "items": [
        {"time": "16:30:00", "title": "第 3 バッチ展開", "text": "75% トラフィック切り替え完了", "tone": "success"}
      ]},
      {"type": "bilingual", "translation": "カナリア検証に合格しました。100% ロールアウトの準備が完了しています。", "original": "Canary verified, ready for 100% rollout.", "lang": "en"},
      {"type": "gallery", "layout": "hero", "items": [
        {"url": "https://example.com/dashboard.png", "caption": "リアルタイム監視ダッシュボード"}
      ]},
      {"type": "html", "mode": "inline", "html": "<section style=\"display:grid;gap:8px\"><h4>リリース結論</h4><p>すべての SLO 指標がベースラインを上回っています。</p></section>"}
    ],
    "actions": [
      {"type": "open_url", "label": "ダッシュボードを見る ↗", "url": "https://grafana.example.com", "tone": "accent"},
      {"type": "copy", "label": "バージョン番号をコピー", "value": "v2.4.0-build.18"},
      {"type": "webhook", "label": "全面リリースを承認", "url": "https://ci.example.com/promote", "method": "POST", "tone": "success"}
    ]
  }'
```

---

## 8. 自由キャンバス `card_layout`・株式ローソク足・Blocks v3 / v4（v1.8–v1.10、全 106 種）

`v1.8.0`〜`v1.10.0` により、Poster は **全 106 種類のクロス業界ネイティブ Block**（`max_blocks: 128`）に対応しました：
- **自由キャンバス `card_layout`**：`mode: "free"`、`header: "hidden"`（任意の Block をカスタムヘッダー化）、`span: "full"`、`stack` 縦コンテナ、ブロック別 `full_preview` / `height`。
- **株式ローソク足 `candlestick`（`kline`/`ohlc`）**：ドラッグ操作のクロスヘア価格確認、ピンチズーム、`MA/EMA/BOLL/VWAP`、`volume/macd/rsi`、米国/中国カラー切替、リアルタイム Tick パッチ対応。
- **Blocks v3（16 種）**：`ticker_strip`、`order_book`、`allocation`、`radar`、`spark_list`、`waterfall`、`bullet`、`checklist`、`diff`、`code`、`kv_grid`、`weather`、`flight`、`calendar_grid`、`link_card`、`badges`。
- **Blocks v4（11 業界 62 種）**：金融(7)・AI/MLOps(6)・運用/DevOps(7)・高度可視化(7)・EC/物流(5)・IoT/EV(6)・ヘルスケア(5)・スポーツ/メディア(5)・移動/QRチケット(4)・業務/教育(6)・OTP/ファイル/バナー(4)。

### ライブカード一覧プレビューの厳格サイズ・ブロック数規定（サーバー＆iOS 強制）

- **カード本文の最大高さ**：標準モード デフォルト **`220pt`**（上限 **`280pt`**）、自由キャンバス デフォルト **`320pt`**（上限 **`360pt`**）。`card_layout.max_height`（`120..360`）で指定可能。超過分は下部フェードアウトで自然に切り詰め、タップで詳細画面を開きます。
- **一覧表示ブロック数上限**：標準モード最大 **`2` ブロック**、自由キャンバス最大 **`3` ブロック**（`card_layout.max_preview_blocks: 1..3`）。補足・明細ブロックは `"display": "detail"` を指定してください。
- **個別コンポーネント上限**：`candlestick` 主チャート最大 **`190pt`**（一覧ではツールバーと統計グリッドを自動非表示、詳細で全機能開放）、`chart` 最大 **`200pt`**、表/ログ/リスト系は先頭 4〜5 行のみ表示。
