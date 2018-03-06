# インストール

## `Amazon Linux AMI 2017.09.1` の場合

Apacheをインストールすれば良いので、 `yum install httpd httpd-devel` を実行すれば良い。

# 基本的な使い方

`ab -c [同時リクエスト数] -n [総リクエスト数] [URL]`

`-c` 　に渡す「同時リクエスト数」は同時に接続を行うクライアントの数だと思えば良い。

`ab -c 1 -n 1 http://192.0.151.144/` のように利用する。

# オプション

`ab -h` でオプションを確認出来る。

私の場合は試験中 KeepAliveを有効にする `-k` オプションを利用していた。

`ab -c 10 -n 10 -k http://192.0.151.144/v1/health-checks`

# 試験結果の見方

主に見ておくべき項目を抜粋して記載する。

## Time taken for tests

テストにかかった時間、低ければ低いほど良い。

## Failed requests

失敗したリクエスト数、低ければ低いほど良い。

## Requests per second

1秒で処理出来るリクエスト数。

高ければそれだけ多くのリクエストを処理出来る。

## Non-2xx responses

レスポンスHTTPステータスコードで2XX系以外がレスポンスされた数。

0の場合はこの項目自体が表示されない。

## Time per request

2つ表示されているが、上に表示されているのがトータルでかかった時間で下に表示されているのが1リクエストあたりの処理時間。

数値が低いほうが望ましい。

```
Time per request:       306.867 [ms] (mean)
Time per request:       30.687 [ms] (mean, across all concurrent requests)
```