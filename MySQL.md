# インストール
1.  MySQL Community Serverをダウンロード
2.  Choosing a Setup Type  
  Developer Defaultを選択
3.  Download  
  すべて選択されている状態でExecuteを押下
4.  Installation  
  Executeボタンを押下  
5.  Product Configuration  
  Executeボタンを押下
6.  Type and Networking  
  デフォルトのままNextボタンを押下  
7.  Authentication Method  
   Using Strong Password・・・を選択してNextボタンを押下
8.  Account and Rolesでパスワードを入力  
  *YS****212!
9.  Windows Service  
  デフォルトのままNextボタンを押下
10.  Apply Configuration  
  Executeボタンを押下
11.  Product Configuration  
  Nextボタンを押下
12.  MySQL Router Configuration  
  Nextボタンを押下
13.  Product Configuration  
  Nextボタンを押下
14.  Connect to Server  
  rootのパスワードを入力し、接続テストを実施
15.  Apply Configuration  
  Executeボタンを押下
16.  Product Configuration  
  Nextボタンを押下
17.  Instration Complete  
  Finishボタンを押下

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
# Mac版インストール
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
