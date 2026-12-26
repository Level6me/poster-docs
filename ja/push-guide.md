---
title: プッシュ導入ガイドとコード例
section: はじめに
prev_title: Wiki 概要と AI 連携
prev_url: ./wiki.html
next_title: メッセージ仕様と構造化ブロック
next_url: ./blocks-reference.html
---

# プッシュ導入ガイドとコード例

> **サポート・お問い合わせ**：ご利用・デプロイ・連携に関するご質問は [me@level6.me](mailto:me@level6.me) までメールいただくか、GitHub で Issue を作成してください：[https://github.com/Level6me/poster](https://github.com/Level6me/poster)。

本ページでは、任意のプロジェクトへ Poster プッシュ通知を素早く組み込むための必須ステップをすべて網羅します。形式の選定基準、AI がユーザーへ確認すべき通知過多防止ルール、環境変数とセキュリティ必須ルール、極短 URL と標準 JSON の呼び出し例、多言語の依存ゼロコードテンプレート、および AI 導入受け入れチェックリストをまとめています。

> **AI コーディングアシスタント推奨エントリ**：まずはプレーンテキスト完全仕様 [`https://poster.level6.me/llms-full.txt`](https://poster.level6.me/llms-full.txt) を読み取り、`POSTER_URL` が設定済みの場合は `GET ${POSTER_URL}/api/v1/schema` にアクセスして対象サーバーの正確なコントラクトを取得してください。

---

## 1. クイック選定ガイド

通知コードを書き始める前に、業務特性に応じて最適なプッシュ形式・通知レベル・エンドポイントを選択してください：

| 業務シナリオ | 推奨形式・通知レベル | 推奨エンドポイント | 主なメリット |
| --- | --- | --- | --- |
| 単発イベント通知（ビルド完了、注文通知、日次レポート） | 通常メッセージ（`kind: "message"`、`level: "active"`） | `POST /api/v1/push` | 完全な履歴を保持し、**26 種類**の構造化・ダッシュボードブロック、画像、操作ボタンに対応 |
| **高頻度ニュース / SNS / RSS / フィード購読** | 通常メッセージ（`kind: "message"`、**`level: "passive"`** + 任意で `bilingual` ブロック） | `POST /api/v1/push` | 鳴動・画面点灯なし、**App / Dock の赤い未読バッジ数に加算されない**。受信箱上部のカプセルにまとまり閲覧を妨げない |
| 重要アラート / 認証コード / おやすみモード貫通 | 通常メッセージ（`level: "timeSensitive"`。機密情報には `privacy: true` + `ttl` を付与） | `POST /api/v1/push` | 集中モードやチャンネル別おやすみ時間帯を貫通。機密内容はロック画面で自動マスクされ、期限切れで自動消滅 |
| 簡易スクリプト / Cron / Webhook の 1 行通知 | 通常メッセージ | `GET / POST /p/<key>/<title>/<body>` | JSON の組み立て不要で、`curl` 1 行だけで送信可能 |
| 継続変化するステータスボード（タスク進捗、相場・ガソリン価格、サーバー負荷、気象警報） | ライブカード（`kind: "live_card"`、`PATCH` はデフォルト `notify: false`） | `PUT /api/v1/cards/<card_key>` + `PATCH /api/v1/cards/<card_key>` | 同一キーの上書きでタイムラインを埋め尽くさず、1Hz の `patch_blocks` 部分更新と iOS ダイナミックアイランドに対応 |
| 不安定なネットワーク環境でリトライ時の重複通知を防止 | 通常メッセージ + べき等ヘッダー | `POST /api/v1/push` + `Idempotency-Key` | サーバー側でべき等キーにより自動重複排除し、二重鳴動を防ぐ |

### 1.1 AI がユーザーへ必ず確認・提案すべき項目（通知過多防止と UX 必須ルール）

あなたが AI Bot としてユーザーのプロジェクトへ Poster を組み込む場合、**必ず事前に業務特性を踏まえて通知レベル、プッシュ形式（通常メッセージ vs ライブカード）、チャンネル設計、プライバシー保護方針をユーザーへ確認**し、以下の項目をチェックしてください：

1. **高頻度情報は必ずノイズ低減する**：SNS（X / Weibo）、RSS、ニュース、高頻度クローラーはデフォルトで `level: "passive"`（サイレントかつ App / Dock バッジ非加算）を推奨し、特別フォローやキーワード一致時のみ `active` / `timeSensitive` に引き上げることで通知爆撃を防ぎます。
2. **継続的に変化するデータはライブカードを優先する**：監視メトリクス、タスク進捗、相場、カウントダウンなどは通常メッセージを連投せず、`PUT/PATCH /api/v1/cards/<key>` でその場更新（インプレース更新）を使用します。
3. **アラートレベルを慎重に使い分ける**：通常のアラートはおやすみモードや集中モードを貫通する `timeSensitive` で十分です。`critical` は極端な緊急災害アラート専用であり、iOS の特別な権限制約を受けます。
4. **外部画像リンクのトラッキング防止仕様を案内する**：iOS ロック画面拡張（NSE）はパブリック IP 追跡を防ぐためサードパーティ外部画像リンクをデフォルトでブロックします。ロック画面に確実に画像を表示したい場合は、事前に `POST /api/v1/media` で同一オリジンサーバーへアップロードするか、ユーザーに App の「セキュリティとプライバシー」から外部リンク取得を手動許可するよう案内してください。
5. **機密内容のマスクと自動消滅**：認証コード、シークレットキー、請求通知などでは `privacy: true`、`ttl`、`copy`（ワンタップコピーカプセル。コピー即既読・クリップボード自動クリアに対応）の付与を積極的に提案してください。
6. **外国語コンテンツのバイリンガル表示**：海外の投稿や外国語ニュースには `bilingual` ブロックを推奨します。クライアント側でバイリンガル／日本語（中国語）のみ／原文のみをワンタップで切り替えられます。
7. **レート制限と集約保護**：単一キーのデフォルト制限は 240 リクエスト/分、ライブカードの更新間隔は `>= 1s` を推奨します。リプレイ／リトライには必ず `Idempotency-Key` を付与し、大量の項目を一括送信する場合はダイジェスト日報にまとめることを提案してください。
8. **チャンネル設計と最小権限サブキー**：まず第 1 / 第 2 / 第 3 階層のチャンネル名、アイコン、分類を確認し、App の「設定 → キー管理」から対象プロジェクト専用にチャンネル限定（`ops,ci` のようなカンマ区切り複数指定可）および有効期限付きのサブキーを発行するよう提案してください。あわせてチャンネル別おやすみ時間帯や自動保持日数が設定可能であることも案内します。

---

## 2. 認証情報の管理とセキュリティ必須ルール

いかなるプロジェクトへ組み込む際も、**以下の 4 つのルールを厳守**してください：

1. **必ず環境変数経由で注入する**（実際のサーバー URL やキーをソースコードにハードコードすることは厳禁）：
   - `POSTER_URL`：Poster サーバーのベース URL（例：`https://poster.example.com`、末尾 `/` なし）
   - `POSTER_KEY`：Poster プッシュキー（例：`pst_xxxxxxxx`）
2. **`.env` とリポジトリの保護**：プロジェクトローカルに `.env` を作成する場合は `.gitignore` に追加されていることを必ず確認し、リポジトリには実キーを含まない `.env.example` のみをコミットしてください。
3. **ログおよび出力のマスキング**：ログ、ターミナル出力、例外スタックトレースに `POSTER_KEY` やキーを含む `/p/<key>/...` の完全 URL を平文で出力することは厳禁です。
4. **タイムアウトとフォールトトレランス分離**：すべてのプッシュリクエストに適切なタイムアウト（推奨 `5s`〜`10s`）と例外捕捉を設定し、通知ネットワークの揺らぎによってメイン業務がブロック・停止しないようにしてください。

### 認証方式（1 番目を推奨）

| 認証方式 | 適用エンドポイント | 例 |
| --- | --- | --- |
| `Authorization: Bearer <POSTER_KEY>` | `/api/v1/*` 全エンドポイント（最推奨） | `-H "Authorization: Bearer $POSTER_KEY"` |
| `X-Poster-Key: <POSTER_KEY>` | `/api/v1/*` および `/api/app/*` | `-H "X-Poster-Key: $POSTER_KEY"` |
| URL パス内に含める `/p/<POSTER_KEY>/...` | 極短 URL エントリのみ | `https://poster.example.com/p/$POSTER_KEY/タイトル/本文` |

---

## 3. 5 秒で最初の通知を送信

### 方法 A：極短 URL（`/p/<key>/...`）

1〜3 セグメントのパス（`<body>` / `<title>/<body>` / `<title>/<subtitle>/<body>`）と標準 Query パラメータに対応しています：

```bash
curl -G "${POSTER_URL}/p/${POSTER_KEY}/デプロイ完了/本番環境へのリリースが成功しました" \
  --data-urlencode "channel=ops/deploy" \
  --data-urlencode "level=timeSensitive" \
  --data-urlencode "copy=v2.4.0" \
  --data-urlencode "url=https://ops.example.com/deploy/240"
```

### 方法 B：標準 JSON 構造化プッシュ（`POST /api/v1/push`）

```bash
curl -X POST "${POSTER_URL}/api/v1/push" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Idempotency-Key: deploy-20261214-01" \
  -H "Content-Type: application/json" \
  -d '{
    "channel": "ops/gateway",
    "parent_channel_name": "運用監視",
    "parent_channel_icon": "🛠️",
    "channel_name": "API ゲートウェイ",
    "channel_icon": "⚡",
    "channel_color": "accent",
    "thread": "本番リリース",
    "title": "API ゲートウェイのデプロイ完了",
    "subtitle": "メインクラスターのローリングアップデートが完了しました",
    "level": "timeSensitive",
    "tags": ["リリース", "ゲートウェイ"],
    "metrics": [
      {"key": "qps", "label": "現在の QPS", "value": "12480", "unit": "req/s", "delta": "+8%", "tone": "success"},
      {"key": "err", "label": "エラー率", "value": "0.02", "unit": "%", "delta": "-0.01%", "tone": "success"}
    ],
    "actions": [
      {"type": "open_url", "label": "監視画面を開く", "url": "https://grafana.example.com", "tone": "accent"},
      {"type": "copy", "label": "バージョンをコピー", "value": "v2.4.0"}
    ]
  }'
```

### 方法 C：スクリーンショットをアップロードして通知に添付（2 ステップ）

```bash
# 1. ローカル画像をアップロードして /media/<sha256>.png パスを取得（PNG/JPEG/WebP/GIF、<= 5MB 対応）
MEDIA_URL=$(curl -fsS -X POST "${POSTER_URL}/api/v1/media" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -F "file=@./report.png" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['url'])")

# 2. 画像付きメッセージを送信（iOS 側で自動的にオフラインキャッシュ）
curl -fsS -X POST "${POSTER_URL}/api/v1/push" \
  -H "Authorization: Bearer ${POSTER_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"channel\":\"ops\",\"title\":\"日次点検スクリーンショット\",\"image\":\"${MEDIA_URL}\"}"
```

---

## 4. 多言語の依存ゼロコードテンプレート

以下のテンプレートはすべて**サードパーティ依存ゼロ**、**タイムアウトとサイレントフォールバック付き**、**べき等ヘッダー対応**となっており、任意のプロジェクトへそのままコピーして利用できます。

### 4.1 Python（標準ライブラリ `urllib`、Python 3.9+）

```python
import hashlib
import json
import logging
import os
import urllib.request
from typing import Any

logger = logging.getLogger(__name__)


def send_poster(
    title: str,
    body: str = "",
    *,
    channel: str = "default",
    level: str = "active",
    idempotency_key: str | None = None,
    timeout: float = 8.0,
    **extra: Any,
) -> bool:
    """Poster 通知を送信する。未設定またはネットワーク異常時はログ出力して False を返し、メイン処理を妨げない。"""
    base_url = os.getenv("POSTER_URL", "").strip().rstrip("/")
    push_key = os.getenv("POSTER_KEY", "").strip()
    if not base_url or not push_key:
        logger.warning("POSTER_URL / POSTER_KEY が未設定のためプッシュをスキップします")
        return False

    payload: dict[str, Any] = {
        "channel": channel,
        "title": title,
        "body": body,
        "level": level,
        **extra,
    }
    raw = json.dumps(payload, ensure_ascii=False).encode("utf-8")
    headers = {
        "Authorization": f"Bearer {push_key}",
        "Content-Type": "application/json; charset=utf-8",
    }
    if idempotency_key:
        headers["Idempotency-Key"] = idempotency_key
    else:
        headers["Idempotency-Key"] = hashlib.sha256(raw).hexdigest()[:32]

    req = urllib.request.Request(
        f"{base_url}/api/v1/push",
        data=raw,
        headers=headers,
        method="POST",
    )
    try:
        with urllib.request.urlopen(req, timeout=timeout) as resp:
            return 200 <= resp.status < 300
    except Exception as exc:
        logger.warning("Poster プッシュ送信に失敗しました: %s", exc)
        return False
```

### 4.2 Node.js / TypeScript（ネイティブ `fetch`、Node 18+）

```javascript
export async function sendPoster({
  title,
  body = "",
  channel = "default",
  level = "active",
  idempotencyKey,
  timeoutMs = 8000,
  ...extra
}) {
  const baseUrl = (process.env.POSTER_URL || "").trim().replace(/\/+$/, "");
  const pushKey = (process.env.POSTER_KEY || "").trim();
  if (!baseUrl || !pushKey) {
    console.warn("[poster] POSTER_URL / POSTER_KEY が未設定のためプッシュをスキップします");
    return false;
  }

  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), timeoutMs);
  try {
    const headers = {
      Authorization: `Bearer ${pushKey}`,
      "Content-Type": "application/json",
    };
    if (idempotencyKey) headers["Idempotency-Key"] = idempotencyKey;

    const resp = await fetch(`${baseUrl}/api/v1/push`, {
      method: "POST",
      headers,
      body: JSON.stringify({ channel, title, body, level, ...extra }),
      signal: controller.signal,
    });
    return resp.ok;
  } catch (err) {
    console.warn("[poster] プッシュ送信失敗:", err?.message || err);
    return false;
  } finally {
    clearTimeout(timer);
  }
}
```

### 4.3 Go（標準ライブラリ `net/http`）

```go
package notify

import (
	"bytes"
	"context"
	"encoding/json"
	"net/http"
	"os"
	"strings"
	"time"
)

func SendPoster(ctx context.Context, payload map[string]any, idempotencyKey string) error {
	baseURL := strings.TrimRight(strings.TrimSpace(os.Getenv("POSTER_URL")), "/")
	pushKey := strings.TrimSpace(os.Getenv("POSTER_KEY"))
	if baseURL == "" || pushKey == "" {
		return nil
	}
	raw, err := json.Marshal(payload)
	if err != nil {
		return err
	}
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, baseURL+"/api/v1/push", bytes.NewReader(raw))
	if err != nil {
		return err
	}
	req.Header.Set("Authorization", "Bearer "+pushKey)
	req.Header.Set("Content-Type", "application/json")
	if idempotencyKey != "" {
		req.Header.Set("Idempotency-Key", idempotencyKey)
	}
	client := &http.Client{Timeout: 8 * time.Second}
	resp, err := client.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	return nil
}
```

### 4.4 Shell スクリプト（`curl` + 安全な JSON エンコード）

```bash
poster_push() {
  local title="$1"
  local body="${2:-}"
  local channel="${3:-ops}"
  local level="${4:-active}"

  if [ -z "${POSTER_URL:-}" ] || [ -z "${POSTER_KEY:-}" ]; then
    echo "[poster] POSTER_URL / POSTER_KEY が未設定のためプッシュをスキップします" >&2
    return 0
  fi

  local payload
  payload=$(python3 -c 'import json,sys; print(json.dumps({"channel":sys.argv[1],"title":sys.argv[2],"body":sys.argv[3],"level":sys.argv[4]}, ensure_ascii=False))' "$channel" "$title" "$body" "$level")

  curl -fsS --max-time 8 -X POST "${POSTER_URL%/}/api/v1/push" \
    -H "Authorization: Bearer ${POSTER_KEY}" \
    -H "Content-Type: application/json" \
    -d "$payload" >/dev/null \
    || echo "[poster] プッシュ送信失敗（無視し、メイン処理を継続します）" >&2
}
```

### 4.5 GitHub Actions 統合例

{% raw %}
```yaml
- name: Notify Poster
  if: always()
  run: |
    curl -fsS --max-time 10 -X POST "${{ secrets.POSTER_URL }}/api/v1/push" \
      -H "Authorization: Bearer ${{ secrets.POSTER_KEY }}" \
      -H "Idempotency-Key: gh-${{ github.run_id }}-${{ github.run_attempt }}" \
      -H "Content-Type: application/json" \
      -d "{
        \"channel\": \"dev/ci\",
        \"parent_channel_name\": \"開発パイプライン\",
        \"channel_name\": \"CI ビルド\",
        \"thread\": \"${{ github.repository }}\",
        \"title\": \"Workflow ${{ job.status }}\",
        \"subtitle\": \"${{ github.workflow }} #${{ github.run_number }}\",
        \"level\": \"${{ job.status == 'failure' && 'timeSensitive' || 'active' }}\",
        \"tone\": \"${{ job.status == 'failure' && 'danger' || 'success' }}\",
        \"url\": \"${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}\"
      }"
```
{% endraw %}

---

## 5. AI 導入受け入れチェックリスト

あなたが AI コーディングアシスタントである場合、任意のプロジェクトへの Poster 導入を完了したあと、以下の 6 項目を一つずつ確認してからユーザーへ引き渡してください：

1. **認証情報の分離**：`POSTER_URL` および `POSTER_KEY` 環境変数からのみ読み取っており、いかなるソースコード・テスト・ログにも実際のキーをハードコードまたは出力していないこと。`.env.example` を同期し、`.env` が `.gitignore` に含まれていることを確認済みであること。
2. **耐障害性とタイムアウト**：プッシュリクエストに `<= 10s` のタイムアウトと例外捕捉が設定されており、ネットワーク断や環境変数未設定時はサイレントにスキップしてメイン処理を絶対に中断しないこと。
3. **ノイズ低減と通知レベルの適正化**：シナリオに応じてメッセージ vs ライブカードおよび通知レベルを適切に選択していること（高頻度ニュース／SNS はデフォルト `passive` かつバッジ非加算、継続状態はライブカードでインプレース更新、リトライには `Idempotency-Key` を付与）。
4. **チャンネルとリッチメディア規約**：明確な `channel`（`親/子` 構造推奨：`ops/alerts`、`social/x/ai` など）と表示名 `parent_channel_name` / `channel_name` / アイコンを設定し、外部画像リンクや機密コンテンツを仕様通りに処理またはユーザーへ明示的に案内済みであること。
5. **検証とセルフテスト**：現在の環境に `POSTER_URL` と `POSTER_KEY` が設定されている場合、実際にテスト通知を 1 件送信して `200 OK` を確認すること。未設定の場合は構文チェックと単体テストを通過させた上で、どの 2 つの環境変数を設定すれば有効になるかをユーザーへ明確に伝えること。
6. **明確な報告とセキュリティ推奨**：変更したファイルパス、通知トリガー条件、送信先チャンネル、通知レベル、環境変数一覧をユーザーへ簡潔に提示し、App 内でこのプロジェクト専用のチャンネル限定・有効期限付き独立サブキーを発行するよう提案すること。
