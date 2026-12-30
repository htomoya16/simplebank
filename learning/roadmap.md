# 学習ロードマップ（Simple Bank）

元のロードマップを、実際のコードと照らし合わせて修正したものです。
各 Phase の詳細な学習項目は元の計画書に従います。ここには **順序・リポジトリとの対応・修正点** だけを書きます。

## 前提：現在の実行経路（master）

- `main.go` が 1 つのプロセス内で次の 3 つを起動する
  - gRPC Server（:9090）
  - HTTP Gateway（:8080、grpc-gateway + CORS + Swagger）
  - Asynq Task Processor（Redis）
- gRPC と Gateway が公開しているのはユーザー系の 4 つの RPC だけ（CreateUser / UpdateUser / LoginUser / VerifyEmail）
- 口座・送金・トークン更新は Gin（`api/`）にしか実装がない。`runGinServer`（main.go:261）は未使用

## 順序（修正後）

| 順 | Phase | 主な題材 | 備考 |
|---|---|---|---|
| 1 | Phase 0 環境・全体像 | main.go, config | **方針変更（12/16）**：Docker は起動の道具として使うだけにする。仕組みの学習は Phase 12 へ |
| 2 | Phase 1 HTTP・REST | api/（Gin）→ Gateway の経路と比較 | Gin は教材としての実装。実行経路との違いを明確にする |
| 3 | Phase 2 DB・SQL | migration, query, sqlc, pgxpool | EXPLAIN は psql で手を動かして確認する |
| 4 | Phase 3 トランザクション ★重点 | exec_tx.go, tx_transfer.go, store_test.go | 実験は「store_test.go」と「psql を 2 つ開いた手動 Tx」が中心 |
| 5 | Phase 4 並行処理 | store_test.go, main.go, worker | |
| 6 | Phase 9 の一部：Graceful Shutdown | main.go（signal → ctx → errgroup） | **移動**：Phase 4 と同じコードを読むため |
| 7 | Phase 5 認証・認可 | api/token,middleware, token/, gapi/authorization | Cookie・CSRF・レートリミットは発展学習 |
| 8 | Phase 6 gRPC | proto/, gapi/, pb/ | |
| 9 | Phase 7 非同期処理 | worker/, tx_create_user.go | **事前に**メールが外部へ送信されないようにする方法を決める |
| 10 | Phase 8 テスト | *_test.go, mock/ | 各 Phase でも並行してテストを読む |
| 11 | Phase 9 信頼性（残り） | main.go, worker | ヘルスチェック・Circuit Breaker は発展学習 |
| 12 | Phase 10 性能 | インデックスのみ実装あり | 大半は発展学習（小さな検証コードを書く） |
| 13 | Phase 11 観測性 | gapi/logger.go, worker/logger.go | メトリクス・トレースは発展学習 |
| 14 | Phase 12 インフラ | Dockerfile, .github/workflows, eks/ | AWS は読むだけ |
| 15 | Phase 13 設計 | Store interface, DI, mock | |

## リポジトリに実装がないもの（発展学習）

- 分離レベルの明示的な指定、楽観ロック、冪等キー
- Cookie、CSRF 対策、レートリミット、ブルートフォース対策
- TLS、gRPC ストリーミング
- Transactional Outbox、DLQ の運用
- ヘルスチェック、Circuit Breaker、明示的なタイムアウト
- キャッシュ、pprof、負荷試験
- リクエスト ID、メトリクス、分散トレーシング

## 先送りしたテーマ

| テーマ | 先送り先 | 経緯 |
|---|---|---|
| run ステージ（alpine）に Go がないのに実行できる理由（マルチステージビルド） | Phase 12 | Docker の仕組みは後回しにした |
| compose のサービス名で名前解決できる仕組み（Docker の内部 DNS） | Phase 12 | 同上 |
| redis に ports がないのに api コンテナから接続できる理由 | Phase 12 | 同上 |
| start.sh の `exec "$@"` と PID 1、シグナル | Phase 9 / 12 | 同上 |
| depends_on と wait-for.sh の違い（起動順序と準備完了の違い） | Phase 9 / 12 | 同上 |

## 既知の注意点（コードを確認して判明したもの）

- Dockerfile は `golang:1.22`、go.mod は `go 1.24` → ビルドが失敗する可能性がある（要検証）
- app.env に Gmail のアプリパスワードらしき値がコミットされている。CreateUser を実行すると実際にメールが送信される
- wait-for.sh が待つのは postgres だけ（redis は待たない）
- ライブラリが古い（gin 1.7.7, grpc 1.45, golang/mock はアーカイブ済み）
