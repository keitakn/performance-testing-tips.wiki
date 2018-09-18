# [WIP] 現在執筆中です。

特に重要なパラメータ。（`pm = dynamic` を設定している事が前提）

- `pm.max_children // 同時に処理できるリクエストの最大数`
- `pm.start_servers // 起動時に作成される子プロセスの数`
- `pm.min_spare_servers // アイドル状態のサーバープロセス数の最小値`
- `pm.max_spare_servers // アイドル状態のサーバープロセス数の最大値`
- `pm.max_requests // 各子プロセスが、再起動するまでに実行するリクエスト数`

`pm.max_requests` はメモリリーク対策として設定する意味あいが強い。

# 参考記事
- [php-fpmを使ってphpを快適にfastcgiで実行する](https://qiita.com/kite_999/items/434188f77b19c3aa4a0e)