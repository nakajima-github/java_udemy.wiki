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



***
