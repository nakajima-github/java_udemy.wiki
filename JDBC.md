# JDBC(Java DataBase Connectivity)とは
* RDBMSにアクセスするために用意されたJavaのAPI。JDBCドライバマネジャーやJDBCドライバと組み合わせることで、ほぼすべてのRDBMSにアクセスすることが可能になる。java.sqlパッケージにまとめられている
[イメージ](https://github.com/nakajima-github/java_udemy/issues/3#issue-1040386970)
* JDBCドライバマネジャーはRDBMSに接続する際の中核となるモジュールで、RDBMSに接続するための共通的な機能を持つ
* JDBCドライバマネジャーはRDBMSに接続するためのJava製のモジュールで、RDBMSに依存した機能を持つ。各RDBMS別に運営団体から配布されており、JDBCドライバを切り替えることで簡単に接続先RDBMSを切り替えることができる。[イメージ](https://github.com/nakajima-github/java_udemy/issues/4#issue-1040387620)
* JDBCドライバはJavaのプログラムであるため動作させるためにはCLASSPATHを設定しなければならない
* Java側はJDBCドライバマネジャー、RDBMS側はJDBCドライバと役割分担して管理されるため、DBMSを切り替える際も影響を最小限にすることが可能
* JDBC APIではJDBCドライバを用いて以下の機能が提供される
> 1. RDBMSとの接続の確率
> 1. SQLの送信
> 1. SQL実行結果の処理
> 1. RDBMSとの接続の解除

# JDBCの環境設定
1. JDBCドライバの入手  
  * windowsの場合、https://downloads.mysql.com/archives/c-j/に接続
    Macの場合、https://dev.mysql.com/downloads/connector/j/に接続
  * Operating Systemで[Platform Idependent]を選択
  * ZIP Archiveをダウンロード
  * 解凍したファイルをMySQLディレクトリにコピー
2. JDBCドライバのパス確認し、コピー
3. eclipse上でJDBCドライバのパスをビルドパスとして設定
CLASSPATHとビルドパスの違い  
CLASSPATH：  
JVMがJavaのファイルを認識するためのパス（指定されたパス配下にJavaファイルがあることを認識し、ロードすることができる）  
ビルドパス：  
eclipseがプロジェクトの情報をメモリに配置して、実行可能な状況を作ることをビルドといい、ビルドをするために必要なパス情報。ビルドパスの中にクラスパスが入っている

# 環境構築
## MySQLにテーブルを作成
`CREATE TABLE UZUZ_MEMBER (
ID     INT         NOT NULL PRIMARY KEY COMMENT 'ID',  
NAME   VARCHAR(30) NOT NULL             COMMENT '名前',  
GENDER CHAR(1)     NOT NULL             COMMENT '性別',  
AGE    INT         NOT NULL             COMMENT '年齢',  
COURSE VARCHAR(30) NOT NULL             COMMENT 'コース'  
);`

`
INSERT INTO TEST_DB.UZUZ_MEMBER(ID, NAME, GENDER, AGE, COURSE)VALUES(1, 'MOCO', 'F', 4, 'PG');  
INSERT INTO TEST_DB.UZUZ_MEMBER(ID, NAME, GENDER, AGE, COURSE)VALUES(2, 'CHOCO', 'M', 7, 'INFRA');  
INSERT INTO TEST_DB.UZUZ_MEMBER(ID, NAME, GENDER, AGE, COURSE)VALUES(3, 'TARO', 'M', 5, 'PG');  
INSERT INTO TEST_DB.UZUZ_MEMBER(ID, NAME, GENDER, AGE, COURSE)VALUES(4, 'RINRIN', 'F', 3, 'PG');  
INSERT INTO TEST_DB.UZUZ_MEMBER(ID, NAME, GENDER, AGE, COURSE)VALUES(5, 'CHAMP', 'M', 5, 'MARKET');  
`
## eclipse上の環境構築
1. JavaProjectを作成
2. 1で作成したプロジェクトを右クリックし、[ビルド・パス]-[ビルド・パスの構成]を選択
3. [ライブラリ]タブ-[クラスパス]を選択-[外部JARの追加]ボタンを押下
4. ダウンロードしたconnector-jのJARファイルを選択し、[適用して閉じる]ボタンを押下

## ソースコード作成

`package j4_01;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Sample4_01_1 {

	//定数
	private static String COMMA = ","; //コンマ

	public static void main(String[] args) {
		//-------------------------------------------
		//データベースへの接続情報
		//-------------------------------------------

		//JDBCドライバの相対パス
		//※バージョンによって変わる可能性があります（MySQL5系の場合は「com.mysql.jdbc.Driver」）
		String driverName = "com.mysql.cj.jdbc.Driver";

		//接続先のデータベース
		//※データベース名が「test_db」でない場合は該当の箇所を変更してください
		String jdbcUrl    = "jdbc:mysql://localhost/test_db?characterEncoding=UTF-8&useSSL=false";

		//接続するユーザー名
		//※ユーザー名が「test_user」でない場合は該当の箇所を変更してください
		String userId     = "test_user";

		//接続するユーザーのパスワード
		//※パスワードが「test_pass」でない場合は該当の箇所を変更してください
		String userPass   = "test_pass";

		//-------------------------------------------
		//① JDBCドライバのロード
		//-------------------------------------------
		try {
			Class.forName(driverName);       //JDBCドライバをロード＆接続先として指定
		} catch (ClassNotFoundException e) {
			e.printStackTrace();
		}


		//JDBCの接続に使用するオブジェクトを宣言
		//※finallyブロックでも扱うためtryブロック内で宣言してはいけないことに注意
		Connection        con = null ;   // Connection（DB接続情報）格納用変数
		PreparedStatement ps  = null ;   // PreparedStatement（SQL発行用オブジェクト）格納用変数
		ResultSet         rs  = null ;   // ResultSet（SQL抽出結果）格納用変数

		try {
			//-------------------------------------------
			// ②接続の確立（Connectionオブジェクトの取得）
			//-------------------------------------------
			con = DriverManager.getConnection(jdbcUrl, userId, userPass);

			//-------------------------------------------
			// ③SQL文の送信 ＆ ④抽出結果の取得
			//-------------------------------------------

			//SQL文の生成（SELECT）
			StringBuffer buf = new StringBuffer() ;
			buf.append(" SELECT        ");
			buf.append("   id     ,    ");
			buf.append("   name   ,    ");
			buf.append("   gender ,    ");
			buf.append("   age    ,    ");
			buf.append("   course      ");
			buf.append(" FROM          ");
			buf.append("   uzuz_member ");
			buf.append(" ORDER BY      ");
			buf.append("   id          ");

			//PreparedStatementオブジェクトを生成＆発行するSQLをセット
			ps = con.prepareStatement(buf.toString());

			//SQL文の送信＆抽出結果（ResultSetオブジェクト）の取得
			rs = ps.executeQuery();

			//ResultSetオブジェクトから1レコードずつデータを取得＆加工＆表示する
			while (rs.next()) {

				//1レコード分のデータを取得＆加工（各カラムをコンマ綴りで結合）
				StringBuffer rsbuf = new StringBuffer();
				rsbuf.append(rs.getString("id"));
				rsbuf.append(COMMA);
				rsbuf.append(rs.getString("name"));
				rsbuf.append(COMMA);
				rsbuf.append(rs.getString("gender"));
				rsbuf.append(COMMA);
				rsbuf.append(rs.getString("age"));
				rsbuf.append(COMMA);
				rsbuf.append(rs.getString("course"));

				//加工作成した1レコード分のデータを表示
				System.out.println(rsbuf.toString());
			}

		} catch (SQLException e) {
			e.printStackTrace();

		} finally {
			//-------------------------------------------
			// ⑤接続の解除
			//-------------------------------------------

			//ResultSetオブジェクトの接続解除
			if (rs != null) {    //接続が確認できている場合のみ実施
				try {
					rs.close();  //接続の解除
				} catch (SQLException e) {
					e.printStackTrace();
				}
			}

			//PreparedStatementオブジェクトの接続解除
			if (ps != null) {    //接続が確認できている場合のみ実施
				try {
					ps.close();  //接続の解除
				} catch (SQLException e) {
					e.printStackTrace();
				}
			}

			//Connectionオブジェクトの接続解除
			if (con != null) {    //接続が確認できている場合のみ実施
				try {
					con.close();  //接続の解除
				} catch (SQLException e) {
					e.printStackTrace();
				}
			}
		}
	}
}`

# データベース接続の概要
Javaアプリケーションからデータベース（RDBMS）に接続する場合、java.sql.DriverManagerクラス（JDBCドライバマネジャー：JDBCドライバを扱うために必要な機能を持ったモジュール）を使用し、以下の手順で実行する
1. JDBCドライバのロード
  Class.forNameメソッドを使ってドライバをロードする
2. 接続の確率
  DriverManagerクラスのgetConnectionメソッドを使用してデータベースとの接続に必要なConnectionオブジェクトを取得する
3. SQL文の送信
  Statement系オブジェクトのExecuteQueryメソッドやexecuteUpdateメソッドでSQL文を実行するようRDBMSに依頼する
4.抽出結果の取得
  ResultSetオブジェクトでSQL文の実行結果が帰ってくるので読み取って処理する
5. 接続の解除
  データベースへのアクセスが終了したら明示的に接続を解除する。Connectionオブジェクト、Statement系オブジェクト、ResultSetオブジェクトのそれぞれでcloseメソッドを起動することで接続を解除できる  

[イメージ](https://github.com/nakajima-github/java_udemy/issues/5#issue-1040415106)

# 接続の確立
## 1. JDBCドライバのロード
* JDBCドライバの相対パス
バージョンによって変わる可能性がある（MySQL5系は[com.mysql.jdbc.Driver]）  
`String driverName = "com.mysql.cj.jdbc.Driver";`
* JDBCドライバのロード  
`
try {
  Class.forName(driverName);
} catch (ClassNotFoundException e) {
  e.printStackTrace();
}
`  
### Class.forNameメソッド
* Javaのバイトコードファイル（拡張子がclass）をロードするためのメソッド
* ロードとはファイルを読み込み、その情報をもとにclassオブジェクトを生成し、メモリ上に配置すること
* 引数としてクラスを表す文字列（パッケージ.クラス名）を指定する必要がある
* 使用の際はClassNotFoundExceptionでtry～catchする必要がある

## 2. 接続の確立

`// Connection(DB接続情報)格納用変数  
Connection con = null;  
// 接続先のデータベース  
String jdbcUrl = "jdbc:mysql://localhost/test_db?characterEncoding=UTF-8&useSSL=false";  
// 接続するユーザー名  
String userId = "test_user";  
// 接続するパスワード  
String userPass = "tet_pass";  
//接続の確立  
con = DriverManager.getConnection(jdbcUrl, userId, userPass);`  

### DriverManagerクラス
* JDBCドライバマネジャーのクラス。JDBCドライバにアクセスしてRDBMSを操作するための様々な機能が提供されている
* getConnectionメソッドでRDBMSに接続し、接続に成功した場合はDB情報に関する情報を有するConnectionオブジェクトを戻り値として返す。引数にDBへの接続情報（接続先DB、ユーザID、パスワード）を指定することで接続が実行される
* jdbc://mysql://localhost/test_db：接続先データベース名
* characterEncoding=UTF-8：通信における文字コード
* useSSL=false：暗号化通信するかどうか

## 3. SQL文の送信
### Statement系オブジェクト
* RDBMSにSQL分を送信する機能を有するオブジェクト（※用途によって複数用意されている）
* SQLを送信する際はまず送信したいSQLをセットし、次に送信するためのメソッドを実行する。このメソッドはSELECT分を送信する場合に用いられるExecuteQuery、それ以外に用いるexecuteUpdateの２種類用意されている

## 4. 抽出結果の取得
### ResultSetオブジェクト
* Statement系クラスが持つexecuteQueryメソッドの戻り値として受け取ることのできるオブジェクト。送信したSELECT文の抽出結果のデータが格納される

# DAO（Data Access Object）
## DAOとは
* データベースにアクセスする機能をまとめたデータベースアクセス専用のクラスのこと
* DAOを定義し、データベースアクセス処理とビジネスロジックを切り離して管理するシステム設計方法をDAOパターンという
* データベース関連の変更の影響をDAOに限定できる、データベース関連の処理を複数のプログラムから使い回すことができるなどのメリットがある
* ある一連のプログラムにおいて、他のプログラムから使い回されることのないプログラム固有の処理のことをビジネスロジックという
* DAOはテーブル単位で定義することが一般的

[イメージ](https://github.com/nakajima-github/java_udemy/issues/6#issue-1043250188)

#### 複数テーブルにアクセスする場合のDAOの作成パターン
1. メインテーブルのDAOを作成
1. ビジネスロジック専用のDAOを作成

[イメージ](https://github.com/nakajima-github/java_udemy/issues/7#issue-1043256950)  
どちらで作成するかはプロジェクトによる

## DAOパターン
[イメージ](https://github.com/nakajima-github/java_udemy/issues/8#issue-1043265758)