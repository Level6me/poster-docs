---
title: 3階層チャンネルとライブカード
section: プロトコル・ブロック仕様
prev_title: メッセージ仕様と構造化ブロック
prev_url: ./blocks-reference.html
next_title: プッシュ・HTTP API 全リファレンス
next_url: ./api-reference.html
---

# 3階層チャンネルとライブカード

Poster は、**3 階層の親子チャンネルディレクトリによる自動分類**と、**その場でサイレント更新できるライブデータカード（Live Cards）**をネイティブサポートしています。多数のプロジェクト通知を業務ドメインごとに整理し、高頻度に変化するステータスボードを iOS ダイナミックアイランドと連動させるのに最適です。

---

## 1. 3 階層チャンネル構造と自動分類

Poster のチャンネルテーブルは `parent_id` によって最大 **3 階層（第 1 カテゴリ → 第 2 カテゴリ → 第 3 カテゴリ）**を管理し、初回プッシュ受信時に未存在のチャンネルを自動作成します。

### 1.1 2 通りの宣言方法

#### 方法 1：スラッシュ区切りパス表記（推奨）
`channel` 内で `/` を使って親子チャンネルを区切り、同時に親子の表示名・アイコン・セマンティックカラーを渡します：

```bash
curl -X POST "https://poster.example.com/api/v1/push" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/prod",
    "parent_channel_name": "運用監視",
    "parent_channel_icon": "🛠️",
    "parent_channel_color": "indigo",
    "channel_name": "本番クラスター",
    "channel_icon": "https://cdn.example.com/icons/k8s.png",
    "channel_color": "danger",
    "title": "ノードメモリ警告",
    "body": "node-03 のメモリ使用率が 92% に達しました。至急確認してください。",
    "level": "timeSensitive"
  }'
```

#### 方法 2：独立した `subchannel` フィールド（極短 URL にも対応）

```bash
curl -G "https://poster.example.com/p/pst_your_push_key/CIビルド完了/mainブランチのテストに合格" \
  --data-urlencode "channel=dev" \
  --data-urlencode "subchannel=ci" \
  --data-urlencode "channel_icon=🚀"
```

### 1.2 チャンネル階層の集約とアイコン保護ルール

1. **自動統計ロールアップ**：チャンネル一覧の照会時、親チャンネルの `unread`、`total`、`live_cards` には自身および配下すべてのサブチャンネルの値が自動集約され、同時に直属カウント（`direct_unread`、`direct_total`、`direct_live_cards`）も保持されます。
2. **ドリルダウン検索と一括既読**：親チャンネルを指定してメッセージストリームやスレッドストリームを絞り込んだり、一括既読・スコープ別クリアを実行すると、サーバーは配下の全多階層サブチャンネルを自動的に対象に含めます。
3. **デフォルト名称／アイコンの自動補完とロック保護**：
   - プッシュ時に渡された `channel_name` / `channel_icon` / `parent_channel_name` / `parent_channel_icon` は、チャンネルの新規作成時またはチャンネルがまだデフォルトのプレースホルダー状態である場合に自動補完されます。
   - ユーザーが iOS クライアント上でアイコンを手動編集してロック（`icon_locked = 1`）した場合、後続のプッシュで明示的に `"channel_icon_force": true` を指定しない限り上書きされません。
4. **おやすみ時間帯の継承**：サブチャンネルに個別の `quiet_start` / `quiet_end` が設定されていない場合、所属する親チャンネルのおやすみ時間帯を自動的に継承します。
5. **カスケード削除**：親チャンネルを削除すると、配下のすべての多階層サブチャンネルおよび所属するすべてのメッセージ・ライブカード・履歴レコードが連鎖削除されます。

---

## 2. ライブデータカード（`live_card`）の全ライフサイクル

通常メッセージとは異なり、ライブデータカードは **`card_key`** を一意キー（同一メールボックス内で `UNIQUE(owner_key_id, card_key)`）とし、重複メッセージを量産せずにその場で継続更新されます。デフォルトでは未読数に加算されません。

### 2.1 2 種類のカードモード（`card_mode`）

| `card_mode` | 適用シナリオ | クライアントバッジ | 自動遷移ルール |
| --- | --- | --- | --- |
| **`persistent`** *(デフォルト)* | 常駐監視ボード（ガソリン価格、株価、サーバー負荷、天気） | 緑「ライブ」 | 継続表示されます。`stale_after` を設定し更新がタイムアウトすると、自動的に `stale`（データ古い）表示が派生します |
| **`process`** | 明確な終了点を持つ進行タスク（CI ビルド、イメージ同期、一括インポート、気象警報カウントダウン） | 青「進捗」 | 進捗が `100%` に達するか `ends_at` に到達すると自動的に `completed` へ遷移し、`hide_after` に従って「終了済み」折りたたみ領域へ自動収納されます |

### 2.2 カード状態と自動非表示制御

| フィールド | 説明 |
| --- | --- |
| `card_state` | `live`（進行中）/ `paused`（一時停止）/ `completed`（完了）/ `failed`（失敗） |
| `state_label` | カスタム短文ステータス（24 文字以内。例：`休場`、`配達完了`、`リリース完了`） |
| `stale_after` | 秒数。この時間を超えて新規プッシュがない場合、自動的に「データ古い」ステータスを表示 |
| `ends_at` / `ends_in` | 進捗カードの終了予定時刻（Unix タイムスタンプ、ISO-8601、または相対秒数 `ends_in`） |
| `hide_after` | 進捗カード終了後に自動非表示にするまでの遅延秒数（デフォルト `0` で即時収納、`-1` で自動非表示しない） |
| `complete_ttl` | 終了状態に入ったあとデータベースから完全削除するまでの秒数 |

> **アクティブ状態への復帰**：終了済み・非表示になったカードに対して再度 `PATCH` で `"card_state": "live"` を送る（または `ends_at` を未来時刻に延長する）と、カードは即座に表示復帰し古い終了時刻がクリアされます。

### 2.3 更新頻度ガイドライン（送信側主導 · 最小 1 秒間隔）

- **更新ペースは送信側で制御**：業務ごとのライブカードは実情に合わせてプッシュ頻度を決めることができます（相場／ビルド進捗は `1〜5 秒`、サービス監視は `10〜60 秒`、ガソリン価格／天気は時間単位など）。クライアント側で業務ペースを追加制限することはありません。
- **プロトコル最小更新間隔は `1 秒`（1 回/秒/カード）**：`1 秒` 未満の高頻度連続 `PATCH` はモバイル端末の過剰な再描画とバッテリー消費を防ぐため `1 秒` 周期で最新フレームに自動マージされます。重要な状態遷移（`live → completed / failed` など）や新規カード作成は遅延を受けず即時反映されます。

### 2.4 ブロック単位の部分差分更新（`patch_blocks`）と Bento 一覧プレビュー

**Blocks v2（99 種類の Blocks v2/v3/v4 ネイティブ可視化＆業界別ブロック）** と組み合わせることで、ライブカードは単一メトリクスカードにとどまらず、一覧画面に Bento ネストサブカードとして最大 6 個の可視化ブロック（`display: "detail"` は自動スキップ）を直接ネイティブ描画し、詳細ドロワーを開くと全セクションを表示します。

1Hz の高頻度監視シナリオでは、毎回 `PATCH` でカード全体の `blocks` 配列を再送する必要はなく、**`patch_blocks`** を送信するだけで `block.id` 単位のピンポイント更新が可能です：

- **チャートのスライディングウィンドウ追記**：`{"id": "net-eth0", "append": {"up": 6.7, "down": 5.5}, "latest": {"up": "6.7 K/s", "down": "5.5 K/s"}}`（直近 120 点を自動保持）
- **ターミナルログ追記**：`{"id": "deploy-log", "append_lines": [{"ts": "11:32:01", "level": "info", "text": "healthy"}]}`（直近 30 行を自動保持）
- **ハートビートセル追記**：`{"id": "api-up", "append_point": "ok", "uptime": "99.98%", "latency": "28 ms"}`（直近 60 セルを自動保持）
- **フィールドのインプレース置換 / ブロック削除**：同一 `id` ブロックの任意フィールド（`row` 内のサブブロック含む）の直接上書き、または `{"id": "...", "remove": true}` による動的削除に対応。

---

## 3. 実践シナリオ完全サンプル

### シナリオ A：相場 / ガソリン価格の常駐ライブボード（トレンド折れ線自動描画 + 閾値アラート）

```bash
# 1. ピン留めライブカードを初回作成（PUT は kind=live_card, mode=upsert 固定）
curl -X PUT "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "market/oil",
    "parent_channel_name": "相場モニター",
    "channel_name": "本日のガソリン価格",
    "title": "ガソリン価格ボード",
    "pinned": true,
    "stale_after": 86400,
    "metrics": [
      {"key": "92", "label": "レギュラー", "value": "7.45", "unit": "元/L", "tone": "accent"},
      {"key": "95", "label": "ハイオク", "value": "7.94", "unit": "元/L", "tone": "danger"}
    ]
  }'

# 2. 定期サイレント更新（デフォルト notify=false でロック画面を鳴らさず、history 折れ線サンプル点を自動追記）
curl -X PATCH "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "metrics": {"95": {"value": "7.88", "delta": "-0.06", "tone": "success"}},
    "timeline_append": {"title": "定例価格改定", "text": "ハイオクが 7.88 元/L に値下げ", "tone": "success"}
  }'

# 3. 警戒閾値を突破した際、明示的に notify=true + level=timeSensitive を指定してロック画面通知を発火
curl -X PATCH "https://poster.example.com/api/v1/cards/oil-monitor" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "notify": true,
    "level": "timeSensitive",
    "summary": "ハイオクが 7.80 元の警戒ラインを下回りました",
    "metrics": {"95": {"value": "7.76", "delta": "-0.12", "tone": "success"}}
  }'
```

### シナリオ B：進行タスク進捗カード + Surface v2 ウィジェット連携

```bash
# 1. 進行タスクを開始し、surface.live_activity="start" によりリモートから直接ダイナミックアイランドとライブアクティビティを起動
curl -X PUT "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/ci",
    "title": "本番クラスターデプロイ #42",
    "card_mode": "process",
    "ends_in": 600,
    "hide_after": 300,
    "pinned": true,
    "summary": "コンテナイメージをビルド中",
    "progress": {"label": "リリースパイプライン", "percent": 25, "status": "1/4 イメージビルド", "tone": "accent"},
    "surface": {
      "live_activity": "start",
      "template": "progress",
      "icon": "shippingbox.fill",
      "compact_trailing": "25%"
    }
  }'

# 2. バックグラウンドで進捗を更新（iOS ダイナミックアイランド・ロック画面ライブアクティビティ・ホーム画面ウィジェットを同期更新し、完了 30 秒後に自動終了）
curl -X PATCH "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "card_state": "completed",
    "summary": "全ノードのローリングアップデートが完了しました",
    "progress": {"percent": 100, "status": "4/4 完了", "tone": "success"},
    "state_label": "リリース成功",
    "surface": {"live_activity": "end", "dismiss_after": 30},
    "notify": true
  }'

# 3. 手動でカードを取り消す場合
curl -X DELETE "https://poster.example.com/api/v1/cards/deploy-prod-42" \
  -H "Authorization: Bearer pst_your_push_key"
```

### シナリオ C：Blocks v2 マルチセクション監視ライブボード（Bento + 1Hz ブロック単位部分追記）

```bash
# 1. 3連リング負荷 + セグメントリング + 2本折れ線NIC + 詳細画面ディスク表を含む Bento ライブボードを作成
curl -X PUT "https://poster.example.com/api/v1/cards/server-node-01" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/servers",
    "title": "node-01.example.com",
    "subtitle": "2C 1.1G · Linux",
    "pinned": true,
    "blocks": [
      {"type": "section", "title": "CPU", "icon": "cpu", "tone": "accent", "badge": "2 C"},
      {
        "type": "rings",
        "id": "ring-cpu",
        "style": "segmented",
        "center_text": "16%",
        "rings": [
          {"label": "システム", "value": 7.4, "max": 100, "tone": "warning"},
          {"label": "ユーザー", "value": 5.7, "max": 100, "tone": "danger"},
          {"label": "I/O", "value": 2.8, "max": 100, "tone": "success"}
        ],
        "stats": [
          {"label": "システム", "value": "7.4%", "tone": "warning"},
          {"label": "ユーザー", "value": "5.7%", "tone": "danger"},
          {"label": "I/O", "value": "2.8%", "tone": "success"},
          {"label": "アイドル", "value": "83.8%", "tone": "neutral"}
        ]
      },
      {"type": "section", "title": "ディスクパーティション", "icon": "internaldrive", "tone": "warning", "display": "detail"},
      {
        "type": "table",
        "id": "disk-tbl",
        "display": "detail",
        "columns": [{"label": "名前"}, {"label": "使用済み", "align": "trailing"}, {"label": "容量", "align": "trailing"}, {"label": "使用率%", "align": "trailing"}],
        "rows": [[{"text": "/dev/sda2", "mono": true}, {"text": "9 G", "mono": true}, {"text": "21 G", "mono": true}, {"text": "44%", "percent": 44, "tone": "success"}]]
      },
      {"type": "section", "title": "NIC eth0", "icon": "network", "tone": "indigo"},
      {
        "type": "chart",
        "id": "net-eth0",
        "kind": "area",
        "height": 100,
        "unit": "KB/s",
        "y_min": 0,
        "series": [
          {"key": "up", "label": "UP ↑", "tone": "success", "latest": "6.7 K/s", "values": [0.2, 0.4, 6.2, 3.1, 6.7]},
          {"key": "down", "label": "DOWN ↓", "tone": "accent", "latest": "5.5 K/s", "values": [0.1, 0.3, 2.8, 2.1, 5.5]}
        ]
      }
    ]
  }'

# 2. 1Hz の超軽量差分更新：CPU リングのみ更新し、NIC グラフに最新サンプル点を 1 点だけ追記
curl -X PATCH "https://poster.example.com/api/v1/cards/server-node-01" \
  -H "Authorization: Bearer pst_your_push_key" \
  -H "Content-Type: application/json" \
  -d '{
    "patch_blocks": [
      {"id": "ring-cpu", "center_text": "21%", "rings": [{"label": "システム", "value": 9.1, "max": 100, "tone": "warning"}, {"label": "ユーザー", "value": 8.4, "max": 100, "tone": "danger"}, {"label": "I/O", "value": 3.5, "max": 100, "tone": "success"}]},
      {"id": "net-eth0", "append": {"up": 8.2, "down": 6.1}, "latest": {"up": "8.2 K/s", "down": "6.1 K/s"}}
    ]
  }'
```

### ライブカード一覧プレビューの厳格サイズ・ブロック数規定（サーバー＆iOS 強制）

- **カード本文の最大高さ**：標準モード デフォルト **`220pt`**（上限 **`280pt`**）、自由キャンバス デフォルト **`320pt`**（上限 **`360pt`**）。`card_layout.max_height`（`120..360`）で指定可能。超過分は下部フェードアウトで自然に切り詰め、タップで詳細画面を開きます。
- **一覧表示ブロック数上限**：標準モード最大 **`2` ブロック**、自由キャンバス最大 **`3` ブロック**（`card_layout.max_preview_blocks: 1..3`）。補足・明細ブロックは `"display": "detail"` を指定してください。
- **個別コンポーネント上限**：`candlestick` 主チャート最大 **`190pt`**（一覧ではツールバーと統計グリッドを自動非表示、詳細で全機能開放）、`chart` 最大 **`200pt`**、表/ログ/リスト系は先頭 4〜5 行のみ表示。
