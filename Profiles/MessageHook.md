## 概要
メッセージ送受信の機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapimessagehookchannel">GET /gotapi/messageHook/channel</a></td><td>チャンネル一覧を取得する。</td></tr>
        <tr><td><a href="#get-gotapimessagehookmessage">GET /gotapi/messageHook/message</a></td><td>直近に受信したメッセージの一覧を取得する。</td></tr>
        <tr><td><a href="#post-gotapimessagehookmessage">POST /gotapi/messageHook/message</a></td><td>メッセージを投稿する。</td></tr>
        <tr><td><a href="#get-gotapimessagehookonmessage">GET /gotapi/messageHook/onMessage</a></td><td>直近に受信したメッセージの一覧を取得する。</td></tr>
        <tr><td><a href="#put-gotapimessagehookonmessage">PUT /gotapi/messageHook/onMessage</a></td><td>直近に受信したメッセージ取得イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapimessagehookonmessage">DELETE /gotapi/messageHook/onMessage</a></td><td>直近に受信したメッセージ取得イベントを停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapimessagehookchannel">GET /gotapi/messageHook/channel</a>

### 種別
one-shot

### 概要
チャンネル一覧を取得する。

公開権限が設定されており取得できないチャンネルについて、 取得するかどうかはプラグインの仕様に依存する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">チャンネル</td><td>channels</td><td>array(object)</td><td>Yes</td><td>チャンネルを格納する配列。</td></tr>
        <tr><td></td><td colspan="1">チャンネル識別子</td><td>id</td><td>string</td><td>Yes</td><td>チャンネルを識別するID。</td></tr>
        <tr><td></td><td colspan="1">チャンネル名</td><td>name</td><td>string</td><td>Yes</td><td>チャンネルの名前。</td></tr>
        <tr><td></td><td colspan="1">チャンネルタイプ</td><td>type</td><td>string</td><td>Yes</td><td>チャンネルのタイプ<br> ・facebook<br> ・line<br> ・slack<br>など</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "channels" : [ {
    "id" : "xxxxxxxx",
    "name" : "名前",
    "type" : "slack"
  }, {
    "id" : "xxxxxxxx",
    "name" : "名前",
    "type" : "slack"
  } ]
}</pre>

## <a id="get-gotapimessagehookmessage">GET /gotapi/messageHook/message</a>

### 種別
one-shot

### 概要
直近に受信したメッセージの一覧を取得する。

公開権限が設定されており取得できないメッセージについて、 取得するかどうかはプラグインの仕様に依存する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">メッセージ</td><td>messages</td><td>array(object)</td><td>Yes</td><td>メッセージ情報。</td></tr>
        <tr><td></td><td colspan="1">メッセンジャータイプ</td><td>messagerType</td><td>string</td><td>Yes</td><td>メッセンジャーのタイプ<br> ・facebook<br> ・line<br> ・slack<br>など。</td></tr>
        <tr><td></td><td colspan="1">送信元ID</td><td>from</td><td>long</td><td>Yes</td><td>送信元を識別するID。</td></tr>
        <tr><td></td><td colspan="1">チャンネルID</td><td>channelId</td><td>string</td><td>Yes</td><td>チャンネルを識別するID。</td></tr>
        <tr><td></td><td colspan="1">投稿した時間</td><td>timeStamp</td><td>long</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">投稿した時間の文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>投稿した時間をRFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="1">チャンネル名</td><td>text</td><td>string</td><td>No</td><td>チャンネルの名前。</td></tr>
        <tr><td></td><td colspan="1">リソースURI</td><td>resource</td><td>string</td><td>No</td><td>送られてきたメッセージのリソースへのURI。<br> メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">MimeType</td><td>mimeType</td><td>string</td><td>No</td><td>リソースのタイプ。<br> メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">メッセージタイプ</td><td>messageType</td><td>string</td><td>No</td><td>normal, direct, mention の文字列 （複数になる場合がある「direct,mention」など）<br> ・normal: 通常メッセージ<br> ・direct: ダイレクトメッセージ<br> ・mention: メンション付きメッセージ<br> ＃メンション付きのメッセージのtextはメンション部分が削除されます。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "messages" : [ {
    "messengerType" : "facebook",
    "from" : "abcdef",
    "timeStamp" : 1234567890,
    "timeStampString" : "2015-05-17T10:02:20+09:00",
    "channelId" : "1",
    "text" : "ライトをつけて",
    "resource" : "http://www.gclue.io/a.png",
    "mimeType" : "image/png",
    "messageType" : "direct"
  } ]
}</pre>

## <a id="post-gotapimessagehookmessage">POST /gotapi/messageHook/message</a>

### 種別
one-shot

### 概要
メッセージを投稿する。

権限が設定されており投稿できないメッセージについて、 投稿できるようにするかどうかはプラグインの仕様に依存する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>channelId</td><td>string</td><td>Yes</td><td>チャンネルID。メッセージの投稿先チャンネルID。</td></tr>
        <tr><td>text</td><td>string</td><td>No</td><td>テキスト。送信する文言。<br> リソースURIが指定されていない時は省略できない。</td></tr>
        <tr><td>resource</td><td>string</td><td>No</td><td>リソースURI。画像、音声、映像などのリソースへのURI。<br> テキストが指定されていない時は省略できない。</td></tr>
        <tr><td>mimeType</td><td>string</td><td>No</td><td>MimeType。送信するリソースのタイプ。<br> リソースURIが指定されている時は省略できない。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapimessagehookonmessage">GET /gotapi/messageHook/onMessage</a>

### 種別
one-shot

### 概要
直近に受信したメッセージの一覧を取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">メッセージ</td><td>message</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">メッセンジャータイプ</td><td>messagerType</td><td>string</td><td>Yes</td><td>メッセンジャーのタイプ<br> ・facebook<br> ・line<br> ・slack<br>など。</td></tr>
        <tr><td></td><td colspan="1">送信元ID</td><td>from</td><td>long</td><td>Yes</td><td>送信元を識別するID。</td></tr>
        <tr><td></td><td colspan="1">チャンネルID</td><td>channelId</td><td>string</td><td>Yes</td><td>チャンネルを識別するID。</td></tr>
        <tr><td></td><td colspan="1">投稿した時間</td><td>timeStamp</td><td>long</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">投稿した時間の文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>投稿した時間をRFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="1">チャンネル名</td><td>text</td><td>string</td><td>No</td><td>チャンネルの名前。</td></tr>
        <tr><td></td><td colspan="1">リソースURI</td><td>resource</td><td>string</td><td>No</td><td>送られてきたメッセージのリソースへのURI。<br> メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">MimeType</td><td>mimeType</td><td>string</td><td>No</td><td>リソースのタイプ。<br> メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">メッセージタイプ</td><td>messageType</td><td>string</td><td>No</td><td>normal, direct, mention の文字列 （複数になる場合がある「direct, mention」など）<br> ・normal : 通常メッセージ<br> ・direct : ダイレクトメッセージ<br> ・mention: メンション付きメッセージ<br> ＃メンション付きのメッセージのtextはメンション部分が削除されます。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "message" : {
    "messengerType" : "xxxx",
    "from" : "abcdef",
    "timeStamp" : 1234567890,
    "timeStampString" : "2015-05-17T10:02:20+09:00",
    "channelId" : "1",
    "text" : "ライトをつけて",
    "resource" : "http://org.deviceconnect/test.png",
    "mimeType" : "image/png",
    "messageType" : "direct"
  }
}</pre>

## <a id="put-gotapimessagehookonmessage">PUT /gotapi/messageHook/onMessage</a>

### 種別
event

### 概要
直近に受信したメッセージ取得イベントを開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="2">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="2">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">メッセージ</td><td>message</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">メッセンジャータイプ</td><td>messagerType</td><td>string</td><td>Yes</td><td>メッセンジャーのタイプ<br> ・facebook<br> ・line<br> ・slack<br>など。</td></tr>
        <tr><td></td><td colspan="1">送信元ID</td><td>from</td><td>long</td><td>Yes</td><td>送信元を識別するID。</td></tr>
        <tr><td></td><td colspan="1">チャンネルID</td><td>channelId</td><td>string</td><td>Yes</td><td>チャンネルを識別するID。</td></tr>
        <tr><td></td><td colspan="1">投稿した時間</td><td>timeStamp</td><td>long</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">投稿した時間の文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>投稿した時間をRFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="1">チャンネル名</td><td>text</td><td>string</td><td>No</td><td>チャンネルの名前。</td></tr>
        <tr><td></td><td colspan="1">リソースURI</td><td>resource</td><td>string</td><td>No</td><td>送られてきたメッセージのリソースへのURI。<br> メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">MimeType</td><td>mimeType</td><td>string</td><td>No</td><td>リソースのタイプ。<br> メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">メッセージタイプ</td><td>messageType</td><td>string</td><td>No</td><td>normal, direct, mention の文字列 （複数になる場合がある「direct, mention」など）<br> ・normal : 通常メッセージ<br> ・direct : ダイレクトメッセージ<br> ・mention: メンション付きメッセージ<br> ＃メンション付きのメッセージのtextはメンション部分が削除されます。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "messageHook",
  "attribute" : "onMessage",
  "message" : {
    "messengerType" : "xxxx",
    "from" : "abcdef",
    "timeStamp" : 1234567890,
    "timeStampString" : "2015-05-17T10:02:20+09:00",
    "channelId" : "1",
    "text" : "ライトをつけて",
    "resource" : "http://org.deviceconnect/test.png",
    "mimeType" : "image/png",
    "messageType" : "direct"
  }
}</pre>

## <a id="delete-gotapimessagehookonmessage">DELETE /gotapi/messageHook/onMessage</a>

### 種別
event

### 概要
直近に受信したメッセージ取得イベントを停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
