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

## ボトルネックが分からない時はプロファイラを有効活用する

### Xdebugのプロファイラ機能を利用する

yum でインストールした場合 `/etc/php.d/15-xdebug.ini` というファイルがあるので以下のように記載する。

```
zend_extension=xdebug.so
xdebug.profiler_enable = 1
xdebug.profiler_output_dir = /tmp/cachegrind
```

`/tmp/cachegrind` というディレクトリはどこでも良いがディレクトリを作成して書き込み権限を与えておく事。

`php -v` を実行して以下のように表示されていればXdebugが有効になっている。

```
PHP 7.2.3 (cli) (built: Feb 28 2018 08:56:32) ( NTS )
Copyright (c) 1997-2018 The PHP Group
Zend Engine v3.2.0, Copyright (c) 1998-2018 Zend Technologies
    with Zend OPcache v7.2.3, Copyright (c) 1999-2018, by Zend Technologies
    with Xdebug v2.6.0, Copyright (c) 2002-2018, by Derick Rethans
```

設定変更後は `php-fpm` や `nginx` の再起動が必要なので再起動する。

再起動後にHTTPリクエストを送るとサーバ側に以下のようなファイルが生成される。

```
[root@ip-192-1-1-23 cachegrind]# pwd
/tmp/cachegrind
[root@ip-192-1-1-23 cachegrind]# ls -la
合計 2532
drwxrwxrwx 2 root  root     4096  3月 25 21:52 .
drwxrwxrwt 6 root  root    40960  3月 25 21:50 ..
-rw-r--r-- 1 nginx nginx 2303350  3月 25 21:52 cachegrind.out.20546
-rw-r--r-- 1 nginx nginx  235512  3月 25 21:52 cachegrind.out.20546.0ac9bf
```

`qcachegrind` というツールで生成されたファイルを読み込む。

Macの場合は以下のコマンドでインストール可能。

```
brew install graphviz qt qcachegrind
```

`qcachegrind` を実行するとGUIが立ち上がるので、ファイルの読み込みを行うとプロファイル結果が確認出来る。

（参考）[XDebugとqcachegrindを使ってPHPアプリのパフォーマンスボトルネックを見つける](https://qiita.com/yudsuzuk/items/c3bafdceea77a8544e25)

### tideways/php-xhprof-extension

好みの問題かもしれないが `tideways` のほうがプロファイル結果を見やすい。

[こちら](https://tideways.io/profiler/xhprof-for-php7) の手順でインストールを行う。

プロファイル対象のファイルに以下のコードを挿入する必要がある。

```
// プロファイル開始
tideways_xhprof_enable(TIDEWAYS_XHPROF_FLAGS_MEMORY | TIDEWAYS_XHPROF_FLAGS_CPU);

// アプリケーションの処理

// プロファイル終了
$data = tideways_xhprof_disable();
file_put_contents(
    sys_get_temp_dir() . '/' . uniqid() . '.yourAppName.xhprof',
    serialize($data)
);
```

LaravelApplicationの場合は `public/index.php` の先頭に「プロファイル開始」のコードを入れ、同ファイルの最終行に「プロファイル終了」のコードを入れると良い。

`sys_get_temp_dir()` は `/tmp` を返す（AmazonLinuxの場合）

この場合は `/tmp` にプロファイル結果のファイルが出力される。

Web上で結果を確認したいので [xhprof](https://github.com/phacility/xhprof) をサーバにインストールする（普通にgit cloneでOK）

[xhprof](https://github.com/phacility/xhprof) のREADMEに書いてあるように `xhprof_html` をドキュメントルートに設定すればOK。

以下に nginxでの設定例を載せておく。（結構余計な設計も混ざっているので適宜削って下さい）

```
server {
    #--------------------
    # 基本設定
    #--------------------
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name localhost;

    # ドキュメントルートの設定
    root /opt/xhprof/xhprof_html;
    index index.html index.htm index.php;

    # アクセスログの設定
    access_log /var/log/nginx/xhprof_access.log;
    # エラーログの設定
    error_log /var/log/nginx/xhprof_error.log;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        try_files $uri = 404;
        include /etc/nginx/fastcgi_params;
        fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;

        fastcgi_index index.php;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;

        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATHINFO $fastcgi_path_info;
        fastcgi_param PATH_TRANSLATED $document_root$fastcgi_path_info;
    }

    error_page 404 /index.php;

    #--------------------
    # 静的ファイル設定
    #--------------------
    # 画像やCSSにはキャッシュの有効期限を設定＆アクセスログOFF
    location ~ \.(html|css|js|jpe?g|png|gif|svg|mpg|flv|swf)$ {
         expires 10d;
         access_log off;
         break;
    }

    # .gitや.htaccessにはアクセス禁止
    location ~ /\.(ht|git|svn) {
        deny all;
    }

    # faviconへのアクセスは記録しない
    location = /favicon.ico {
        access_log off;
        log_not_found off;
    }

    # robots.txtへのアクセスは記録しない
    location = /robots.txt {
        access_log off;
        log_not_found off;
    }
}
```

`/tmp` に `*.xhprof` ファイルがあればそれを自動的に読みとる。

このままでも最低限の用途としては十分だがコールスタックの様子を画像で見れるようにするとさらに便利なので以下のツールをインストールしておく。

```
yum install graphviz graphviz-gd
```

`[View Full Callgraph]` と書いてあるリンクをクリックすると以下のようにコールスタックの様子が画像で確認出来る。

※ 小さくて分かりにくいが赤くなっている部分がボトルネックである。

![calls](https://user-images.githubusercontent.com/11032365/37892003-55696d48-3111-11e8-8778-88ed90e4ec89.jpg)