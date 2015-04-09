# はじめに

2015/04/10 開催の Sencible Workshop 向けのドキュメントとなります。  
本書は Sensible ライブラリに含まれるディレクトリ内のアプリの説明と、
Sensible を使用する上でのヒントとなる事項が書かれています。

Monohm 社発行のライブラリを独自に確認した結果となります。  
その為、Monohm 社の意図と異なる事項が記載されている可能性があります為、ご了承下さい。

あくまでも利用する上での補助という役割としてご確認ください。

# 目次

0. Sensible を使うと何が出来るのか

1. Sencible のディレクトリ構成について
 ディレクトリ構成, サンプルアプリについて簡単な解説を記載しています。

2. FAQ
 逆引き形式でライブラリの使用方法を記載します。

# 0. Sensible を使うと何が出来るのか

Sensible は IP マルチキャストを利用した機器連携の為の JavaScript ライブラリとなります。  
このライブラリを利用することで同じライブラリを利用している機器間で連携し、 Property 値の参照・設定、外部 IF の公開・利用を行うことが出来ます。

その為、本ライブラリを使用することで Web アプリケーションから JavaScript を経由して機器連携の実現が行えます。
※ただし、機器達が Sensible を利用している事が前提となります。

# 1. Sensible のディレクトリ構成について

ディレクトリに含まれるファイルの解説を行います。  
コードを読み進める上で参考にして下さい。

## root

解凍直後の root ディレクトリとなります。

|ディレクトリ/ファイル名|概要|
|---------------------|----|
|LICENCE.txt|       ライセンスに関して記載したテキストです  |
|apps/      |      サンプルアプリが格納されています(詳細は次節以降参照)  |
|docs/      |      Sensible のドキュメントが格納されています  |
|jsdoc/     |      jsdoc にて出力した API リファレンスが格納されています  |
|sensible.js|      sensible の本体となります  |
|tools/     |      ツール類が格納されています。 |
|webapps/   |      PC のブラウザで表示する用のアプリとなります  |


## apps

apps ディレクトリです。
ここにはサンプルアプリケーションが格納されています。

直下には [chrome], [fxos], [node] の3種のディレクトリが格納され、それぞれ以下に対応するサンプルアプリケーションが格納されています。
 chrome     Chrome OS で動作させるためのアプリケーション
 fxos       Firefox OS で動作させるためのアプリケーション
 node       node.js 上で動作させるためのアプリケーション

### chrome

[chrome] 配下には location というアプリケーションが格納されています。  
( 後述するFirefox OSの同名アプリケーション同様、 )動作は未確認となります。

### fxos

jukebox, location の2アプリケーションが格納されています。

#### jukebox 

名前の通りジュークボックスを再現したアプリケーションとなります。
他アプリからアクセスし、再生する音楽の設定が行えます。

 提供している機能
   - 端末内に存在する音楽データの参照
   - 音楽データの再生制御
   - 他アプリケーションからの操作のための機構を提供(Sensibleを使用)

 使い方
  - 事前準備 : Jukebox 端末内に音楽データを入れておいて下さい(SDカードなど)。
               Jukebox 端末と同じWiFi配下にPC, 他端末を所属させておく
               Jukebox 端末のIPを控えておく
  - アプリを起動させる
  - PC もしくは他端末から Jukebox 端末の IP を含めたURLを次のように入力する
    http://192.168.xxx.xxx:3003/
  - 一覧に表示される音楽リストから Add を選択する
  - Jukebox 端末で音楽が再生される

 簡単な概要説明
  jukebox の web ディレクトリ配下に存在する html を外部に公開しています。
  PC からは上記の html へのアクセスを通して、Jukebox が持つ設定値を変更しています。

#### location

動作しないため不明です・・・  
恐らく位置情報を取得して色々してくれる素敵なアプリです。

### node

node.js 上で動作させるサンプルアプリケーションが含まれています。  
それぞれ提供している UI は別となります。しかし、提供している基本機能はほぼ全て同一で、上記の jukebox 同様となります。
つまり、 web 配下の HTML に操作用の UI を用意し、UIの変更を持って設定値を変化させています。
各ディレクトリにある js ファイルを node.js に渡す形で実行して下さい。

mac の方は *.command ファイルがありますのでそちらを実行すればOKです。

実行後は、 jukebox 同様に IP:ポート番号で アクセス出来ます。
ポート番号はアプリごとに異なるため、各々の config.json 内にて定義しているポート番号を参照して下さい。

※後述する discovery アプリなどを使用すると簡単に探せます。

## docs

ドキュメントが格納されています。
概要説明がありますのでひと通り目を通しておくのが良いです。

## jsdoc

API リファレンスがあります。

## tools

便利ツールが格納されています。

### fxos 

前述した discovery アプリが格納されています。

Firefox OS 端末にインストールすると、同じ Wifi 配下にある Sensible を利用したサービスの検索を行ってくれます。
ここで一覧から表示されるサービスを選択すると、各アプリの web 配下にある index.html が表示されます。

その為、各サービスは利用者からアクセス後に利用して欲しい UI を web 配下の index.html に格納する方が好ましいです。

### node

node.js 上で動くツール類です。
サービスの確認用のツールらしく、どのようなときに使用すると嬉しいのかはわかりません。


## webapps

PC のブラウザ用?のアプリケーションが格納されています。動作は未確認です。。。

# 2. FAQ

## Q. 何から見たら良いのかわかりません。

まずは、Jukebox を動かしながらコードを確認してみてください。
Sensible として機器連携のための機能を動かすのに必要な各ファイルの説明を記載します。

* sensible-config.json
  サーバとして起動させるための設定情報を記載します。
  Sensible を動作させる上で必須となります。
* sensible-properties.json
  外部に公開する設定値の情報を記載します。

### sensible-config.json

``` 
{
	"name" : "Jukebox",
	"type" : "_sensible._tcp.local",
	"port" : 3003,
	"description" : "Sensible Jukebox on Firefox OS",
	"description" : "Do not allow to become empty!",
	"hostname" : "jukebox.local"
}
```

**name**
他の端末上に表示される名前を指定します。
今回のハンズオンでは名前がかぶっているとわかりづらいので、
Jukebox_yamasuke といった名称に変えましょう。

**type**
sensible を利用する場合は、_sensible.tcp.local 固定です。
sensible 自体がこの名称を前提として動作しています。

**port**
任意の適切なポート番号を入力して下さい。

**description**
適切な説明を記載して下さい。
Jukebox の場合は2つ記載されていますが、後者側しか表示されていません。
単純に一つのみで大丈夫かと思われます。

**hostname**
IP 以外でもアクセス可能なホスト名を指定することが出来ます。
sensible のドキュメントによると任意の文字を入力可能となっています。また、わかりやすい名前であり、全て小文字が推奨されています。

### sensible-properties.json

他端末などから参照可能な property 値を設定します。
ここで設定した値は参照ならびに変更を自由に決めることが出来ます。

```
[
	{
		"name" : "file",
		"type" : "string",
		"priority" : 0,
		"readonly" : false,
		"maxlength" : 128,
		"value" : ""
	},
	{
		"name" : "files",
		"type" : "list-files",
		"priority" : 0,
		"readonly" : false,
		"value" : 
		[
		]
	}
]
```

**name**
property 値の名前です。空白も許容します。
エスケープを含む特殊な文字は入れないほうが無難です。

**type**
複数設定が可能です。
サンプルアプリケーションの記載など参照して下さい。
string, list-files, value, boolean, toggleなどが存在します。

**priority**
該当の値の優先度を指定します。0が最も優先度が高く、高い数字になるにつれ優先度が下がります。
この数字が整数のみなのか、いくつまで許容するかはドキュメントにも記載がなく不明です。
値がもつ重要度に応じて優先度を変えるように推奨されています。
※例えば、ドアの状態とドアの開閉スピードの2者であれば、状態のほうが優先度が高く、スピードの方が優先度が低いといったように。

**readonly**
名前の通り、該当の値が読み込み専用なのか、書き込みも共用するのか指定が出来ます。

**maxlength**
string の場合に使用可能で、最大文字列長を指定します。
注)文字列長となっているが恐らくbyte換算?

**minimum**
数値の場合に使用可能で最小値を指定します。

**maximum**
minimum 同様、数値の場合に使用可能で最大値を指定します。

**values**
初期値を記載します。

## sensible.js

sensible のライブラリ本体です。
ライブラリ内に含まれる概要のドキュメントと、 API リファレンスを参照し概要を理解することが出来ます。

## application.js

jukebox ではここで sensible の初期化を行っています。
positron の処理もあるため複雑になっていますが、ポイントは以下の処理です。

```
	// note that both wrapper and service applications are Positronic
	// so have to check where we are, here!
	if (typeof sensible == "object")
	{
		sensible.ApplicationFactory.createApplication
		(
			function (inError)
			{
				if (inError)
				{
					console.error ("error during sensible application startup");
					console.error (inError);
				}
				else
				{
					console.log ("sensible application startup");
				}
			}
		);
	}
``` 

ここで sensible.ApplicationFactory.createApplication を実行する事で初期化が行えます。
もしご自分で作成される場合は onload で呼ぶようにすれば OK です。
この処理を実行することで MDNS への登録が行われ、他から参照できるようになります。

## fxos.js

次に fxos.js です。
ここで重要な処理は大きく2つ存在します。

1つ目ですが、JS の先頭で定義されている以下2つです。
sensible.fxos.Application.prototype.onBeforeStart = function (inCallback){};
sensible.fxos.Application.prototype.onAfterStart = function (inCallback){};

この2つは sensible のライブラリでも定義されている API となりますが、jukebox のサンプルではわざわざオーバーライドしています。

この両者はその名前の通り、各種サーバ(MDNS, HTTP)の起動前後にそれぞれ呼ばれます。
その為、その前後にて実施したい処理がある場合( jukebox では初期化処理を AfterStart にて実施 )に使用することが推奨されている模様です。


次に2つ目です。

324行目以降の
// NON-STANDARD REST HANDLERS
から始まるコメント部以降です。

ここでは以下の API 郡が定義されています。

sensible.fxos.Application.prototype.music_get = function (inRequest, inCallback){};
sensible.fxos.Application.prototype.music_list = function (inRequest, inCallback){};
sensible.fxos.Application.prototype.playlist_add = function (inRequest, inCallback){};
sensible.fxos.Application.prototype.playlist_get = function (inRequest, inCallback){};

実は上記のように定義した処理は外部に公開できる外部IFの扱いとなります。

以下の様に実行することが可能です。
http://192.168.xxx.xxx:3003/music/get

ここでポイントですが、"_" は "/" で置き換えることになります。
引数は上記にクエリで渡す形となり
	if (inRequest.parameters.index)
このように参照可能です。
この場合はindex=1などで指定。

後述しますが、sensible としての外部からの操作を受け入れる方法は2種類存在し、前述したpropertiesに記載する方法とここに記載した sensible.fxos.Application.prototype. 以下に定義する方法となります。

## Q. 外部IFとして公開する2種の違いは?

それぞれメリット・デメリットが存在します。  
※デメリットについては、本当に解決策が無いのか不明瞭な点も有るため、当日に Monohm 社の Jason に聞いてみてください…

### properties として公開する方法

値の設定・参照を簡単に定義することが可能です。  
json ファイルに記載するだけとなりロジックは不要です。

また、大きな利点として、properties の一覧を外部から取得可能となります。
http://192.168.xxx.xxx:3003/properties/get

つまり、何を提供しているか予め知らなくても利用することが可能となります。  
※逆に prototype 以下に定義するAPIの場合は予め何かを知っておく必要があります。


デメリットとして、単純な値の設定・参照しか出来ないこと、操作する人を限定してのサービス提供は行えないこと、値の変化を検知して動作するといったことが出来ないこと(タイマ貼ってポーリングすれば可能??)

### sensible.fxos.Application.prototype. 以下に定義する方法

値の設定・参照といった単純なもののみではなく、ロジックを追加出来ます。

デメリットとして、どのような API を提供しているのか利用者側が予め知っておく必要があります。


## Q. Positron がよくわからない

お役に立てずすみません、私もよくわかりません。


## Q. サービスを公開する方法はわかったけど、どうやって検索するの? discovery アプリは positron 使っててよくわからないんだけど。

positron で使用しているものの最終的な正体は sensible.MDNS になりますの。

tools 配下に存在する resolve-service.js において、これを利用したコードがありますので、こちらを参考にしてください。
これを使用するとサービスの検索を行うことができます。

```
var	mdns = new sensible.MDNS (new sensible.node.Strategy ());

mdns.start 
(
	function (inError)
	{
		mdns.resolveService
		(
			process.argv [2],
			function (inService)
			{
				console.log ("added " + inService.name +
					"." + inService.type +
					" at " + inService.host +
					":" + inService.port +
					" (" + inService.text + ")");
			},
			function (inService)
			{
				console.log ("removed " + inService.name +
					"." + inService.type +
					" at " + inService.host +
					":" + inService.port +
					" (" + inService.text + ")");
			}
		);
	}
);
```

ここで inService.name でサービス名を参照することが出来るため、任意の名前で判定を掛けることで、自身が利用したいサービスの出現を検知することが出来ます。


## Q. Fx0 で動かないんだけど…

残念ながら V2.1 以上の必要がある模様です

## Q. Runcible って読み方はランシブル?ルンシブル?

ルンシブルです。
あえて日本語読み風にしたらしいです。


以上