# 学習進捗

状態の定義は [README.md](README.md#状態の定義) を参照。

## 📍 現在地

- **Phase 0 / テーマ1「アプリケーションの起動処理（main.go）」**
- ステップ5「errgroup による並行起動」の質疑を経て、ステップ6「Ctrl+C から停止までの流れ」に入った。[2027-01-03 のログ](daily/2027-01-03.md)
- 次はステップ6の質疑。終了の合図を受け取ってから、各処理が停止し `main()` が戻るまでをたどる。

## Phase 0：システム全体の把握・開発環境

### テーマ1：アプリケーションの起動処理（main.go）→ [ノート](notes/p0-01-startup.md)

| # | ステップ | 対象 | 状態 |
|---|---|---|---|
| 0 | import とプラグインの登録（ブランク import / init） | `main.go` の `import` | 学習中（振り返り済み） |
| 1 | 設定の読み込み（Viper）とログ | `main.go` の `main`、`util/config.go` | 学習中（振り返り済み） |
| 2 | 終了シグナルと Context | `main.go` の `interruptSignals`、`signal.NotifyContext` | 学習中（振り返りと質疑済み） |
| 3 | DB のコネクションプール・マイグレーション・Store | `main.go` の `pgxpool.New`、`runDBMigration`、`db/sqlc/store.go` | 学習中（振り返りと質疑済み） |
| 4 | Redis と TaskDistributor | `main.go` の `redisOpt`、`worker/distributor.go` | 学習中（説明と質疑済み） |
| 5 | errgroup による 3 つのコンポーネントの並行起動 | `main.go` の `errgroup.WithContext`、各 `run...` 関数 | 学習中（説明と質疑済み） |
| 6 | Ctrl+C から各サーバーが停止するまでの流れ | `main.go` の各 `ctx.Done()`、`Wait`、`defer stop()` | 学習中（説明開始） |

### テーマ2以降（予定）

| テーマ | 状態 |
|---|---|
| ディレクトリ構成と各パッケージの役割 | 未学習 |
| ローカル環境の起動とテストの実行 | 学習中（ビルド完了、起動の確認待ち） |

※ Docker の仕組み（イメージ、ネットワーク、ボリュームなど）は Phase 12 に先送りした。

## 全体

| Phase | 状態 |
|---|---|
| 0 環境・全体像 | 学習中 |
| 1 HTTP・REST | 未学習 |
| 2 DB・SQL | 未学習 |
| 3 トランザクション | 未学習 |
| 4 並行処理 | 未学習 |
| 5 認証・認可 | 未学習 |
| 6 gRPC | 未学習 |
| 7 非同期処理 | 未学習 |
| 8 テスト | 未学習 |
| 9 信頼性 | 未学習 |
| 10 性能 | 未学習 |
| 11 観測性 | 未学習 |
| 12 インフラ | 未学習 |
| 13 設計 | 未学習 |
