## 概要
スマートデバイスが持つビデオチャットを操作する機能を提供するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapivideochataddress">GET /gotapi/videoChat/address</a></td><td>接続先のアドレス一覧を取得する。</td></tr>
        <tr><td><a href="#post-gotapivideochatcall">POST /gotapi/videoChat/call</a></td><td>VideoChatの接続を行う。</td></tr>
        <tr><td><a href="#delete-gotapivideochatcall">DELETE /gotapi/videoChat/call</a></td><td>接続中の VideoChat の切断を行う。</td></tr>
        <tr><td><a href="#get-gotapivideochatoncall">GET /gotapi/videoChat/onCall</a></td><td>通話開始イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapivideochatoncall">PUT /gotapi/videoChat/onCall</a></td><td>通話開始イベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapivideochatoncall">DELETE /gotapi/videoChat/onCall</a></td><td>通話開始イベントの受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapivideochatonhangup">GET /gotapi/videoChat/onHangup</a></td><td>VideoChatの切断イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapivideochatonhangup">PUT /gotapi/videoChat/onHangup</a></td><td>VideoChatの切断イベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapivideochatonhangup">DELETE /gotapi/videoChat/onHangup</a></td><td>VideoChatの切断イベントの受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapivideochatonincoming">GET /gotapi/videoChat/onIncoming</a></td><td>他デバイスからの着信イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapivideochatonincoming">PUT /gotapi/videoChat/onIncoming</a></td><td>他デバイスからの着信イベントの通知を開始する。</td></tr>
        <tr><td><a href="#delete-gotapivideochatonincoming">DELETE /gotapi/videoChat/onIncoming</a></td><td>他デバイスからの着信イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get-gotapivideochatprofile">GET /gotapi/videoChat/profile</a></td><td>プロフィール情報を取得する。</td></tr>
        <tr><td><a href="#put-gotapivideochatprofile">PUT /gotapi/videoChat/profile</a></td><td>プロフィールを更新する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapivideochataddress">GET /gotapi/videoChat/address</a>

### 種別
one-shot

### 概要
接続先のアドレス一覧を取得する。

WebRTCサービスによって情報の内容が違ってくる。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>addressId</td><td>string</td><td>No</td><td>アドレスID。指定しない場合は、接続できるすべてのアドレスを返却する。<br> 指定した場合は、接続先アドレスに対応する情報のみ取得できる。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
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
        <tr><td colspan="2">アドレス一覧</td><td>addresses</td><td>array(object)</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">デバイス名</td><td>name</td><td>string</td><td>Yes</td><td>接続先のデバイス名。</td></tr>
        <tr><td></td><td colspan="1">アドレスID</td><td>addressId</td><td>string</td><td>Yes</td><td>接続先のアドレスID。</td></tr>
        <tr><td></td><td colspan="1">状態</td><td>status</td><td>string</td><td>Yes</td><td>デバイスの状態<br> <ul> <li>idle: 待機状態</li> <li>calling: 発信状態</li> <li>talking: 通話中</li> </ul></td></tr>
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

## <a id="post-gotapivideochatcall">POST /gotapi/videoChat/call</a>

### 種別
one-shot

### 概要
VideoChatの接続を行う。

WebRTCサービスによって挙動が違ってくる。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID</td></tr>
        <tr><td>addressId</td><td>string</td><td>Yes</td><td>接続先のアドレス。</td></tr>
        <tr><td>video</td><td>string</td><td>No</td><td>映像リソースURI。<br> <ul> <li>true: デバイス標準のカメラから取得できる映像を利用する。</li> <li>false: 映像リソースを利用しない。</li> <li>URI: 指定されたURIの映像リソースを利用する。</li> </ul><br> 省略された場合は、trueと同じ扱い。</td></tr>
        <tr><td>audio</td><td>string</td><td>No</td><td>音声リソースURI。<br> <ul> <li>true: デバイス標準のマイクから取得できる映像を利用する。</li> <li>false: 音声リソースを利用しない。</li> <li>URL: 指定されたURIの音声リソースを利用する。</li> </ul><br> 省略された場合は、trueと同じ扱い。</td></tr>
        <tr><td>config</td><td>string</td><td>No</td><td>コンフィグ。必要に応じてAPIキーなどを格納する任意の文字列。<br> 必要に応じてAPIキーなどを格納する任意の文字列。</td></tr>
        <tr><td>outputs</td><td>string</td><td>No</td><td>出力設定。<br> <ul> <li>host: HOST表示</li> <li>app: アプリケーション表示</li> </ul><br> ホストデバイスの画面上に表示する場合はhostを指定する。<br> 省略された場合はhost指定として動作する。<br> アプリケーション等でURIを参照して表示する場合は、appを指定する。</td></tr>
        <tr><td>audioSampleRate</td><td>integer</td><td>No</td><td>サンプリング周波数。<br> <ul> <li>48000</li> <li>44100</li> <li>32000</li> <li>22050</li> </ul><br> サンプリング周波数を設定する。省略された場合は48000。</td></tr>
        <tr><td>audioBitDepth</td><td>string</td><td>No</td><td>量子化ビット数。<br> <ul> <li>PCM_8BIT</li> <li>PCM_16BIT</li> <li>PCM_FLOAT</li> </ul><br> 量子化ビット数を設定する。省略された場合はPCM_FLOAT。</td></tr>
        <tr><td>audioChannel</td><td>string</td><td>No</td><td>チャンネル数。<br> <ul> <li>Monaural</li> <li>Stereo</li> </ul><br> チャンネル数を設定する。省略され場合は、Monaural。</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a id="delete-gotapivideochatcall">DELETE /gotapi/videoChat/call</a>

### 種別
one-shot

### 概要
接続中の VideoChat の切断を行う。

WebRTCサービスによって挙動が違ってくる。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a id="get-gotapivideochatoncall">GET /gotapi/videoChat/onCall</a>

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
        <tr><th colspan="4">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="4">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="4">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="4">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="4">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="4">発信元情報</td><td>oncall</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="3">デバイス名</td><td>name</td><td>string</td><td>Yes</td><td>発信元のデバイス名。</td></tr>
        <tr><td></td><td colspan="3">アドレスID</td><td>addressId</td><td>string</td><td>Yes</td><td>発信元のアドレスID。</td></tr>
        <tr><td></td><td colspan="3">相手局リソース情報</td><td>remote</td><td>object</td><td>No</td><td>相手局リソース情報</td></tr>
        <tr><td></td><td></td><td colspan="2">映像関連情報</td><td>video</td><td>object</td><td>No</td><td>映像関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">映像リソースURI</td><td>uri</td><td>string</td><td>No</td><td>映像のリソースURI。省略された場合は映像無し。<br> 但し、videoとaudioの両方が省略されることは無い</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">MIMEタイプ</td><td>mimeType</td><td>string</td><td>No</td><td>映像リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">フレームレート</td><td>frameRate</td><td>float</td><td>No</td><td>映像リソースのフレームレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">幅</td><td>width</td><td>integer</td><td>No</td><td>通知時点での幅（可変）</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">高さ</td><td>height</td><td>integer</td><td>No</td><td>通知時点での高さ（可変）</td></tr>
        <tr><td></td><td></td><td colspan="2">音声関連情報</td><td>audio</td><td>object</td><td>No</td><td>音声関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">音声リソースURI</td><td>uri</td><td>string</td><td>No</td><td>音声のリソースURI。省略された場合は音声無し。<br> 但し、videoとaudioの両方が省略されることは無い。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">MIMEタイプ</td><td>mimeType</td><td>string</td><td>No</td><td>音声リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">サンプルレート</td><td>sampleRate</td><td>integer</td><td>No</td><td>音声リソースのサンプルレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">チャンネル数</td><td>channels</td><td>integer</td><td>No</td><td>音声リソースのチャンネル数。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">サンプルサイズ</td><td>sampleSize</td><td>integer</td><td>No</td><td>音声リソースのサンプルサイズ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">ブロックサイズ</td><td>blockSize</td><td>integer</td><td>No</td><td>音声リソースのブロックサイズ。</td></tr>
        <tr><td></td><td colspan="3">自局リソース情報</td><td>local</td><td>object</td><td>No</td><td>自局リソース情報</td></tr>
        <tr><td></td><td></td><td colspan="2">映像関連情報</td><td>video</td><td>object</td><td>No</td><td>映像関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">映像リソースURI</td><td>uri</td><td>string</td><td>No</td><td>映像のリソースURI。省略された場合は映像無し。<br> 但し、videoとaudioの両方が省略されることは無い</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">MIMEタイプ</td><td>mimeType</td><td>string</td><td>No</td><td>映像リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">フレームレート</td><td>frameRate</td><td>float</td><td>No</td><td>映像リソースのフレームレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">幅</td><td>width</td><td>integer</td><td>No</td><td>通知時点での幅（可変）</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">高さ</td><td>height</td><td>integer</td><td>No</td><td>通知時点での高さ（可変）</td></tr>
        <tr><td></td><td></td><td colspan="2">音声関連情報</td><td>audio</td><td>object</td><td>No</td><td>音声関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">音声リソースURI</td><td>uri</td><td>string</td><td>No</td><td>音声のリソースURI。省略された場合は音声無し。<br> 但し、videoとaudioの両方が省略されることは無い。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">MIMEタイプ</td><td>mimeType</td><td>string</td><td>No</td><td>音声リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">サンプルレート</td><td>sampleRate</td><td>integer</td><td>No</td><td>音声リソースのサンプルレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">チャンネル数</td><td>channels</td><td>integer</td><td>No</td><td>音声リソースのチャンネル数。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">サンプルサイズ</td><td>sampleSize</td><td>integer</td><td>No</td><td>音声リソースのサンプルサイズ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">ブロックサイズ</td><td>blockSize</td><td>integer</td><td>No</td><td>音声リソースのブロックサイズ。</td></tr>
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

## <a id="put-gotapivideochatoncall">PUT /gotapi/videoChat/onCall</a>

### 種別
event

### 概要
通話開始イベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="4">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="4">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="4">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="4">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="4">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="4">発信元情報</td><td>oncall</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="3">デバイス名</td><td>name</td><td>string</td><td>Yes</td><td>発信元のデバイス名。</td></tr>
        <tr><td></td><td colspan="3">アドレスID</td><td>addressId</td><td>string</td><td>Yes</td><td>発信元のアドレスID。</td></tr>
        <tr><td></td><td colspan="3">相手局リソース情報</td><td>remote</td><td>object</td><td>No</td><td>相手局リソース情報</td></tr>
        <tr><td></td><td></td><td colspan="2">映像関連情報</td><td>video</td><td>object</td><td>No</td><td>映像関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">映像リソースURI</td><td>uri</td><td>string</td><td>No</td><td>映像のリソースURI。省略された場合は映像無し。<br> 但し、videoとaudioの両方が省略されることは無い</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">MIMEタイプ</td><td>mimeType</td><td>string</td><td>No</td><td>映像リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">フレームレート</td><td>frameRate</td><td>float</td><td>No</td><td>映像リソースのフレームレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">幅</td><td>width</td><td>integer</td><td>No</td><td>通知時点での幅（可変）</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">高さ</td><td>height</td><td>integer</td><td>No</td><td>通知時点での高さ（可変）</td></tr>
        <tr><td></td><td></td><td colspan="2">音声関連情報</td><td>audio</td><td>object</td><td>No</td><td>音声関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">音声リソースURI</td><td>uri</td><td>string</td><td>No</td><td>音声のリソースURI。省略された場合は音声無し。<br> 但し、videoとaudioの両方が省略されることは無い。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">MIMEタイプ</td><td>mimeType</td><td>string</td><td>No</td><td>音声リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">サンプルレート</td><td>sampleRate</td><td>integer</td><td>No</td><td>音声リソースのサンプルレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">チャンネル数</td><td>channels</td><td>integer</td><td>No</td><td>音声リソースのチャンネル数。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">サンプルサイズ</td><td>sampleSize</td><td>integer</td><td>No</td><td>音声リソースのサンプルサイズ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">ブロックサイズ</td><td>blockSize</td><td>integer</td><td>No</td><td>音声リソースのブロックサイズ。</td></tr>
        <tr><td></td><td colspan="3">自局リソース情報</td><td>local</td><td>object</td><td>No</td><td>自局リソース情報</td></tr>
        <tr><td></td><td></td><td colspan="2">映像関連情報</td><td>video</td><td>object</td><td>No</td><td>映像関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">映像リソースURI</td><td>uri</td><td>string</td><td>No</td><td>映像のリソースURI。省略された場合は映像無し。<br> 但し、videoとaudioの両方が省略されることは無い</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">MIMEタイプ</td><td>mimeType</td><td>string</td><td>No</td><td>映像リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">フレームレート</td><td>frameRate</td><td>float</td><td>No</td><td>映像リソースのフレームレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">幅</td><td>width</td><td>integer</td><td>No</td><td>通知時点での幅（可変）</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">高さ</td><td>height</td><td>integer</td><td>No</td><td>通知時点での高さ（可変）</td></tr>
        <tr><td></td><td></td><td colspan="2">音声関連情報</td><td>audio</td><td>object</td><td>No</td><td>音声関連情報</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">音声リソースURI</td><td>uri</td><td>string</td><td>No</td><td>音声のリソースURI。省略された場合は音声無し。<br> 但し、videoとaudioの両方が省略されることは無い。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">MIMEタイプ</td><td>mimeType</td><td>string</td><td>No</td><td>音声リソースのMIMEタイプ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">サンプルレート</td><td>sampleRate</td><td>integer</td><td>No</td><td>音声リソースのサンプルレート。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">チャンネル数</td><td>channels</td><td>integer</td><td>No</td><td>音声リソースのチャンネル数。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">サンプルサイズ</td><td>sampleSize</td><td>integer</td><td>No</td><td>音声リソースのサンプルサイズ。</td></tr>
        <tr><td></td><td></td><td></td><td colspan="1">ブロックサイズ</td><td>blockSize</td><td>integer</td><td>No</td><td>音声リソースのブロックサイズ。</td></tr>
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

## <a id="delete-gotapivideochatoncall">DELETE /gotapi/videoChat/onCall</a>

### 種別
event

### 概要
通話開始イベントの受信を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a id="get-gotapivideochatonhangup">GET /gotapi/videoChat/onHangup</a>

### 種別
one-shot

### 概要
VideoChatの切断イベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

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
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">接続先情報</td><td>hangup</td><td>object</td><td>Yes</td><td>接続先のデバイスの情報を格納したオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">アドレス</td><td>addressId</td><td>string</td><td>Yes</td><td>接続先のアドレスID。</td></tr>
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

## <a id="put-gotapivideochatonhangup">PUT /gotapi/videoChat/onHangup</a>

### 種別
event

### 概要
VideoChatの切断イベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="2">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="2">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">接続先情報</td><td>hangup</td><td>object</td><td>Yes</td><td>接続先のデバイスの情報を格納したオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">アドレス</td><td>addressId</td><td>string</td><td>Yes</td><td>接続先のアドレスID。</td></tr>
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

## <a id="delete-gotapivideochatonhangup">DELETE /gotapi/videoChat/onHangup</a>

### 種別
event

### 概要
VideoChatの切断イベントの受信を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a id="get-gotapivideochatonincoming">GET /gotapi/videoChat/onIncoming</a>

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
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">発信元情報</td><td>incoming</td><td>object</td><td>Yes</td><td>発信元デバイスの情報を格納したオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">デバイス名</td><td>name</td><td>string</td><td>Yes</td><td>発信元のデバイス名。</td></tr>
        <tr><td></td><td colspan="1">アドレスID</td><td>addressId</td><td>string</td><td>Yes</td><td>発信元のアドレスID。</td></tr>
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

## <a id="put-gotapivideochatonincoming">PUT /gotapi/videoChat/onIncoming</a>

### 種別
event

### 概要
他デバイスからの着信イベントの通知を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="2">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="2">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">発信元情報</td><td>incoming</td><td>object</td><td>Yes</td><td>発信元デバイスの情報を格納したオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">デバイス名</td><td>name</td><td>string</td><td>Yes</td><td>発信元のデバイス名。</td></tr>
        <tr><td></td><td colspan="1">アドレスID</td><td>addressId</td><td>string</td><td>Yes</td><td>発信元のアドレスID。</td></tr>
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

## <a id="delete-gotapivideochatonincoming">DELETE /gotapi/videoChat/onIncoming</a>

### 種別
event

### 概要
他デバイスからの着信イベントの通知を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>

## <a id="get-gotapivideochatprofile">GET /gotapi/videoChat/profile</a>

### 種別
one-shot

### 概要
プロフィール情報を取得する。

WebRTCサービスによって情報の内容が違ってくる。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">名前</td><td>name</td><td>string</td><td>Yes</td><td>デバイス自身の名前。</td></tr>
        <tr><td colspan="1">アドレスID</td><td>addressId</td><td>string</td><td>Yes</td><td>デバイス自身のアドレスID。</td></tr>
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

## <a id="put-gotapivideochatprofile">PUT /gotapi/videoChat/profile</a>

### 種別
one-shot

### 概要
プロフィールを更新する。

WebRTCサービスによって情報の内容が違ってくる。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>
