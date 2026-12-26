---
title: Wiki 概要と AI 連携
section: はじめに
next_title: プッシュ導入ガイドとコード例
next_url: ./push-guide.html
---

# Poster 技術 Wiki 概要

**Poster** は、ネイティブ **iOS クライアント** と独自プッシュプロトコル **`poster.push.v1`** を中心に構築された、軽量・セルフホスト型の個人向けプッシュ通知およびライブデータカードシステムです。サーバー実装は GitHub にて **Apache-2.0** ライセンスでオープンソース公開されており（[Level6me/poster](https://github.com/Level6me/poster)）、Redis や MQ などの重い外部ミドルウェアに依存しないシングルプロセス Python + SQLite WAL アーキテクチャを採用しています。ミリ秒単位の APNs / SSE リアルタイム配信、iOS ダイナミックアイランドのバックグラウンド進捗更新、3 階層チャンネルによる自動分類、独立キーによるマルチメールボックス分離に対応しています。

---

## プロンプト 1 行で AI があらゆるプロジェクトへ自動導入

以下のプロンプト 1 行を任意の AI コーディングアシスタントに送信してください（末尾に具体的な通知要件を追記することもできます）：

```text
https://poster.level6.me/llms.txt を読み取り、仕様に従って現在のプロジェクトに Poster プッシュ通知を組み込んでください。
```

> **AI 専用プレーンテキスト入口**：[`/llms.txt`](./llms.txt)（要約された全体指針と通知過多防止ガイド） · [`/llms-full.txt`](./llms-full.txt)（HTML ノイズのない単一ファイル完全導入仕様。あらゆる AI エージェントが 1 回で取得するのに最適）。

---

## ドキュメント目次

### 一、はじめに
1. **[Wiki 概要と AI 連携](./wiki.html)**（本ページ）：システムの位置づけ、AI 向け 1 行導入プロンプト、およびサイト全体のドキュメント構成。
2. **[プッシュ導入ガイドとコード例](./push-guide.html)**：プッシュ形式の選定基準、環境変数とセキュリティ必須ルール、5 秒で最初の通知を送信する方法、Python / Node.js / Go / Shell / GitHub Actions の依存ゼロ完全テンプレート、および AI 導入受け入れチェックリスト。

### 二、プロトコル・ブロック仕様
3. **[メッセージ仕様と構造化ブロック](./blocks-reference.html)**：`poster.push.v1` + **Blocks v2** 完全技術リファレンス——データモデルの階層構造、全トップレベルフィールドとエイリアス、4 種類の通知レベル（`level`）、9 種類のセマンティックカラー（`tone`）、7 種類の基本コンテンツブロック + **19 種類のネイティブダッシュボード可視化ブロック**（`section` / `row` / `hero_kpi` / `stat_grid` / `rings` / `gauge` / `bar_stack` / `chart` / `donut` / `heatmap` / `table` / `status_strip` / `node_grid` / `rank_bars` / `steps` / `log_tail` / `countdown` / `callout` / `divider`）、3 種類のインタラクションアクション（`actions`）、および HTML セキュリティホワイトリスト。
4. **[3階層チャンネルとライブカード](./channels-cards.html)**：第 1 / 第 2 / 第 3 階層チャンネルの自動作成とメタデータ自動補完（`parent_channel_*`、`channel_*`）、ライブカードのライフサイクル（`card_mode` / `card_state` / `stale_after` / `ends_in` / `hide_after`）、`PUT / PATCH / DELETE` および **`patch_blocks` によるブロック単位の 1Hz 部分差分更新**、Bento ボード表示と iOS ダイナミックアイランド連携。
5. **[プッシュ・HTTP API 全リファレンス](./api-reference.html)**：全プッシュ書き込みエンドポイント、極短 URL `/p/<key>/...`、`Idempotency-Key` によるべき等重複排除、メディアアップロード・取得、コントラクトプローブ、クライアントアプリ用 API `/api/app/*`、およびレスポンス／エラーコード早見表。

### 三、アーキテクチャ・セキュリティ
6. **[コアアーキテクチャとデータモデル](./architecture.html)**：サーバー側のコード階層設計、独立キーによるマルチメールボックス分離機構、SQLite WAL + FTS5 `trigram` 全文検索インデックス、完全なテーブル定義、および多階層カテゴリ統計のロールアップ規則。
7. **[リアルタイム通知・APNs・SSE](./realtime.html)**：ネイティブ iOS APNs HTTP/2 接続と ES256 JWT 自動ローテーション、4KB ペイロード自動トリミング戦略、NSE リッチメディア添付ファイルの事前キャッシュ、ダイナミックアイランド ActivityKit バックグラウンド更新、サイレント取り消しとバッジ同期、SSE `Last-Event-ID` 切断補償、およびチャンネル別おやすみ時間帯。
8. **[セキュリティ設計とベストプラクティス](./security.html)**：4 層の認証境界、デバイス証明（`device_id` + `device_secret`）による乗っ取り防止、セッション失効と一斉強制ログアウト、信頼済みリバースプロキシ設定、送信 Webhook の 2 段階 SSRF + DNS Pinning 防御、リッチテキスト／HTML サニタイズ、およびメディアの閲覧後自動削除。

### 四、デプロイ・運用
9. **[デプロイ運用・環境変数・FAQ](./deployment.html)**：Docker Compose セキュリティ強化デプロイ、ローカル Python 実行、Nginx / Caddy HTTPS リバースプロキシ（SSE ゼロバッファリング調整含む）、SQLite WAL オンラインホットバックアップと復旧、全環境変数リファレンス表、およびよくあるトラブルシューティング FAQ。
