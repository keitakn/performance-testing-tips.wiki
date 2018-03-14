# [WIP] 現在執筆中です。

# パフォーマンスチューニング

## キャパシティーユニット

キャパシティーユニットの調整は必須です。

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