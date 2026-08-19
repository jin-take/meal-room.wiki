# Meal Room Concept
MealRoomは、家族やカップルが同じRoomで料理・献立・買い物を共有するスマートフォン向けアプリです。

「今日何を作るか」「何を買うか」を別々に管理するのではなく、料理・献立・買い物をひとつの流れで扱えることを目指しています。

## サービス概要

MealRoomでは、Roomに参加しているメンバー同士で以下の情報を共有できます。

* 登録した料理
* レシピURLや食材、メモ
* 1週間の献立
* 献立から自動生成される買い物リスト
* Roomのメンバー情報

外出先ではスマートフォンから内容を確認し、必要なタイミングで同期することで、家族や同居人と同じ情報を共有できます。

## 基本的な利用の流れ

1. Roomを作成、または招待コードでRoomに参加する
2. 料理名や食材、レシピURLを登録する
3. 1週間の献立に料理を割り当てる
4. 献立から買い物リストを自動生成する
5. 買い物をしながら購入済みの項目をチェックする
6. 必要に応じて同期ボタンから変更内容を共有する

## 主な画面

MealRoomには、以下の5つの画面があります。

* ホーム
* 料理
* 献立
* 買い物リスト
* Room

各画面の詳細は、[[画面一覧](https://chatgpt.com/c/Screen-Guide)](Screen-Guide)を参照してください。

## システムの特徴

MealRoomは、ReactとTypeScriptで構築したWebアプリを中心に構成されています。

* Webアプリ：React / TypeScript
* スマートフォンアプリ：Flutter WebView
* 配信基盤：Amazon S3 / CloudFront
* 共有データ：S3上のJSONデータ
* データ操作：GETによる取得、PUTによる保存
* 同期方式：ユーザーが同期ボタンを押したタイミングで共有

編集中の内容を自動的に上書きしないよう、変更内容の共有タイミングをユーザーが選択できる設計になっています。


## リンク

* [[MealRoom GitHubリポジトリ](https://github.com/jin-take/meal-room)](https://github.com/jin-take/meal-room)
* [[MealRoomアプリ](https://dqtgmho40xu09.cloudfront.net/index.html)](https://dqtgmho40xu09.cloudfront.net/index.html)