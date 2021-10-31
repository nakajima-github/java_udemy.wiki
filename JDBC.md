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