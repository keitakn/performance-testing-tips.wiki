# [WIP] 現在執筆中です。

# パフォーマンスチューニング

性能試験前に最低限以下の対応は行っておく。

## `APP_ENV` には `production` を設定しておく
## `APP_DEBUG` に `false`

これらの設定がこれ以外だとフレームワークの性能を十分に出しきれないので忘れずに行っておく。

`.env` の値を以下のように書き換えておけばOK。

```
APP_ENV=production
APP_DEBUG=false
```

## routeのCache化

プロジェクトルートで `php artisan route:cache` を実行する。

ただしルーティングの書き方によっては使えない場合があるので注意。

（参考）[Laravel を高速化というか最適化する](http://localdisk.hatenablog.com/entry/2015/12/05/202228)


## `X-RateLimit-Limit` を多めに設定しておく

初期設定では `X-RateLimit-Limit` が設定されており、同一IPからこの数値を超えるリクエストがあった場合は [429 Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4) というエラーが返却されるようになる。

```
HTTP/2 200
Server: nginx/1.12.1
Content-Type: application/json
X-Request-Id: 8cffa6c1-2781-4ef2-bbac-ab46b2cd196e
Cache-Control: no-cache, private
Date: Sun, 25 Mar 2018 10:46:53 GMT
X-RateLimit-Limit: 60
X-RateLimit-Remaining:59
```

`X-RateLimit-Remaining` はリクエスト回数があと何回残っているかを表す。

初期状態では1分間に60回までのリクエストしか許容しない設定になっている。

性能試験の目的の1つにボトルネックを特定するというものがある。

その為、試験時にはこの設定は邪魔になるので、多めの値を設定しておきたい。

Laravel5.5では `app/Http/Kernel.php` の以下の記述を変えればOK。

```
        // 変更前
        'api' => [
            'throttle:60,1',
            'bindings',
        ],
        // 変更後
        'api' => [
            'throttle:600000,1',
            'bindings',
        ],
```

上記の例では1分間に600000回のリクエスト（1秒間に1000回）を受け付けるように変更した。

```
HTTP/2 200
Server: nginx/1.12.1
Content-Type: application/json
X-Request-Id: 8cffa6c1-2781-4ef2-bbac-ab46b2cd196e
Cache-Control: no-cache, private
Date: Sun, 25 Mar 2018 10:46:53 GMT
X-RateLimit-Limit: 600000
X-RateLimit-Remaining: 599999
```

実際、本番運用時では1つのクライアントからこのような大量なリクエストが来る事はないので（あったとしたらそれは何らかの攻撃）負荷試験終了後は最適な値に戻しておくのを忘れずに。