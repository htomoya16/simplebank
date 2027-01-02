# Phase 0 / テーマ1：アプリケーションの起動処理（main.go）

## このテーマの目的

サーバーはリクエストを処理する前に「設定を読む → 外部リソース（DB・Redis）を準備する → サーバーを起動する」という準備をする。
これは言語やフレームワークに関係なく共通の流れ。`main.go` はそれを上から順に書いたファイルなので、システム全体の目次として読める。

## 全体像

```text
                        ┌────────────────── simplebank プロセス ──────────────────┐
HTTP/JSON クライアント ──▶│ :8080  HTTP Gateway (grpc-gateway + CORS + HttpLogger)  │
                         │          └─ /swagger/ も配信                            │
                         │                 │ ネットワークを経由せず関数を直接呼ぶ    │
gRPC クライアント ───────▶│ :9090  gRPC Server (GrpcLogger interceptor)            │
                         │                 ▼                                      │
                         │          gapi.Server                                   │
                         │            │                  │                         │
                         │            ▼                  ▼                         │
                         │      db.Store(sqlc+pgx)  TaskDistributor ──┐ enqueue    │
                         │   Task Processor (Asynq) ◀─────────────────┘ dequeue    │
                         └────────┼───────────────────────────────────┼────────────┘
                                  ▼                                   ▼
                             PostgreSQL :5432                    Redis :6379
```

```text
main()
 ├─ [1] 設定を読む          app.env と環境変数（環境変数が優先）
 ├─ [1] ログの形式を決める   development → 色付き / それ以外 → JSON
 ├─ [2] シグナル用 ctx      SIGINT/SIGTERM を受けると ctx がキャンセルされる
 ├─ [3] DB プールを作る     この時点ではまだ接続しない（遅延接続）
 ├─ [3] マイグレーション     ここで初めて DB に接続する（lib/pq を使用）
 ├─ [3] Store を作る       インターフェースで包む → DI・モックに使う
 ├─ [4] Redis の準備       設定から接続先を取り、タスク登録側を作る
 └─ [5–6] 3 つを並行して起動し、終了を待つ
```

---

## ステップ0：import とプラグインの登録（main.go:3-34）

- `_ "..."` は**ブランク import**。名前は使わず、パッケージの `init()` を実行させるためだけに読み込む
- `init()` は `main()` より前に自動で実行される。ここでは次のものを登録している
  - `migrate/database/postgres`：`postgres://` の URL を処理するドライバー
  - `migrate/source/file`：`file://` の URL を処理するドライバー
  - `doc/statik`：バイナリに埋め込まれた Swagger のファイル
- **原理**：プラグイン登録。本体は具体的な実装を知らず、ドライバーが自分を登録する。Java の JDBC ドライバー登録（`Class.forName`、`ServiceLoader`）と同じ考え方

## ステップ1：設定の読み込みとログ（main.go:43-50, util/config.go）

- viper の流れ：`AddConfigPath(".")` → `SetConfigName("app")` → `SetConfigType("env")` → `AutomaticEnv()` → `ReadInConfig()` → `Unmarshal(&config)`
- **環境変数がファイルの値より優先される**。compose の `DB_SOURCE=...@postgres:5432` が app.env の `localhost` を上書きするので、コンテナから DB に接続できる
- Go の文法
  - 構造体タグ `` `mapstructure:"DB_SOURCE"` `` → ライブラリがリフレクションで読む（Java のアノテーションに近い）
  - 名前付き戻り値、何も付けない `return`
  - `&config`：Go は値渡しなので、中身を書き換えてもらうにはポインタを渡す
  - エラーは `(結果, error)` で返し、呼び出し側が `if err != nil` で確認する（例外はない）
- **原理**：設定を外部化し、環境ごとに上書きする（Twelve-Factor App の III. Config）。Spring Boot の外部化設定と同じ
- ログ：development なら人間向けの色付き、それ以外は JSON（構造化ログ → Phase 11）
- 注意点
  - `log.Fatal()` は `os.Exit(1)` を呼ぶので、`defer` は**実行されない**
  - viper：ファイルにないキーは、環境変数があっても `Unmarshal` に反映されない
  - app.env がないと起動しない（deploy.yml が Secrets Manager から app.env を作っているのはこのため）
  - パスワードなどの秘密情報が Git にコミットされている（学習用だから許されている）

## ステップ2：終了シグナルと Context（main.go:36-40, 52-53）

- OS シグナル：`SIGINT` は Ctrl+C、`SIGTERM` は docker stop や Kubernetes による停止
- Context：キャンセルの合図と期限を関数から関数へ受け渡す Go の仕組み。キャンセルされると `ctx.Done()` が閉じる
- `signal.NotifyContext`：シグナルを受けると ctx がキャンセルされる。`defer stop()` で監視を解除する
- **原理**：Graceful Shutdown の入り口（Spring Boot では `server.shutdown=graceful`）
- 細かい点：Unix では `os.Interrupt` と `SIGINT` は同じシグナルなので、リストに重複がある（動作に影響はない）

## ステップ3：DB のコネクションプール・マイグレーション・Store（main.go:55-62, 82-93）

- コネクションプール：DB への接続は重い処理なので、作った接続を使い回す（Java の HikariCP に相当）
  - pgx v5 の `pgxpool.New` は**接続しない**（遅延接続）。そのため `"cannot connect to db"` は主に接続文字列の書式エラーのときに出る
  - プールの設定はすべてデフォルト
- マイグレーション：`db/migration/` の SQL を順に適用する。適用済みかどうかは `schema_migrations` テーブルで管理する。`ErrNoChange` はエラーとして扱わない
  - migrate は内部で `lib/pq` を使うので、pgx のプールとは別の接続で実行される
  - 起動時に自動でマイグレーションすると、複数台を同時に起動したときに全台が実行しようとする（ロックで直列化される）。大規模なサービスでは、デプロイ手順の独立したステップにすることが多い
- Store：`NewStore` は**インターフェース** `Store` を返す
  - Go のインターフェースは暗黙的に満たされる（`implements` を書かない）。`Querier` の埋め込みはインターフェースの合成
  - 目的：テストでモック（`db/mock/store.go`）に差し替えられるようにする → 依存性注入（DI）。Go では main.go で手作業で組み立てる

## ステップ4：Redis と TaskDistributor

- `redisOpt` は Redis の接続設定。`NewRedisTaskDistributor` が Asynq クライアントを作り、API が確認メールなどのタスクを Redis のキューに登録できるようにする。

## ステップ5：errgroup による並行起動

- `waitGroup.Go` には HTTP と gRPC の受付を行う関数が2つ、ワーカー・HTTP・gRPC の停止処理を行う関数が3つ登録される。ワーカー本体は Asynq の `Start()` が起動する。
- 登録した関数がエラーを返すと Context がキャンセルされる。`Wait()` は登録した関数がすべて戻るまで待ち、最初のエラーを返す。

## ステップ6：Ctrl+C から停止までの流れ

- `SIGINT` でシグナル用 Context と、それを親に持つ `errgroup` の Context がキャンセルされる。`<-ctx.Done()` で待っていた3つの関数が各コンポーネントを停止する。
- すべての関数が戻ると `Wait()` が戻る。正常終了では `main()` の最後に `defer stop()` がシグナル監視を解除する。

---

## 自分の理解・メモ

-
