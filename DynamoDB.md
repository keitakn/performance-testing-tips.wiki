# パフォーマンスチューニング

## キャパシティーユニット

キャパシティーユニットの調整は必須。

デフォルトだと16rps程度の負荷でErrorが多発するので実用に耐えるのは厳しい。

パフォーマンステスト中に見る項目としては以下のようにキャパシティユニットが設定値を超えていないか常に確認しておく必要がある。

以下のグラフはAWSのコンソールから確認が出来るので、試験を行っている最中は監視しておく事。

![dynamodbcapacity](https://user-images.githubusercontent.com/11032365/37393506-9c1f3c60-27b4-11e8-89f9-584796f68d43.png)

キャパシティーユニットの数字は高く設定すればそれに合わせて利用料金も上がる仕組み。

一応リリース後でも変更する事は可能なので、リリース後実測値に合わせて適切なパラメータに調整しておく事が必要。（ただしギリギリを狙いすぎるのは危険）

## キャパシティの消費について

まず大前提としてホットパーティションというアンチパターンを避ける事。

※ 詳しくは [コンセプトから学ぶAmazon DynamoDB【複合キーテーブル篇】](https://dev.classmethod.jp/cloud/aws/conceptual-learning-about-dynamodb-composite-key/) を参照。

ある程度のデータ量になってくると、特定のパーティションだけにアクセス集中した時、キャパシティの消費が早くなってしまうので設定した値より性能が出ない現象が発生してしまう。

範囲検索が必要なテーブルは慎重に設計する。

例え設計がまともでも性能試験の際に同じユーザーIDを使いまわして高負荷をかけるとホットパーティションが発生してしまうので、ユーザーID等は実際の同時接続数に近い分だけ用意しておく事。（JMeterの場合は `CSV DATA Set Config` とか `Random Variable` を使うと実現可能）

# 参考記事
- [DynamoDB のベストプラクティス テーブルのベストプラクティス](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/GuidelinesForTables.html)
- [DynamoDBの料金を最適化しよう【初級編】](https://dev.classmethod.jp/cloud/aws/optimize-costs-of-dynamodb/)
- [コンセプトから学ぶAmazon DynamoDB【複合キーテーブル篇】](https://dev.classmethod.jp/cloud/aws/conceptual-learning-about-dynamodb-composite-key/)
- [DynamoDB ベストプラクティス](https://qiita.com/inouet/items/bcf9467a65b27c362ecf)

## 読み込み性能

試験はAPI GatewayからLambdaを実行しLambda関数の中でDynamoDBを呼び出した形で実装。（言語はNode.js 6.10のランタイムを使用）

HTTPリクエストを送る攻撃用クライアントはパブリックIPを持つEC2インスタンスを用意。

### スレッド数（同時接続ユーザー） 60で100rpsの負荷を20分間実施（読み込みキャパシティは100に設定）

99%Lineでも119msとレイテンシは悪くない。

![read100rps](https://user-images.githubusercontent.com/11032365/37575330-f71a1b72-2b69-11e8-881b-c9cb738d600a.png)

100までキャパシティユニットは100に設定したが若干の余裕があった。

### スレッド数（同時接続ユーザー） 60で200rpsの負荷を20分間実施（キャパシティを120に設定）

同じくレイテンシは悪くない。

![read200rps-2](https://user-images.githubusercontent.com/11032365/37575550-20526cd2-2b6b-11e8-9856-b6e747dfa340.png)

キャパシティユニットは120で耐えられたが、結構ギリギリなので実運用では余裕を持って設定したほうが良さそう。

![capacity2](https://user-images.githubusercontent.com/11032365/37575590-43b54794-2b6b-11e8-8d11-f8069daa98b2.png)

## 書き込み性能

実装方法や試験方法等は読み込み時の試験と同様。

試験用APIの内容はUUIDv4形式のデータを生成しDynamoDBのテーブルに1件書き込みを行う仕様。

### スレッド数（同時接続ユーザー） 60で100rpsの負荷を10分間実施（キャパシティを100に設定）

レイテンシはそれほど悪くない。

![100rps](https://user-images.githubusercontent.com/11032365/37576320-3551f450-2b6f-11e8-8173-35a46eca6a8e.png)

しかし書き込みキャパシティはかなりギリギリのライン。

読み込み時と違ってキャパシティユニットの設定とスループットの値はほぼイコールになる模様。

![capacityunit100](https://user-images.githubusercontent.com/11032365/37576365-60f3f860-2b6f-11e8-808a-e7403b3ec3a6.png)

### スレッド数（同時接続ユーザー） 60で200rpsの負荷を20分間実施（キャパシティを220に設定）

レイテンシはそれほど悪くない。

![200rps](https://user-images.githubusercontent.com/11032365/37576471-f156ac72-2b6f-11e8-9011-70e1516ef06c.png)

書き込みキャパシティは200のラインで横ばい。

<img width="909" alt="capacityunit200" src="https://user-images.githubusercontent.com/11032365/37576452-d42ec102-2b6f-11e8-8909-f522c34718a3.png">