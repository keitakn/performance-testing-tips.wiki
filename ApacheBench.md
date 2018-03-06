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

# SSL/TLSのサーバに対するテスト

まだ詳しくは試していないが以下のエラーが出て試験する事が出来なかった。

```
routines:SSL23_GET_SERVER_HELLO:sslv3 alert handshake failure:s23_clnt.c:769:
SSL handshake failed (1).
```

`abs` コマンドなるものがあるらしいが私の環境ではインストールされていなかった。

これは解決方法が分かり次第追記する。

# 参考URL
- [Apache Benchの結果の見方](https://qiita.com/nnmr/items/2be82691e19da261c4e4)
- [Apache Benchでサクッと性能テスト])(https://qiita.com/halpas/items/a75bb2c9fcf5c67e8057)
- [Apache BenchでApacheの性能を測る](http://engineersideline.com/debian-gnu-linux%E3%81%A7linux%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E6%A7%8B%E7%AF%89/debian%E3%81%AE%E3%83%87%E3%83%BC%E3%83%A2%E3%83%B3%E3%81%AE%E8%A8%AD%E5%AE%9A/apache-bench%E3%81%A7apache%E3%81%AE%E6%80%A7%E8%83%BD%E3%82%92%E6%B8%AC%E3%82%8B/)