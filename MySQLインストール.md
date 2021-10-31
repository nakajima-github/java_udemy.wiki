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



# スキーマ作成
1.  MySQL WorkBenchを起動
2.  NavigatorビューのSchemaタブを選択
3.  Schemasビューを右クリックし、Create Schemaを選択
4.  Name欄に[studyeasy_db]を入力し、Applyボタンを押下
5.  Apply SQL Script to Database画面でApplyボタンを押下
6.  Finishボタンを押下
7.  作成したスキーマが一覧に表示される

# テーブル作成
1.  MySQL WorkBenchを起動
2.  上記作成したスキーマの三角マークを選択すると、[Tables][Views][Stored Procedures][Functions]が表示される
3.  Tablesを右クリックし、[Create Table]を選択
4.  new_tableタブで以下を入力
   -  Table Nameに[users]を入力  
   -  users_id INT, PK, NN  
   -  username VARCHAR(45) NN  
   -  email NN  
   -  Applyボタンを押下  
5.  Applyボタンを押下
 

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
