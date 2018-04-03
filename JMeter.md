# 　インストール

## `Amazon Linux AMI 2017.09.1` の場合

### Java8をインストールし使える状態にする

事前準備として下記のようにJavaのバージョンが7系なので8系にバージョンアップしておく。

```
$ java -version

java version "1.7.0_161"
```

`sudo yum install java-1.8.0-openjdk.x86_64 java-1.8.0-openjdk-devel.x86_64` を実行してインストールを行う。

`sudo alternatives --config java` を実行する。

```
2 プログラムがあり 'java' を提供します。

  選択       コマンド
-----------------------------------------------
*+ 1           /usr/lib/jvm/jre-1.7.0-openjdk.x86_64/bin/java
   2           /usr/lib/jvm/jre-1.8.0-openjdk.x86_64/bin/java

Enter を押して現在の選択 [+] を保持するか、選択番号を入力します:
```

"2" を選択する。

`java -version` を実行するとopenjdkのバージョンが1.8系に切り替わっている事を確認出来る。

```
openjdk version "1.8.0_161"
OpenJDK Runtime Environment (build 1.8.0_161-b14)
OpenJDK 64-Bit Server VM (build 25.161-b14, mixed mode)
```

### JMeterのインストール

rootユーザーで作業を行う。

[公式サイト](http://jmeter.apache.org/download_jmeter.cgi) からBinariesをDownloadする。

```
cd /opt
curl -O http://ftp.kddilabs.jp/infosystems/apache//jmeter/binaries/apache-jmeter-4.0.tgz
tar xvzf apache-jmeter-4.0.tgz
mv apache-jmeter-4.0 apache-jmeter
```

```
[root@ip-10-0-0-98 ~]# echo 'export PATH=$PATH:/opt/apache-jmeter/bin/' >> /etc/profile.d/jmeter.sh
[root@ip-10-0-0-98 ~]# cat /etc/profile.d/jmeter.sh
export PATH=$PATH:/opt/apache-jmeter/bin/
[root@ip-10-0-0-98 ~]# source /etc/profile.d/jmeter.sh
```

# 注意点

## 負荷クライアント側でDNSキャッシュを無効化する

古いバージョンのJMeterだと起動scriptを修正している例を見かけるが、バージョン `4.0` で確認では `[JMeterインストールディレクトリ]/bin/jmeter.properties` に以下を追記しておけばOK。

```
sun.net.inetaddr.ttl=0
sun.net.inetaddr.negative.ttl=0
```

[Amazon EC2から負荷テストを行うときの落とし穴と対策](https://dev.classmethod.jp/cloud/pitfalls-and-steps-loadtesting-on-ec2/) という記事が参考になった。

それから余談だが ELB、ALB、NLB 等のロードバランサーを挟んで試験を行う場合は 各AZ毎に均等にインスタンスを配置しないと特定のサーバにアクセスが偏る現象が発生した。

# 参考記事
- [Jmeterを使用した負荷試験でのちょっとした注意点](https://www.skyarch.net/blog/?p=5492)
- [JMeter の利用方法(4) – タイマによるスループットの制限方法](https://keis-software.com/2013/11/11/jmeter-%E3%81%AE%E5%88%A9%E7%94%A8%E6%96%B9%E6%B3%954-%E3%82%BF%E3%82%A4%E3%83%9E%E3%81%AB%E3%82%88%E3%82%8B%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%97%E3%83%83%E3%83%88%E3%81%AE%E5%88%B6/)
- [JMeter でレスポンスデータを利用した負荷試験](http://tokyo.supersoftware.co.jp/code/5691)