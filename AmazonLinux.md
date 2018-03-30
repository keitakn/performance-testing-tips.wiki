# 利用しているバージョン

`Amazon Linux AMI 2017.09.1` を利用する。

# Linux kernelのチューニング

主にTCP/IP周りの設定を修正する。

`/etc/sysctl.conf` に以下の記述を追加する。

```
# オープン可能なファイル数上限
fs.file-max = 100000
# TIME_WAITのコネクションを安全に再利用する
net.ipv4.tcp_tw_reuse = 1
# 利用するポートの範囲を指定
net.ipv4.ip_local_port_range = 18000 65535
# RFC1337に準拠させる。
# TIME_WAIT状態のときにRSTを受信した場合、TIME_WAIT期間の終了を待たずにそのソケットをクローズする
net.ipv4.tcp_rfc1337 = 1
# FIN-WAIT2からTIME_WAITに遷移する時間の設定(秒)
net.ipv4.tcp_fin_timeout = 10
# TCP/IP が、既存の接続で応答されていないkeepalive・メッセージを再送する回数
net.ipv4.tcp_keepalive_probes = 5
# アイドルを無効化
net.ipv4.tcp_slow_start_after_idle = 0
# ソケット当たりのSYNを受け付けてACKを受け取っていない状態のコネクションの保持可能数
net.ipv4.tcp_max_syn_backlog = 4096
# TCPソケットが受け付けた接続要求を格納するキューの最大長
net.core.somaxconn = 65535
```

基本的には `TIME_WAIT` が大量発生しない為の設定。

`TIME_WAIT` 時間が長すぎると大量の `TIME_WAIT` がサーバを専有し新しいTCPコネクションが利用出来なくなってしまう。

`netstat -anp|grep TIME_WAIT` で一覧を確認してみると良い。

数だけ確認したければ `netstat -anp | grep TIME_WAIT|wc -l` とかで良い。

これらの設定は各環境によっても異なるので、それぞれの環境で最適解を求めていくしかない。

稀に参考記事で `net.ipv4.tcp_tw_recycle = 0` を設定している例が見られるが、このパラメータはデフォルトで0、及びLinux kernel
4.12で削除されているので、設定は不要。

# 参考
- [ぜんぶTIME_WAITのせいだ！](https://qiita.com/kuni-nakaji/items/c07004c7d9e5bb683bc2)
- [覚えておきたいカーネルパラメータの変更方法](https://qiita.com/masahixixi/items/14630b501d8fb8aee477)
- [net.ipv4.tcp_tw_recycle は廃止されました ― その危険性を理解する](https://qiita.com/tmshn/items/b49f1b51bfc472968b30)
- [Linuxカーネルのチューニング](https://gist.github.com/koudaiii/035120ed116ecf6f1b06)
- [EC2の基礎 パフォーマンスを100%引き出すオプション設定](https://www.slideshare.net/skikuchi/akibaaws-ec2-100)