## 単語・例文リクエスト受領時の対応
ユーザから単語・例文リクエストを受領した場合の対応は、以下の手順で行う。

### 1. リクエストメール受信
リクエストメールの内容から、登録に必要な以下の項目を調査する。
* 単語の場合
    * 日本語表現(漢字、ひらがな、ローマ字)
    * タイ語、英語表現(1つの日本語表現に対して複数作成可能)
    * Google検索ヒット数(表示順序に関係する)
    * 品詞(システムに登録されていない品詞の場合は、品詞のタイ語、英語表現も)
    * タグの日本語表現(システムに登録されていないタグの場合は、タグのタイ語、英語表現も)

* 例文の場合
    * 日本語表現(漢字、ひらがな、ローマ字)
    * タイ語、英語表現

### 2. リクエストメール受信
[単語・例文追加、変更](Maintenance#user-content-単語例文追加変更)の手順に従い、データを登録する。

### 3. ユーザへの連絡
リクエストメールにメールアドレスが入力されていた場合、
リクエスト内容を反映したこと(or 諸事情により反映できなかったこと)をユーザに連絡する。


***

## 単語・例文追加、変更
新たに単語・例文を追加 or 既存の単語・例文を変更などする場合は、以下の手順で行う。

### 1. 管理ページにログイン
ブラウザから、`システムURL + /admin/`を表示する。

※システムURLがhttp://127.0.0.1:8000/ （＝開発環境）の場合、以下のURLを表示。
```
http://127.0.0.1:8000/admin/
```

[システム構築時](Install#user-content-4-管理ユーザの作成)に決定した管理ユーザ名、パスワードを入力してログインする。


### 2. データの追加、変更
この手順では、現在システムに登録されているデータを取得(エクスポート)し、内容を追加変更する。
既に登録用のデータが存在している場合（サンプルデータなど）は、次の手順に進む。

1. 変更が必要なデータについて、管理ページで以下のように操作して、データをエクスポートする。
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/export/01.png" alt="export 01" width="250">
 → 
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/export/02.png" alt="export 02" width="250">
 → 
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/export/03.png" alt="export 03" width="250">


2. エクスポートしたファイルを編集する。
データの各項目については、[Database](Database)を参照。


### 3. データの登録
以下の順序で、用意したデータを登録(インポート)する。
変更がないテーブルについては、登録をスキップしてよい。

1. WordClassテーブル登録
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/import/01.png" alt="import 01" width="250">
 → 
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/import/02.png" alt="import 02" width="250">
 → 
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/import/03.png" alt="import 03" width="250">
 → 
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/import/04.png" alt="import 04" width="250">


2. Tagテーブル登録
    * 上記と同じようにデータを登録する。

3. Wordテーブル登録
    * 上記と同じようにデータを登録する。

4. Wordテーブルの「変更」を選択して、内部データを更新 (Update_Sys_Word_Tablesを実行)する。
<img src ="https://github.com/jocv-thai/pleethai/wiki/images/db/update_sys/01.png" alt="Update_Sys_Word_Tables 01" width="300">

5. Exampleテーブル登録
    * 上記と同じようにデータを登録する。

6. Constituentsテーブル登録
    * 上記と同じようにデータを登録する。

