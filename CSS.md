# 8. CSSボックスモデルと値の単位
## 81. ボックスモデル（Padding）
### Padding一括指定のやり方
#### 4辺全部に一括指定
padding: 10px;
#### 上下 | 左右
padding: 5px 10px;
#### 上 | 左右 | 下
padding: 1px 2px 1px;
#### 上 | 右 | 下| 左（時計回り）
padding: 5px 1px 0 2px;

## 82. ボックスモデル（margin）
### margin一括指定のやり方
#### 4辺全部に一括指定
margin: 10px;
#### 上下 | 左右
margin: 5px 10px;
#### 上 | 左右 | 下
margin: 1px 2px 1px;
#### 上 | 右 | 下| 左（時計回り）
margin: 5px 1px 0 2px;

## 83. displayプロパティ
### インライン要素とブロックレベル要素（復習）
#### インライン要素
コンテンツの流れを分断しない
#### ブロックレベル要素
コンテンツの流れを分断して幅を専有する
<img src="https://user-images.githubusercontent.com/37261945/145701085-5aa78a85-bc94-425b-94f8-8a8980b31466.png">
### INLINE
widthとheightはしていできない。marginとpaddingは水平方向に効くが、垂直方向には効かない
### BLOCK
要素の前後で改行を生成する。width,height,margin,paddingを指定できる
### INLINE-BLOCK
inline要素のように振る舞うが、width,height,margin,paddingも指定できる
### NONE
要素を非表示にできる

## 84. CSSの単位
### 相対単位
em, rem, vh, vw, % など
### 絶対単位
px, pt, cm, in, mm
### 85. percentage
ときには親要素からの相対値。時には対象要素自身からの相対値。
- ```width: 50%;``` - 親要素の半分のwidth
- ```line-height: 50%;``` - 対象要素自身のfont-sizeの半分のline-height
### 86. em（読み方：エム）
font-sizeであれば、1emは親要素のfont-sizeと同値となる。2emであれば、親要素の2倍の値となる。widthなど他のプロパティの場合、1emは対象要素自身のfont-sizeと同値となる。
### 87. rem（読み方：レム）
ルート要素のfont-sizeを基準とした相対値。扱いやすいことが多い。  
ルート要素のfont-sizeが20pxであれば、1remは必ず20pxとなり、2remは必ず40pxとなる。

# その他のCSSプロパティ
## 88. 不透明度とアルファチャンネル
### アルファチャンネル
どのくらい不透明なのかを[0：透明 1：不透明]で表す。
要素そのものには影響を与えない。
```rgba(red green blue alphachannel)で表現する。```

### opacity
要素にも影響を与える。
0:透明 1:不透明で表す。
```opacity: 0.3;```のように表現する。

### 16進数で透明度を表す
#ffffzzのzzの部分を00～ffで透明度を表す。00:透明 11：不透明
