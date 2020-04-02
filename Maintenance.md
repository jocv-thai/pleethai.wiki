## 単語・例文追加、変更
### 1. 管理ページにログイン
ブラウザから、`システムURL + /admin/`を表示する。

※システムURLがhttp://127.0.0.1:8000/ （＝開発環境）の場合、以下のURLを表示。
```
http://127.0.0.1:8000/admin/
```

[システム構築時](Install#user-content-4-管理ユーザの作成)に決定した管理ユーザ名、パスワードを入力してログインする。


### 2. データの追加、変更
この手順では、現在システムに登録されているデータを取得(エクスポート)し、内容を追加変更してシステムに登録しなおすためのデータを作成する。
既に登録用のデータが存在している場合（サンプルデータなど）は、次の手順に進む。

1. データのエクスポート
変更が必要なデータについて、管理ページで以下のように操作して、CSVファイルをエクスポートする。
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/export/01.png" alt="export 01" width="250">
 → 
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/export/02.png" alt="export 02" width="250">
 → 
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/export/03.png" alt="export 03" width="250">


2. データを追加、変更
エクスポートしたCSVファイルを編集する。
データの各項目については、[Database](Database)を参照。


### 3. データの登録
以下の手順で、用意したデータを登録(インポート)する。
変更がないテーブルについては、スキップしてよい。

1. Tagテーブル登録


2. WordClassテーブル登録
3. Wordテーブル登録
4. 内部データ更新 (Update_Sys_Word_Tablesを実行)
5. Exampleテーブル登録
6. Constituentsテーブル登録


## 単語・例文リクエスト対応
TODO