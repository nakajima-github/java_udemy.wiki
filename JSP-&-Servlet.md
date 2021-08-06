# JSPの基本構文
## ディレクティブ
### @pageディレクティブ
`<%@ page contentType="text/html; charaset=UTF-8" %>`  
contentTypeは出力ページの文字コードを決めるための属性。

`<%@ page contentType="text/html; charaset=UTF-8" pageEncoding="Windows-31J" %>`  
pageEncoding属性は、JSPファイルを記述した文字コードを表す


# リクエスト情報
## 日本語を扱う
デフォルトのリクエスト情報の文字コードはISO-8859-1（Latin-1）という欧米系の文字コードで処理しようとするため、文字化けを起こす。
そのため、request.setCharacterEncodingメソッドで文字コードを指定する必要がある。
```
request.setCharacterEncoding("UTF-8");  
out.println("こんにちは、" + request.getParameter("name") + "さん！");  
```

## クエリ情報の日本語が文字化けする場合
%CATALINA_HOME%/conf/server.xmlのuseBodyEncodingForURI="true"部分を追記する
```
<Connector port="8080" protocol="HTTP/1.1"
  connectionTimeout="20000"
  redirectPort="8443" useBodyEncodingForURI="true" />
```

***

## ヘッダ情報
### リクエストパス関連情報

***

# JSTL(Jsp Standard Tag Library)
カスタムタグ：
　複雑になりがちなロジックを要件に応じてタグ化し、ソースを簡略に記述できるようにするために自分で個別に用意したタグ
タグライブラリ：
　カスタムタグをライブラリという形でひとまとめにしたもの

## JSTLのバージョン
|JSTLのバージョン|Tomcatのバージョン|
|---------------|-----------------|
|JSTL1.2|Tomcat6.0以降（JSP2.1以降）|
|JSTL1.1|Tomcat5.0以降（JSP2.0以降）|
|JSTL1.0|Tomcat4.0以降（JSP1.2以降）|

JSTL1.2のタグライブラリ
|ライブラリ名|概要|
|----|----|
|Core|変数の設定・参照、条件分岐、繰り返し処理などの基本的な制御|
|i18n|数値や日付、メッセージリソースの整形・出力、地域依存の情報を制御（国際化機能のサポート）|
|Database|データベースの登録・検索、トランザクションの制御など|
|Xml|XML文書の解析からノードの抽出、XSLT変換をサポート
|Functions|文字列加工や配列のサイズ取得などの関数機能を提供|

## JSTLのインストール
- javax.servlet.jsp.jstl-***.jar
- javax.servlet.jsp.jstl-api-***.jar
上記2つのjarを%CATALINA_HOME%/webapps/***/WEB-INF/lib　にコピーする。Tomcatを再起動するとJSTLが有効になる。

### taglibディエクティブ
```
<%@ taglib prefix="カスタムタグの接頭辞" uri="タグライブラリ識別のURI %>
```
uri属性：
  タグライブラリを識別するためのキーとなる情報（URI）を指定する。此の値はタグライブラリごとに決まっていて、勝手に変更することはできない  
prefix属性：
  カスタムタグを使用する際の接頭辞（プレフィックス）を指定する。この値は利用者が自由に変更して構わないが、JSTLの場合はライブラリごとに慣例的に決まっているプレフィックスがある。ソースの可読性を考慮し、決まっているプレフィックスを使用すべき

