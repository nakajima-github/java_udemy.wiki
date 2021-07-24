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

## ヘッダ情報
### リクエストパス関連情報
