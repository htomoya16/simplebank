# Phase 0：システム全体の構成

## 構成図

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

## main.go の起動手順（main.go:42-80）

1. 設定を読み込む `util.LoadConfig(".")`
2. シグナルで終了する Context を作る `signal.NotifyContext`（:52）
3. DB コネクションプールを作る `pgxpool.New`（:55）
4. マイグレーションを自動実行する（:60）
5. errgroup で Processor / Gateway / gRPC を起動する（:70-74）
6. `waitGroup.Wait()` で終了を待つ

## 自分の理解（読んだ後に自分の言葉で書く）

-
