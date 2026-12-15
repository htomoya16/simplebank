# 問い・疑問

自分で持った疑問と、メンターから出された問いを記録する。
解決したら答えの要点と根拠（コードの位置や資料）を書く。

## 未解決

### Phase 12 に先送り（Docker 関連）
- [ ] Dockerfile（golang:1.22）と go.mod（go 1.24）の組み合わせでビルドが失敗するのはなぜか → go の行は最低バージョンの指定で、公式イメージは GOTOOLCHAIN=local（途中まで説明済み）
- [ ] run ステージ（alpine）に Go が入っていないのに /app/main を実行できるのはなぜか
- [ ] app.env の DB 接続先は `localhost:5432` なのに、compose の api コンテナが postgres に接続できるのはなぜか（どの設定と、どの仕組みによるか）
- [ ] postgres には ports があり、redis にはない。api コンテナが redis に接続できるのはなぜか。WSL 上で `go run main.go` を実行した場合は接続できるか
- [ ] start.sh の `exec "$@"` を `"$@"` に変えると、`docker stop` の挙動はどう変わるか（PID 1 とシグナル）
- [ ] depends_on があるのに、なぜ wait-for.sh が必要なのか

## 解決済み

（まだなし）
