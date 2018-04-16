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

## その他やっておいたほうが良い設定

`[JMeterインストールディレクトリ]/bin/jmeter.properties` の以下の記述を変更する。

```
# languageとlocaleを変更
language=ja
locales.add=ja
# ログファイル名を変更（日時単位）
jmeter.save.saveservice.timestamp_format=yyyy/MM/dd HH:mm:ss.SSS
# ソケット枯渇を防ぐため、TCP/IPのTTLを0に
httpclient4.time_to_live=0
# エンコーディングをUTF-8に変更
sampleresult.default.encoding=UTF-8
```

## master、slave構成を作る
JMeterはmaster、slave構成を取る事が出来る。

これにより1台では作り出す事が難しい高負荷な試験も可能になる。

AWSで利用する前提で構築手順を記載する。

### JMeter用のセキュリティグループを作成する

インバウンドで以下のポートを許可する。

- 1099（JMeterの待ち受け用）
- 30000-60000（RMI通信用）

インバウンドのソース（送信元）には自身のセキュリティグループIDを入れておけば良い。

例えば↓のような感じ。

![jmeter-security-group](https://user-images.githubusercontent.com/11032365/38467041-a41f05a4-3b6d-11e8-9337-d03258542f67.png)

もしこれでも起動しない場合は下記のように全ポートを開放してみる。

![jmeter-security-group2](https://user-images.githubusercontent.com/11032365/38470985-dc37cfa6-3ba5-11e8-882f-e2188f26091e.png)

ただしセキュリティ的に非常に危険なので、やる場合は必ずセキュリティグループでJMeter間の通信のみ許可する形を取る事。

### slaveサーバの構築

この資料に記載してある `JMeterのインストール` と同様の手順で構築を行う。

`負荷クライアント側でDNSキャッシュを無効化する` 設定も忘れずに行っておく事。

`/opt/apache-jmeter/bin/jmeter.properties` に以下の記述を追加する

```
remote_hosts=192.1.0.74
server_port=1099
```

`192.1.0.74` の部分はslaveサーバ自身のローカルIPを入れて下さい。

公式に載っている下記の手順を実行する。（これが必要になったのはバージョン4.0から）

※以下は公式サイトから抜粋。

http://jmeter.apache.org/usermanual/remote-test.html#setup_ssl

>Since JMeter 4.0 the default transport mechanism for RMI will use SSL. SSL needs keys and certificates to work. You will have to create those keys yourself.

>The simplest setup is to use one key/cert pair for all JMeter servers and clients you want to connect. JMeter comes with a script to generate a keystore that contains one key (and its corresponding certificate) named rmi. The script is located in the bin directory and is available for Windows systems (called bin/create-rmi-keystore.bat) and Unix like systems (called bin/create-rmi-keystore.sh). It will generate a key-pair, that is valid for seven days, with a default passphrase of value 'changeit'. It is advised to call it from inside the bin directory.

When you run the script, it will ask you some questions about some names it will embed in the certificate. You can type in whatever you want, as long the keystore tool accepts it. That value has to match the property server.rmi.ssl.keystore.alias, which defaults to rmi. A sample session to create the keystore is shown below.

```
$ cd jmeter/bin
$ ./create-rmi-keystore.sh
What is your first and last name?
  [Unknown]:  rmi
What is the name of your organizational unit?
  [Unknown]:  My unit name
What is the name of your organization?
  [Unknown]:  My organisation name
What is the name of your City or Locality?
  [Unknown]:  Your City
What is the name of your State or Province?
  [Unknown]:  Your State
What is the two-letter country code for this unit?
  [Unknown]:  XY
Is CN=rmi, OU=My unit name, O=My organisation name, L=Your City, ST=Your State, C=XY correct?
  [no]:  yes

Copy the generated rmi_keystore.jks to jmeter/bin folder or reference it in property 'server.rmi.ssl.keystore.file'
```

>The defaults settings for RMI should work with this setup. Copy the file bin/rmi_keystore.jks to every JMeter server and client you want to use for your distributed testing setup.

`rmi_keystore.jks` というファイルが生成されるので、これを利用する全てのJMeterサーバに転送する。

なお、`rmi_keystore.jks`の有効期限は7日間なので、7日後に再度作成する必要がある。

### slaveサーバでの実行方法

masterサーバ上で以下のように実行する。

```
jmeter -n -t jmeter/scenario/registration.jmx -l log.jtl -e -o report -r
```

`-r` がポイント。これを付ける事で繋がっている全てのslaveサーバを利用してリクエストが行われる事になる。

# 参考記事
- [Jmeterを使用した負荷試験でのちょっとした注意点](https://www.skyarch.net/blog/?p=5492)
- [JMeter の利用方法(4) – タイマによるスループットの制限方法](https://keis-software.com/2013/11/11/jmeter-%E3%81%AE%E5%88%A9%E7%94%A8%E6%96%B9%E6%B3%954-%E3%82%BF%E3%82%A4%E3%83%9E%E3%81%AB%E3%82%88%E3%82%8B%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%97%E3%83%83%E3%83%88%E3%81%AE%E5%88%B6/)
- [JMeter でレスポンスデータを利用した負荷試験](http://tokyo.supersoftware.co.jp/code/5691)