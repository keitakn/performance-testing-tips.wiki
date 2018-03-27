# [WIP] 現在執筆中です

障害試験についても記載しておく。
https://dev.classmethod.jp/cloud/aws/recovery-test-aurora/

# テストデータ投入時の注意点

テストデータを入れようとすると以下のエラーが発生する場合がある。

`ERROR 2013 (HY000) at line 71: Lost connection to MySQL server during query`

大量のデータを一気にインポートしようとするとこのような結果になる。

一時的に `wait_timeout` や `max_allowed_packet` 等を見直す必要がある。

参考記事があるのでいくつか記載しておく。

- [Amazon RDS MySQL DB インスタンスへの接続時に発生する「MySQL server has gone away」エラーの解決方法を教えてください。](https://aws.amazon.com/jp/premiumsupport/knowledge-center/rds-sql-server-gone-away/)
- [MySQLである程度大きいダンプファイルのインポートを行った際のERROR 2013 (HY000) at line : Lost connection to MySQL server during queryエラーの解決策](https://qiita.com/shy_azusa/items/9f6ba519cfda626db52b)
- [MySQL で Lost connection to MySQL server during query エラーが出た場合](https://obel.hatenablog.jp/entry/20170219/1487486892)

取り急ぎデータを入れたいだけなら、以下のパラメータを全て設定出来る最大値にしておけば良い。

- connect_timeout
- interactive_timeout
- max_allowed_packet
- net_read_timeout
- net_write_timeout
- wait_timeout

データの投入が終わったら値を元に戻すのを忘れないように。

# max_connectionsの設定

AmazonAuroraの場合は初期設定で以下のようになっている。

`GREATEST({log(DBInstanceClassMemory/805306368)*45},{log(DBInstanceClassMemory/8187281408)*1000})`

`db.t2.small` のような安いインスタンスだと下記のように45が初期値になっている。

```
mysql> SHOW VARIABLES LIKE '%max_connections%';
+------------------------------+-------+
| Variable_name                | Value |
+------------------------------+-------+
| aurora_max_connections_limit | 16000 |
| max_connections              | 45    |
+------------------------------+-------+
2 rows in set (0.01 sec)
```

さすがに45とかだと心ともないので、実際の目標値に合わせて調整していく必要がある。

増やしすぎるとメモリを使いすぎる危険性もあるので試験をしながら最適値を探していくしかない。

# 参考資料

- [[Aurora事例祭り]Amazon Aurora を使いこなすためのベストプラクティス](https://www.slideshare.net/AmazonWebServicesJapan/auroraamazon-aurora)
- [Amazon Auroraを始めるためのパラメータ資料](http://blog.father.gedow.net/2016/05/23/amazon-aurora-parameter/)