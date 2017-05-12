## 概要
メッセージ送受信の機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-messagehook-channel">GET /gotapi/messageHook/channel</a></td><td>チャンネル一覧を取得する。</td></tr>
        <tr><td><a href="#get--gotapi-messagehook-message">GET /gotapi/messageHook/message</a></td><td>直近に受信したメッセージの一覧を取得する。</td></tr>
        <tr><td><a href="#post--gotapi-messagehook-message">POST /gotapi/messageHook/message</a></td><td>メッセージを投稿する。</td></tr>
        <tr><td><a href="#get--gotapi-messagehook-onmessage">GET /gotapi/messageHook/onMessage</a></td><td>直近に受信したメッセージの一覧を取得する。</td></tr>
        <tr><td><a href="#put--gotapi-messagehook-onmessage">PUT /gotapi/messageHook/onMessage</a></td><td>直近に受信したメッセージ取得イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-messagehook-onmessage">DELETE /gotapi/messageHook/onMessage</a></td><td>直近に受信したメッセージ取得イベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-messagehook-channel">GET /gotapi/messageHook/channel</a>

### 種別
one-shot

### 概要
チャンネル一覧を取得する。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">channels</td><td>array(object)</td><td>Yes</td><td><b>チャンネル</b><br>チャンネルを格納する配列。</td></tr>
        <tr><td></td><td colspan="1">id</td><td>string</td><td>Yes</td><td><b>チャンネル識別子</b><br>チャンネルを識別するID。</td></tr>
        <tr><td></td><td colspan="1">name</td><td>string</td><td>Yes</td><td><b>チャンネル名</b><br>チャンネルの名前。</td></tr>
        <tr><td></td><td colspan="1">type</td><td>string</td><td>Yes</td><td><b>チャンネルタイプ</b><br>チャンネルのタイプ<br>・facebook<br>・line<br>・slack<br>など</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="get--gotapi-messagehook-message">GET /gotapi/messageHook/message</a>

### 種別
one-shot

### 概要
直近に受信したメッセージの一覧を取得する。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">messages</td><td>array(object)</td><td>Yes</td><td><b>メッセージ</b><br>メッセージ情報。</td></tr>
        <tr><td></td><td colspan="1">messagerType</td><td>string</td><td>Yes</td><td><b>メッセンジャータイプ</b><br>メッセンジャーのタイプ<br>・facebook<br>・line<br>・slack<br>など。</td></tr>
        <tr><td></td><td colspan="1">from</td><td>long</td><td>Yes</td><td><b>送信元ID</b><br></td></tr>
        <tr><td></td><td colspan="1">channelId</td><td>string</td><td>Yes</td><td><b>チャンネルID</b><br>チャンネルを識別するID。</td></tr>
        <tr><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>投稿した時間</b><br></td></tr>
        <tr><td></td><td colspan="1">text</td><td>string</td><td>No</td><td><b>チャンネル名</b><br>チャンネルの名前。</td></tr>
        <tr><td></td><td colspan="1">resource</td><td>string</td><td>No</td><td><b>リソースURI</b><br>送られてきたメッセージのリソースへのURI。<br>メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td><b>MimeType</b><br>リソースのタイプ。<br>メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">messageType</td><td>string</td><td>No</td><td><b>メッセージタイプ</b><br>normal, direct, mention の文字列（複数になる場合がある「direct, mention」など）<br>・normal: 通常メッセージ<br>・direct: ダイレクトメッセージ<br>・mention: メンション付きメッセージ<br>＃メンション付きのメッセージのtextはメンション部分が削除されます。</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
    "channelId" : "1",
    "text" : "ライトをつけて",
    "resource" : "http://www.gclue.io/a.png",
    "mimeType" : "image/png",
    "messageType" : "direct"
  } ]
}</pre>

## <a name="post--gotapi-messagehook-message">POST /gotapi/messageHook/message</a>

### 種別
one-shot

### 概要
メッセージを投稿する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>channelId</td><td>string</td><td>Yes</td><td>チャンネルID。メッセージの投稿先チャンネルID。</td></tr>
        <tr><td>text</td><td>string</td><td>No</td><td>テキスト。送信する文言。<br>リソースURIが指定されていない時は省略できない。</td></tr>
        <tr><td>resource</td><td>string</td><td>No</td><td>リソースURI。画像、音声、映像などのリソースへのURI。<br>テキストが指定されていない時は省略できない。</td></tr>
        <tr><td>mimeType</td><td>string</td><td>No</td><td>MimeType。送信するリソースのタイプ。<br>リソースURIが指定されている時は省略できない。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="get--gotapi-messagehook-onmessage">GET /gotapi/messageHook/onMessage</a>

### 種別
one-shot

### 概要
直近に受信したメッセージの一覧を取得する。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">message</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">messagerType</td><td>string</td><td>Yes</td><td><b>メッセンジャータイプ</b><br>メッセンジャーのタイプ<br>・facebook<br>・line<br>・slack<br>など。</td></tr>
        <tr><td></td><td colspan="1">from</td><td>long</td><td>Yes</td><td><b>送信元ID</b><br></td></tr>
        <tr><td></td><td colspan="1">channelId</td><td>string</td><td>Yes</td><td><b>チャンネルID</b><br>チャンネルを識別するID。</td></tr>
        <tr><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>投稿した時間</b><br></td></tr>
        <tr><td></td><td colspan="1">text</td><td>string</td><td>No</td><td><b>チャンネル名</b><br>チャンネルの名前。</td></tr>
        <tr><td></td><td colspan="1">resource</td><td>string</td><td>No</td><td><b>リソースURI</b><br>送られてきたメッセージのリソースへのURI。<br>メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td><b>MimeType</b><br>リソースのタイプ。<br>メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">messageType</td><td>string</td><td>No</td><td><b>メッセージタイプ</b><br>normal, direct, mention の文字列（複数になる場合がある「direct, mention」など）<br>・normal: 通常メッセージ<br>・direct: ダイレクトメッセージ<br>・mention: メンション付きメッセージ<br>＃メンション付きのメッセージのtextはメンション部分が削除されます。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
    "channelId" : "1",
    "text" : "ライトをつけて",
    "resource" : "http://org.deviceconnect/test.png",
    "mimeType" : "image/png",
    "messageType" : "direct"
  }
}</pre>

## <a name="put--gotapi-messagehook-onmessage">PUT /gotapi/messageHook/onMessage</a>

### 種別
event

### 概要
直近に受信したメッセージ取得イベントを開始する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">message</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">messagerType</td><td>string</td><td>Yes</td><td><b>メッセンジャータイプ</b><br>メッセンジャーのタイプ<br>・facebook<br>・line<br>・slack<br>など。</td></tr>
        <tr><td></td><td colspan="1">from</td><td>long</td><td>Yes</td><td><b>送信元ID</b><br></td></tr>
        <tr><td></td><td colspan="1">channelId</td><td>string</td><td>Yes</td><td><b>チャンネルID</b><br>チャンネルを識別するID。</td></tr>
        <tr><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>投稿した時間</b><br></td></tr>
        <tr><td></td><td colspan="1">text</td><td>string</td><td>No</td><td><b>チャンネル名</b><br>チャンネルの名前。</td></tr>
        <tr><td></td><td colspan="1">resource</td><td>string</td><td>No</td><td><b>リソースURI</b><br>送られてきたメッセージのリソースへのURI。<br>メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td><b>MimeType</b><br>リソースのタイプ。<br>メッセージが指定されていない時は省略されない。</td></tr>
        <tr><td></td><td colspan="1">messageType</td><td>string</td><td>No</td><td><b>メッセージタイプ</b><br>normal, direct, mention の文字列（複数になる場合がある「direct, mention」など）<br>・normal: 通常メッセージ<br>・direct: ダイレクトメッセージ<br>・mention: メンション付きメッセージ<br>＃メンション付きのメッセージのtextはメンション部分が削除されます。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "messageHook",
  "attribute" : "onMessage",
  "message" : {
    "messengerType" : "xxxx",
    "from" : "abcdef",
    "timeStamp" : 1234567890,
    "channelId" : "1",
    "text" : "ライトをつけて",
    "resource" : "http://org.deviceconnect/test.png",
    "mimeType" : "image/png",
    "messageType" : "direct"
  }
}</pre>

## <a name="delete--gotapi-messagehook-onmessage">DELETE /gotapi/messageHook/onMessage</a>

### 種別
event

### 概要
直近に受信したメッセージ取得イベントを停止する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
