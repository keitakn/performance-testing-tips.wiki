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