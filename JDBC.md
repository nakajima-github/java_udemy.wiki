# JDBC(Java DataBase Connectivity)とは
* RDBMSにアクセスするために用意されたJavaのAPI。JDBCドライバマネジャーやJDBCドライバと組み合わせることで、ほぼすべてのRDBMSにアクセスすることが可能になる。java.sqlパッケージにまとめられている
[JDBCドライバ・ドライバマネジャー](https://github.com/nakajima-github/java_udemy/issues/3#issue-1040386970)
* JDBCドライバマネジャーはRDBMSに接続する際の中核となるモジュールで、RDBMSに接続するための共通的な機能を持つ
* JDBCドライバマネジャーはRDBMSに接続するためのJava製のモジュールで、RDBMSに依存した機能を持つ。各RDBMS別に運営団体から配布されており、JDBCドライバを切り替えることで簡単に接続先RDBMSを切り替えることができる。[[イメージ]](https://github.com/nakajima-github/java_udemy/issues/4#issue-1040387620)
* JDBCドライバはJavaのプログラムであるため動作させるためにはCLASSPATHを設定しなければならない
* Java側はJDBCドライバマネジャー、RDBMS側はJDBCドライバと役割分担して管理されるため、DBMSを切り替える際も影響を最小限にすることが可能
* JDBC APIではJDBCドライバを用いて以下の機能が提供される
> 1. RDBMSとの接続の確率
> 1. SQLの送信
> 1. SQL実行結果の処理
> 1. RDBMSとの接続の解除

