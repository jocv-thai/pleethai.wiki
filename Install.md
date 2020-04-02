## 1. 必須ソフトウェアのインストール
以下をインストール(詳細は省略)
* Python
    * 推奨バージョン3.6.7
    * 仮想環境を作成することを推奨
    * 以降、実行ファイルにパスが通っているもの(pythonコマンドで実行可能)とする
* Git

## 2. プロジェクトファイルのClone

このgithubプロジェクトをcloneする。
```
git clone https://github.com/jocv-thai/pleethai.git
````

## 3. 依存パッケージのインストール

プロジェクトが使用するPython依存パッケージをインストール。
```
cd pleethai
pip install -r requirements.txt
````

## 4. 管理ユーザの作成
````
python manage.py createsuperuser
````
※コマンドプロンプトに従ってユーザ名、パスワードを入力する。

## 5. DBの構築
````
python manage.py migrate
````

## 6. システム起動
### 開発環境
````
python manage.py runserver
````
ブラウザで`http://127.0.0.1:8000/`にアクセスすることで、画面表示できる。


## 7. DBデータの登録
以下の手順でデータを登録する。
データの詳細は、[Database説明](Database)を参照。

1. Tagテーブル登録
2. WordClassテーブル登録
3. Wordテーブル登録
4. 内部データ更新 (Update_Sys_Word_Tablesを実行)
5. Exampleテーブル登録
6. Constituentsテーブル登録
