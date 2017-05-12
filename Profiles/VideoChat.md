## 概要
スマートデバイスが持つビデオチャットを操作する機能を提供するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-videochat-address">GET /gotapi/videoChat/address</a></td><td>接続先のアドレス一覧を取得する。</td></tr>
        <tr><td><a href="#post--gotapi-videochat-call">POST /gotapi/videoChat/call</a></td><td>VideoChatの接続を行う。</td></tr>
        <tr><td><a href="#delete--gotapi-videochat-call">DELETE /gotapi/videoChat/call</a></td><td>接続中の VideoChat の切断を行う。</td></tr>
        <tr><td><a href="#get--gotapi-videochat-oncall">GET /gotapi/videoChat/onCall</a></td><td>通話開始イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-videochat-oncall">PUT /gotapi/videoChat/onCall</a></td><td>通話開始イベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-videochat-oncall">DELETE /gotapi/videoChat/onCall</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-videochat-onhangup">GET /gotapi/videoChat/onHangup</a></td><td>VideoChatの切断イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-videochat-onhangup">PUT /gotapi/videoChat/onHangup</a></td><td>VideoChatの切断イベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-videochat-onhangup">DELETE /gotapi/videoChat/onHangup</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-videochat-onincoming">GET /gotapi/videoChat/onIncoming</a></td><td>他デバイスからの着信イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-videochat-onincoming">PUT /gotapi/videoChat/onIncoming</a></td><td>他デバイスからの着信イベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-videochat-onincoming">DELETE /gotapi/videoChat/onIncoming</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-videochat-profile">GET /gotapi/videoChat/profile</a></td><td>プロフィール情報を取得する。</td></tr>
        <tr><td><a href="#put--gotapi-videochat-profile">PUT /gotapi/videoChat/profile</a></td><td>プロフィールを更新する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-videochat-address">GET /gotapi/videoChat/address</a>

### 種別
one-shot

### 概要
接続先のアドレス一覧を取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>addressId</td><td>string</td><td>No</td><td>アドレスID。指定しない場合は、接続できるすべてのアドレスを返却する。指定した場合は、接続先アドレスに対応する情報のみ取得できる。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">addresses</td><td>array(object)</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">name</td><td>string</td><td>Yes</td><td>デバイス名</td></tr>
        <tr><td></td><td colspan="1">addressId</td><td>string</td><td>Yes</td><td>接続先のアドレス</td></tr>
        <tr><td></td><td colspan="1">status</td><td>string</td><td>Yes</td><td>デバイスの状態<br><ul><li>idle: 待機状態</li><li>calling: 発信状態</li><li>talking: 通話中</li></ul></td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0,
  "addresses" : [ {
    "name" : "Sample 1",
    "addressId" : "xxxxxx",
    "status" : "idle"
  }, {
    "name" : "Sample 2",
    "addressId" : "xxxxx",
    "status" : "calling"
  }, {
    "name" : "Sample 3",
    "addressId" : "xxxxx",
    "status" : "talking"
  } ]
}</pre>

## <a name="post--gotapi-videochat-call">POST /gotapi/videoChat/call</a>

### 種別
one-shot

### 概要
VideoChatの接続を行う。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID</td></tr>
        <tr><td>addressId</td><td>string</td><td>Yes</td><td>接続先のアドレス。</td></tr>
        <tr><td>video</td><td>string</td><td>No</td><td>映像リソースURI。<br><ul><li>true: デバイス標準のカメラから取得できる映像を利用する。</li><li>false: 映像リソースを利用しない。</li><li>URI: 指定されたURIの映像リソースを利用する。</li></ul><br>省略された場合は、trueと同じ扱い。</td></tr>
        <tr><td>audio</td><td>string</td><td>No</td><td>音声リソースURI。<br><ul><li>true: デバイス標準のマイクから取得できる映像を利用する。</li><li>false: 音声リソースを利用しない。</li><li>URL: 指定されたURIの音声リソースを利用する。</li></ul><br>省略された場合は、trueと同じ扱い。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
        <tr><td>outputs</td><td>string</td><td>No</td><td>出力設定。<br><ul><li>host: HOST表示</li><li>app: アプリケーション表示</li></ul><br>ホストデバイスの画面上に表示する場合はhostを指定する。省略された場合はhost指定として動作する。アプリケーション等でURIを参照して表示する場合は、appを指定する。</td></tr>
        <tr><td>audioSampleRate</td><td>integer</td><td>No</td><td>サンプリング周波数。<br><ul><li>48000</li><li>44100</li><li>32000</li><li>22050</li></ul><br>サンプリング周波数を設定する。省略された場合は48000。</td></tr>
        <tr><td>audioBitDepth</td><td>string</td><td>No</td><td>量子化ビット数。<br><ul><li>PCM_8BIT</li><li>PCM_16BIT</li><li>PCM_FLOAT</li></ul><br>量子化ビット数を設定する。省略された場合はPCM_FLOAT。</td></tr>
        <tr><td>audioChannel</td><td>string</td><td>No</td><td>チャンネル数。<br><ul><li>Monaural</li><li>Stereo</li></ul><br>チャンネル数を設定する。省略され場合は、Monaural。</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a name="delete--gotapi-videochat-call">DELETE /gotapi/videoChat/call</a>

### 種別
one-shot

### 概要
接続中の VideoChat の切断を行う。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>addressId</td><td>string</td><td>Yes</td><td>接続先のアドレス。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a name="get--gotapi-videochat-oncall">GET /gotapi/videoChat/onCall</a>

### 種別
one-shot

### 概要
通話開始イベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="4">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="4">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="4">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="4">oncall</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="3">name</td><td>string</td><td>Yes</td><td>発信元のデバイスの名前。</td></tr>
        <tr><td></td><td colspan="3">addressId</td><td>string</td><td>Yes</td><td>発信元のデバイスのアドレス。</td></tr>
        <tr><td></td><td colspan="3">remote</td><td>object</td><td>No</td><td>相手局リソース情報</td></tr>
        <tr><td></td><td></td><td colspan="2">video</td><td>object</td><td>No</td><td>映像関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">uri</td><td>string</td><td>No</td><td>映像のリソースURI。省略された場合は映像無し。但し、videoとaudioの両方が省略されることは無い</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td>映像リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">frameRate</td><td>float</td><td>No</td><td>映像リソースのフレームレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">width</td><td>integer</td><td>No</td><td>通知時点での幅（可変）</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">height</td><td>integer</td><td>No</td><td>通知時点での高さ（可変）</td></tr>
        <tr><td></td><td></td><td colspan="2">audio</td><td>object</td><td>No</td><td>音声関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">uri</td><td>string</td><td>No</td><td>音声のリソースURI。省略された場合は音声無し。但し、videoとaudioの両方が省略されることは無い。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td>音声リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">sampleRate</td><td>integer</td><td>No</td><td>音声リソースのサンプルレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">channels</td><td>integer</td><td>No</td><td>音声リソースのチャンネル数。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">sampleSize</td><td>integer</td><td>No</td><td>音声リソースのサンプルサイズ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">blockSize</td><td>integer</td><td>No</td><td>音声リソースのブロックサイズ。</td></tr>
        <tr><td></td><td colspan="3">local</td><td>object</td><td>No</td><td>自局リソース情報</td></tr>
        <tr><td></td><td></td><td colspan="2">video</td><td>object</td><td>No</td><td>映像関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">uri</td><td>string</td><td>No</td><td>映像のリソースURI。省略された場合は映像無し。但し、videoとaudioの両方が省略されることは無い</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td>映像リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">frameRate</td><td>float</td><td>No</td><td>映像リソースのフレームレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">width</td><td>integer</td><td>No</td><td>通知時点での幅（可変）</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">height</td><td>integer</td><td>No</td><td>通知時点での高さ（可変）</td></tr>
        <tr><td></td><td></td><td colspan="2">audio</td><td>object</td><td>No</td><td>音声関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">uri</td><td>string</td><td>No</td><td>音声のリソースURI。省略された場合は音声無し。但し、videoとaudioの両方が省略されることは無い。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td>音声リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">sampleRate</td><td>integer</td><td>No</td><td>音声リソースのサンプルレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">channels</td><td>integer</td><td>No</td><td>音声リソースのチャンネル数。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">sampleSize</td><td>integer</td><td>No</td><td>音声リソースのサンプルサイズ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">blockSize</td><td>integer</td><td>No</td><td>音声リソースのブロックサイズ。</td></tr>
        <tr><td colspan="4">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="4">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0,
  "oncall" : [ {
    "name" : "xxxx",
    "addressId" : "xxxx"
  } ]
}</pre>

## <a name="put--gotapi-videochat-oncall">PUT /gotapi/videoChat/onCall</a>

### 種別
event

### 概要
通話開始イベントの受信を開始する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="4">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="4">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="4">oncall</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="3">name</td><td>string</td><td>Yes</td><td>発信元のデバイスの名前。</td></tr>
        <tr><td></td><td colspan="3">addressId</td><td>string</td><td>Yes</td><td>発信元のデバイスのアドレス。</td></tr>
        <tr><td></td><td colspan="3">remote</td><td>object</td><td>No</td><td>相手局リソース情報</td></tr>
        <tr><td></td><td></td><td colspan="2">video</td><td>object</td><td>No</td><td>映像関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">uri</td><td>string</td><td>No</td><td>映像のリソースURI。省略された場合は映像無し。但し、videoとaudioの両方が省略されることは無い</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td>映像リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">frameRate</td><td>float</td><td>No</td><td>映像リソースのフレームレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">width</td><td>integer</td><td>No</td><td>通知時点での幅（可変）</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">height</td><td>integer</td><td>No</td><td>通知時点での高さ（可変）</td></tr>
        <tr><td></td><td></td><td colspan="2">audio</td><td>object</td><td>No</td><td>音声関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">uri</td><td>string</td><td>No</td><td>音声のリソースURI。省略された場合は音声無し。但し、videoとaudioの両方が省略されることは無い。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td>音声リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">sampleRate</td><td>integer</td><td>No</td><td>音声リソースのサンプルレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">channels</td><td>integer</td><td>No</td><td>音声リソースのチャンネル数。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">sampleSize</td><td>integer</td><td>No</td><td>音声リソースのサンプルサイズ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">blockSize</td><td>integer</td><td>No</td><td>音声リソースのブロックサイズ。</td></tr>
        <tr><td></td><td colspan="3">local</td><td>object</td><td>No</td><td>自局リソース情報</td></tr>
        <tr><td></td><td></td><td colspan="2">video</td><td>object</td><td>No</td><td>映像関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">uri</td><td>string</td><td>No</td><td>映像のリソースURI。省略された場合は映像無し。但し、videoとaudioの両方が省略されることは無い</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td>映像リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">frameRate</td><td>float</td><td>No</td><td>映像リソースのフレームレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">width</td><td>integer</td><td>No</td><td>通知時点での幅（可変）</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">height</td><td>integer</td><td>No</td><td>通知時点での高さ（可変）</td></tr>
        <tr><td></td><td></td><td colspan="2">audio</td><td>object</td><td>No</td><td>音声関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">uri</td><td>string</td><td>No</td><td>音声のリソースURI。省略された場合は音声無し。但し、videoとaudioの両方が省略されることは無い。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">mimeType</td><td>string</td><td>No</td><td>音声リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">sampleRate</td><td>integer</td><td>No</td><td>音声リソースのサンプルレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">channels</td><td>integer</td><td>No</td><td>音声リソースのチャンネル数。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">sampleSize</td><td>integer</td><td>No</td><td>音声リソースのサンプルサイズ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">blockSize</td><td>integer</td><td>No</td><td>音声リソースのブロックサイズ。</td></tr>
        <tr><td colspan="4">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="4">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="4">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "servieId" : "xxxxx",
  "profile" : "videochat",
  "attribute" : "oncall",
  "oncall" : [ {
    "name" : "xxxx",
    "addressId" : "xxxx"
  } ]
}</pre>

## <a name="delete--gotapi-videochat-oncall">DELETE /gotapi/videoChat/onCall</a>

### 種別
event

### 概要
当該イベントの通知を停止する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a name="get--gotapi-videochat-onhangup">GET /gotapi/videoChat/onHangup</a>

### 種別
one-shot

### 概要
VideoChatの切断イベントを取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">hangup</td><td>object</td><td>Yes</td><td>発信元デバイスの情報を格納したオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">addressId</td><td>string</td><td>Yes</td><td>発信元のデバイスのアドレス。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0,
  "hangup" : {
    "addressId" : "xxxx"
  }
}</pre>

## <a name="put--gotapi-videochat-onhangup">PUT /gotapi/videoChat/onHangup</a>

### 種別
event

### 概要
VideoChatの切断イベントの受信を開始する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="2">hangup</td><td>object</td><td>Yes</td><td>発信元デバイスの情報を格納したオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">addressId</td><td>string</td><td>Yes</td><td>発信元のデバイスのアドレス。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "servieId" : "xxxxx",
  "profile" : "videochat",
  "attribute" : "hangup",
  "hangup" : {
    "addressId" : "xxxx"
  }
}</pre>

## <a name="delete--gotapi-videochat-onhangup">DELETE /gotapi/videoChat/onHangup</a>

### 種別
event

### 概要
当該イベントの通知を停止する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a name="get--gotapi-videochat-onincoming">GET /gotapi/videoChat/onIncoming</a>

### 種別
one-shot

### 概要
他デバイスからの着信イベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">incoming</td><td>object</td><td>Yes</td><td>発信元デバイスの情報を格納したオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">name</td><td>string</td><td>Yes</td><td>発信元デバイスの名前。</td></tr>
        <tr><td></td><td colspan="1">addressId</td><td>string</td><td>Yes</td><td>発信元のデバイスのアドレス。</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0,
  "incoming" : {
    "name" : "xxxx",
    "addressId" : "xxxx"
  }
}</pre>

## <a name="put--gotapi-videochat-onincoming">PUT /gotapi/videoChat/onIncoming</a>

### 種別
event

### 概要
他デバイスからの着信イベントの受信を開始する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">incoming</td><td>object</td><td>Yes</td><td>発信元デバイスの情報を格納したオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">name</td><td>string</td><td>Yes</td><td>発信元デバイスの名前。</td></tr>
        <tr><td></td><td colspan="1">addressId</td><td>string</td><td>Yes</td><td>発信元のデバイスのアドレス。</td></tr>
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "servieId" : "xxxxx",
  "profile" : "videochat",
  "attribute" : "incoming",
  "incoming" : {
    "name" : "xxxx",
    "addressId" : "xxxx"
  }
}</pre>

## <a name="delete--gotapi-videochat-onincoming">DELETE /gotapi/videoChat/onIncoming</a>

### 種別
event

### 概要
当該イベントの通知を停止する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a name="get--gotapi-videochat-profile">GET /gotapi/videoChat/profile</a>

### 種別
one-shot

### 概要
プロフィール情報を取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">name</td><td>string</td><td>Yes</td><td>デバイス自身の名前</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">addressId</td><td>string</td><td>Yes</td><td>デバイス自身の名前</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0,
  "name" : "WebRTC Service",
  "addressId" : "xxxxx"
}</pre>

## <a name="put--gotapi-videochat-profile">PUT /gotapi/videoChat/profile</a>

### 種別
one-shot

### 概要
プロフィールを更新する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>name</td><td>string</td><td>Yes</td><td>デバイスに付ける新規の名前</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>
