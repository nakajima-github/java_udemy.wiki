# Windows版
1.  MySQL Community Serverをダウンロード
2.  Choosing a Setup Type  
  Developer Defaultを選択
3.  Installation  
  変更せずにExecuteボタンを押下  
  全てにチェックが入ったらNextボタンを押下
4.  Product Configuration  
  Nextボタンを押下
5.  Type and Networking  
  デフォルトのままNextボタンを押下  
6.  Authentication Method  
   Using Strong Password・・・を選択してNextボタンを押下
7.  Accountsand Roles
   Rootのパスワードを入力（ここでは仮にrootとする）し、Nextボタンを押下
8.  Windows Service  
  デフォルトのままNextボタンを押下
9.  Apply Configuration  
  Finishボタンを押下
10.  Product Configuration  
  Nextボタンを押下
11.  MySQL Router Configuration  
  デフォルトのママFinishボタンを押下
12.  Product Configuration  
  Nextボタンを押下
13.  Connect to Server  
  rootのパスワードを入力し、接続テストを実施  
  問題なければNextボタンを押下
14.  Apply Configuration  
  Finishボタンを押下
15.  Product Configuration  
  Nextボタンを押下
16.  Instration Complete  
  StartMySQL Workbench after setupとStart MySQLShell after setupのチェックを外す（別のツールを使うため）  
  Finishボタンを押下
17.  システム環境変数PathにMySQLのインストールされているbinディレクトリを設定
18.  コマンドプロンプトでPathがとおっていることを確認  
  `mysql --version`

## MySQLの設定
1. MySQLへログイン  
  `mysql -u [ユーザ名] -p`  
  `[パスワード]`  
2. ユーザの作成（管理者ユーザで実行）  
  `create user [ユーザ名]@localhost identified by '[パスワード]';`  
  `create user test_user@localhost identified by 'test_pass';`
3.  ユーザの確認（管理者ユーザで実行）  
  `select Host, User from mysql.user;`  
4.  データベース（スキーマ）の作成（管理者ユーザで実行）  
  `create database [データベース名] default character set utf8;`  
  `create database test_db default character set utf8;`  
5.  データベース（スキーマ）の確認（管理者ユーザで実行）  
  `show databases;`
6.  ユーザーへのアクセス権限の付与（管理者ユーザで実行）  
  `grant all privileges on [データベース名].* to [ユーザ名]@localhost;`  
  `grant all privileges on test_db.* to test_user@localhost;`
7.  ユーザへのアクセス権限の確認（管理者ユーザで実行）  
  `show grants for [ユーザ名]@localhost;`  
  `show grants for test_user@localhost;`
8.  認証プラグインの変更（管理者ユーザで実行）  
  `alter user [ユーザ名]@localhost identified with mysql_native_password by '[パスワード]';`  
  `alter user test_user@localhost identified with mysql_native_password by 'test_pass';`  
  バージョン8.0からデフォルトの認証プラグインが[caching_sha2_password]に変更されたが、MySQLに接続するツールの多くがこれをサポートしていないため、これまでのデフォルトだった[mysql_native_password]に戻す
9.  認証プラグインの確認（管理者ユーザで実行）  
  `select User, Plugin from mysql.user;`
10.  MySQLからログアウト  
  `quit`

## SQLクライアントツール（A5M2＝A5SQL Mark2）のインストール
1.  A5M2をダウンロード
2.  zipファイルを適当なディレクトリに解凍
3.  解凍したフォルダの中のA5M2.exeを起動
4.  設定を設定ファイルに保存を選択
5.  設定ファイルのパスワードを設定（今回は設定しない）
6.  データベースの追加と削除  
  [追加]ボタンを押下
7.  追加するデータベースの接続タイプを選択  
  [MySQL/MariaDB（直接接続）]を選択
8.  データベースの内容を登録ダイアログ  
  ユーザー：test_user  
  パスワード：test_pass  
  データベース：test_db  
  キャラクタセット：utf8mb4  
  他はデフォルトのママ  
  [テスト接続]ボタンを押下しチェック。[OK]ボタンを押下
9.  識別するデータベース別名を入力ダイアログ  
  [OK]ボタンを押下し、元の画面で[閉じる]ボタンを押下

***
# Mac版
## HomeBrewのインストール
1. XCodeのインストール
  1. ターミナルを起動
  2. コマンド実行  
  `xcode-select --install`
2. HomeBrewのインストール
  以下のサイトのコマンドを実行  
  https://brew.sh/index_ja
  
## MySQLのインストール
1. HomeBrewの最新化
`brew update`
2. MySQLのインストール
 `brew install mysql`

## mysqlの設定
1. MySQLのインストールを確認  
`mysql --version`
2. MySQLの起動  
`mysql.server start`
3. MySQLの管理者ユーザーでログイン（HomeBrewでデフォルトでインストールしていると、パスワードなしとなっている）  
`mysql -u root`
4. ユーザーの作成（管理者ユーザーでMySQLにログインした状態で実施）  
`create user [新ユーザー名@localhost identified by '[パスワード]';`  
`create user test_user@localhost identified by 'test_pass';`
5. ユーザの確認（管理者ユーザでMySQLにログインした状態で実施）  
`select Host, User from mysql.user;`

## データベース（スキーマ）の作成
1. データベース（スキーマ）の作成（管理者ユーザーで実行）
`create database [データベース名] default character set utf8;`  
`create database test_db default character set utf8;`
2. データベース（スキーマ）の確認（管理者ユーザで実行）
`show databases;`
3. ユーザへアクセス権の付与（管理者ユーザで実行）
`grant all privileges on [データベース名].* to [ユーザ名]@localhost;`  
`grant all privileges on test_db.* to test_user@localhost;`
4. ユーザのアクセス権の確認（管理者ユーザで実行）
`show grants for [ユーザ名]@localhost;`  
`show grants for test_user@localhost;`
5. 認証プラグインの変更（管理者ユーザで実行）  
認証プラグイン：ログインするときの認証方式
MySQL8.0からデフォルトの認証方式が「cashing_sha2_password」に変更されたが、MySQLに接続する多くのツールがサポートしていないので、以前のデフォルトだったmysql_native_passwordに設定を戻す  
`alter user [ユーザ名]@localhost identified with mysql_native_password by '[パスワード]'; `  
`alter user test_user@localhost identified with mysql_native_password by 'test_pass';`
6. 認証プラグインの確認（管理者ユーザで実行）
`select User, Plugin from mysql.user;`
7. MySQLからログアウト
`quit;`
8. MySQLのシャットダウン
`mysql.server stop`

## SQLクライアントツールのインストール
1. DBeaverのダウンロード（Community Edition）  
https://dbeaver.io/download/

***
