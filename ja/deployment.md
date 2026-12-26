---
title: デプロイ運用・環境変数・FAQ
section: デプロイ・運用
prev_title: セキュリティ設計とベストプラクティス
prev_url: ./security.html
---

# デプロイ運用・環境変数・よくある質問（FAQ）

本ページでは、Poster オープンソースサーバー（[Level6me/poster](https://github.com/Level6me/poster)、Apache-2.0 ライセンス）のワンコマンド自動インストール、Docker Compose 本番デプロイ、ローカル Python 実行、HTTPS リバースプロキシのチューニング（SSE ゼロバッファリングを含む）、SQLite WAL ホットバックアップとリストア、全環境変数リファレンス、および頻出トラブルシューティングを網羅しています。

---

## 0. ワンコマンドインストールと最小構成デプロイ（推奨・ドメイン入力のみ）

PyPI（[`poster-server`](https://pypi.org/project/poster-server/)）に公開されており、デプロイ時は**サーバーのドメイン `POSTER_DOMAIN` を渡すだけ**で、Passkey パスワードレス認証、一般的な信頼済みリバースプロキシサブネット、Web Push VAPID、公式ゼロナレッジ APNs リレーがすべて自動有効化されます。追加の鍵や Apple `.p8` 証明書の手動設定は不要です：

```bash
# 方法 A：uv / uvx で1行実行（推奨）
uv tool install poster-server
POSTER_DOMAIN=poster.example.com poster   # サーバー起動
poster invite                             # ワンタイム Passkey 招待コードを発行
uv tool upgrade poster-server             # 最新バージョンへアップグレード

# インストール不要で直接試用
POSTER_DOMAIN=poster.example.com uvx poster-server

# 方法 B：ワンコマンド常駐管理スクリプト（docker / systemd / uv / pm2 対応、更新時に SQLite を自動ホットバックアップ）
curl -fsSL https://raw.githubusercontent.com/Level6me/poster/main/deploy.sh | bash -s -- install --domain poster.example.com

# インストール後の主な運用コマンド
poster update     # 自動ホットバックアップ + 最新版取得・更新 + ヘルスチェック
poster status
poster logs
poster backup
poster uninstall
```

---

## 1. Docker Compose 本番デプロイ

Poster コンテナはデフォルトで高水準のセキュリティ強化が有効になっています：
- 非 root 実行（`uid=1000 / gid=1000`）
- 読み取り専用ルートファイルシステム（`read_only: true`）＋ `64m` メモリ `/tmp`
- すべての Linux Capabilities を無効化（`cap_drop: [ALL]`）および権限昇格防止（`no-new-privileges:true`）
- メモリ上限 `512m`、プロセス上限 `128`、30秒ごとに `/health` を自動監視

### ステップ 1：データディレクトリの権限準備

> **必須手順**：コンテナプロセスは `uid=1000` で動作するため、ホスト側の `./data` は必ず `1000:1000` 所有にする必要があります。そうでない場合、コンテナ起動時のセルフチェックで即座に終了します。

```bash
mkdir -p ./data
sudo chown -R 1000:1000 ./data
# ネイティブ iOS APNs を有効化する場合は .p8 秘密鍵を配置し権限を絞る
chmod 400 ./data/apns_auth_key.p8
```

### ステップ 2：`.env` の設定

```dotenv
# ホスト側のバインドアドレス（前段にリバースプロキシがある場合は 127.0.0.1 を維持）
POSTER_BIND_HOST=127.0.0.1
POSTER_BIND_PORT=8095

# 管理者パスワード（外部公開リスン時は強力なランダムパスワードの設定を強く推奨）
POSTER_ADMIN_PASSWORD=強力なランダムパスワードに置き換えてください

# リバースプロキシ利用時は必須：信頼済みプロキシ IP または CIDR
POSTER_TRUSTED_PROXIES=127.0.0.1,172.16.0.0/12

# ネイティブ iOS APNs 設定（任意）
POSTER_APNS_KEY_PATH=/data/apns_auth_key.p8
POSTER_APNS_KEY_ID=10桁のKeyID
POSTER_APNS_TEAM_ID=10桁のTeamID
POSTER_APNS_BUNDLE_ID=com.example.poster.ios
POSTER_APNS_USE_SANDBOX=0
POSTER_APNS_CRITICAL_ALERTS=0

# メディア保存容量と自動クリーンアップポリシー（任意）
POSTER_MEDIA_MAX_MB=1024
POSTER_MEDIA_TTL_SECONDS=0
POSTER_MEDIA_BURN_AFTER_READ_SECONDS=0
```

### ステップ 3：起動とヘルスチェック

```bash
docker compose up -d --build
docker compose logs -f poster
curl -s http://127.0.0.1:8095/health
```

---

## 2. ローカル Python 実行（開発 / ベアメタル）

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

export POSTER_HOST=127.0.0.1
export POSTER_PORT=8095
export POSTER_DB_PATH=./data/poster.db
export POSTER_ADMIN_PASSWORD=your_strong_password

python3 -m poster
```

> `POSTER_HOST` がローカルループバックアドレス以外であり、かつ `POSTER_ADMIN_PASSWORD` が未設定の場合、`POSTER_ALLOW_PUBLIC=1` を明示的に設定しない限りサーバーは起動を拒否します。

---

## 3. HTTPS リバースプロキシ設定（SSE ゼロバッファリング最適化含む）

正式版 iOS クライアントは HTTPS を必須とするため、リバースプロキシ設定時は必ず次の2点に注意してください：
1. `X-Forwarded-For` と `X-Forwarded-Proto` を透過転送し、`.env` に `POSTER_TRUSTED_PROXIES` を設定する；
2. SSE 長時間接続エンドポイント `/api/app/stream` に対してプロキシバッファリングを無効化し、読み取りタイムアウトを延長する。

### Nginx / OpenResty サンプル

```nginx
server {
    listen 443 ssl http2;
    server_name poster.example.com;

    ssl_certificate     /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;
    client_max_body_size 12m;

    location = /api/app/stream {
        proxy_pass http://127.0.0.1:8095;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
        add_header X-Accel-Buffering no;
    }

    location / {
        proxy_pass http://127.0.0.1:8095;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Caddy サンプル

```caddyfile
poster.example.com {
    reverse_proxy 127.0.0.1:8095 {
        flush_interval -1
    }
}
```

---

## 4. データのオンラインホットバックアップとリストア

### オンライン整合性ホットバックアップ（SQLite WAL）

```bash
sqlite3 ./data/poster.db ".backup './backup-poster-$(date +%Y%m%d).db'"
tar -czf "./backup-media-$(date +%Y%m%d).tar.gz" -C ./data media
```

### リストア手順

```bash
docker compose down
cp ./backup-poster-YYYYMMDD.db ./data/poster.db
rm -f ./data/poster.db-wal ./data/poster.db-shm
tar -xzf ./backup-media-YYYYMMDD.tar.gz -C ./data
sudo chown -R 1000:1000 ./data
docker compose up -d
```

---

## 5. 環境変数フルリファレンス

### 5.1 基本リスン・ログ・ストレージ

| 変数名 | デフォルト値 | 説明 |
| --- | --- | --- |
| `POSTER_DOMAIN` | 空 | **唯一の推奨設定項目**：サーバーアクセスドメイン（例：`poster.example.com`）。Passkey パスワードレスログイン、信頼済みリバースプロキシサブネット、公式 APNs リレーを自動有効化 |
| `POSTER_APNS_RELAY_URL` | `https://poster-apns.012343210.xyz/v1/apns` | デフォルト組み込みの公式ゼロナレッジ APNs リレー。`.p8` 証明書なしで公式 iOS アプリへプッシュ可能。`off` で無効化し、ローカル `.p8` 設定時は Apple へ直接接続 |
| `POSTER_HOST` | `0.0.0.0` | HTTP サーバーリスンアドレス |
| `POSTER_PORT` | `8095` | HTTP サーバーリスンポート |
| `POSTER_BIND_HOST` | `127.0.0.1` | Docker Compose ホスト側マッピングアドレス |
| `POSTER_BIND_PORT` | `8095` | Docker Compose ホスト側マッピングポート |
| `POSTER_DB_PATH` | `./data/poster.db` | SQLite データベースパス。同階層に `media/` を自動作成 |
| `POSTER_DEFAULT_PUSH_KEY` | 自動生成 `pst_...` | 初回 DB 作成時に生成されるデフォルトプッシュキー |
| `POSTER_PUSH_RATE_LIMIT` | `240` | 有効な単一プッシュキーあたりの 60秒間最大書き込み回数 |
| `POSTER_MEDIA_RATE_LIMIT` | `600` | 認証済みキー/セッションあたりの 60秒間最大メディアアップロード回数（超過時は `429` + `Retry-After`） |
| `POSTER_LOG_LEVEL` | `INFO` | ログレベル（`DEBUG` / `INFO` / `WARNING` / `ERROR`） |
| `TZ` | `Asia/Shanghai` | サーバータイムゾーン。チャンネルのおやすみモード時間帯判定の基準となる |

### 5.2 認証とネットワークセキュリティ

| 変数名 | デフォルト値 | セキュリティレベル | 説明 |
| --- | --- | --- | --- |
| `POSTER_ADMIN_PASSWORD` | 空 | **本番推奨** | 管理者パスワード。ローカル以外でリスンする場合、未設定だと起動を拒否（公開モードを明示的に有効化した場合を除く） |
| `POSTER_TRUSTED_PROXIES` | 空 | **プロキシ時必須** | カンマ区切りの信頼済みリバースプロキシ IP / CIDR。`X-Forwarded-*` の信頼境界を制御 |
| `POSTER_ALLOW_PUBLIC` | 空 | 慎重に有効化 | `1` に設定すると管理者パスワードなしでの外部リスンを許可 |
| `POSTER_ALLOW_PUBLIC_WRITES` | 空 | **デフォルト無効** | 公開モードでは匿名書き込み API はデフォルト 403。`1` 設定時のみ許可 |
| `POSTER_ALLOW_PRIVATE_WEBHOOKS` | 空 | **危険スイッチ** | アウトバウンド DNS プライベートネットワーク遮断をスキップ。**本番環境では絶対に設定禁止** |
| `POSTER_ALLOW_LEGACY_SESSION_TOKENS` | 空 | デフォルト無効 | 旧版2セグメント形式セッショントークンの一時的な後方互換用 |

### 5.3 ネイティブ iOS APNs 設定

| 変数名 | デフォルト値 | 説明 |
| --- | --- | --- |
| `POSTER_APNS_KEY_ID` | 空 | Apple Developer 10桁 Auth Key ID |
| `POSTER_APNS_TEAM_ID` | 空 | Apple Developer 10桁 Team ID |
| `POSTER_APNS_BUNDLE_ID` | 空 | iOS メインアプリの Bundle ID |
| `POSTER_APNS_KEY_PATH` | `/data/apns_auth_key.p8` | `.p8` EC P-256 秘密鍵パス（`chmod 400` 推奨） |
| `POSTER_APNS_KEY_P8` | 空 | インライン `.p8` PEM テキスト（`\n` エスケープ対応）、パス指定より優先 |
| `POSTER_APNS_USE_SANDBOX` | `0` | デフォルト APNs 環境（`1` サンドボックス / `0` 本番。デバイス登録時はデバイスの自己申告環境を優先採用） |
| `POSTER_APNS_CRITICAL_ALERTS` | `0` | Apple Critical Alerts 権限取得済みの場合 `1` を設定。未設定時は `time-sensitive` へ降格 |

### 5.4 メディアストレージとクリーンアップポリシー

| 変数名 | デフォルト値 | 説明 |
| --- | --- | --- |
| `POSTER_MEDIA_MAX_MB` | `1024` | `media/` の最大ディスク使用量（MB）。超過時は最終アクセスが最も古いものから自動削除（`0` で無制限） |
| `POSTER_MEDIA_TTL_SECONDS` | `0` | メディアの最大保持秒数。期限超過で自動クリーンアップ（`0` で無制限） |
| `POSTER_MEDIA_BURN_AFTER_READ_SECONDS` | `0` | 閲覧後自動消去：初回読み取り後 N 秒遅延してサーバー側元ファイルを削除 |

---

## 6. よくあるトラブルシューティング（FAQ）

### Q1：Docker 起動直後に終了し、`/data is not writable by uid 1000` と表示される
ホスト側の `./data` の所有者が `1000:1000` になっていません。`sudo chown -R 1000:1000 ./data` を実行してから再起動してください。

### Q2：クライアントがずっと「再接続中」のままになり、リアルタイム更新を受信できない
Nginx/OpenResty はデフォルトで `proxy_buffering on` と 60秒の読み取りタイムアウトが有効になっており、SSE がバッファリングされたり頻繁に切断されたりします。上記手順に従って `location = /api/app/stream` の `proxy_buffering` をオフにし、`proxy_read_timeout 3600s;` を設定してください。

### Q3：iOS プッシュが届かない、またはログに `BadDeviceToken` が出力される
1. デバイス登録環境を確認してください（Xcode Debug は Sandbox、TestFlight / App Store は Production）；
2. `POSTER_APNS_BUNDLE_ID` が iOS 側の実際の Bundle ID と完全に一致しているか確認してください；
3. `.p8` 秘密鍵の所有者が `1000:1000` で、パーミッションが `400` になっているか確認してください。

### Q4：渡した `blocks` の一部ブロックや HTML タグが表示されない
1. `gallery` や `markdown` をトップレベルに書いていないか確認してください（この2つにはトップレベル省略記法がなく、必ず `blocks` 配列内に入れる必要があります）；
2. `bilingual` の訳文・原文が両方空になっていないか、または `progress.percent` に誤ってブール値を渡していないか確認してください；
3. セキュリティホワイトリストでブロックされる `<script>` / `<iframe>` / `<svg>` や `position`/`url(` などの CSS を使用していないか確認してください；
4. `GET /api/app/messages/<id>`（`lite=1` なし）を直接照会して、格納時に正規化された結果を確認してください。

### Q5：現在のサーバーの正確なプロトコルコントラクトを確認するには？
`GET https://your-domain/api/v1/schema`（認証不要）へ直接リクエストすると、現在稼働中のバージョンからリアルタイムに出力された完全な `poster.push.v1` JSON コントラクトを取得できます。
