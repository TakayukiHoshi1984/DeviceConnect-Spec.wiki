## 概要
スマートデバイスによる写真撮影、動画録画または音声録音などの操作を行うAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapimediastreamrecordingmediarecorder">GET /gotapi/mediaStreamRecording/mediaRecorder</a></td><td>スマートデバイスから使用可能なレコーダーの一覧を取得する。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingmutetrack">PUT /gotapi/mediaStreamRecording/muteTrack</a></td><td>スマートデバイスに対して動画撮影や音声録音のミュートリクエストを送る。</td></tr>
        <tr><td><a href="#get-gotapimediastreamrecordingonphoto">GET /gotapi/mediaStreamRecording/onPhoto</a></td><td>スマートデバイスの写真撮影通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingonphoto">PUT /gotapi/mediaStreamRecording/onPhoto</a></td><td>スマートデバイスの写真撮影通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapimediastreamrecordingonphoto">DELETE /gotapi/mediaStreamRecording/onPhoto</a></td><td>スマートデバイスの写真撮影通知イベントを停止する。</td></tr>
        <tr><td><a href="#get-gotapimediastreamrecordingonrecordingchange">GET /gotapi/mediaStreamRecording/onRecordingChange</a></td><td>スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知イベントを 取得する。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingonrecordingchange">PUT /gotapi/mediaStreamRecording/onRecordingChange</a></td><td>スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知イベントを 開始する。</td></tr>
        <tr><td><a href="#delete-gotapimediastreamrecordingonrecordingchange">DELETE /gotapi/mediaStreamRecording/onRecordingChange</a></td><td>スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知イベントを 停止する。</td></tr>
        <tr><td><a href="#get-gotapimediastreamrecordingoptions">GET /gotapi/mediaStreamRecording/options</a></td><td>スマートデバイスからサポートしている写真撮影、 動画撮影や音声録音のオプションを取得する。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingoptions">PUT /gotapi/mediaStreamRecording/options</a></td><td>スマートデバイスからサポートしている写真撮影、 動画撮影や音声録音のオプションを設定する。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingpause">PUT /gotapi/mediaStreamRecording/pause</a></td><td>スマートデバイスに対して動画撮影または音声録音の一時停止リクエストを送る。</td></tr>
        <tr><td><a href="#get-gotapimediastreamrecordingpreview">GET /gotapi/mediaStreamRecording/preview</a></td><td>スマートデバイスでの動画撮影中に、動画のプレビュー画像を取得する。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingpreview">PUT /gotapi/mediaStreamRecording/preview</a></td><td>スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapimediastreamrecordingpreview">DELETE /gotapi/mediaStreamRecording/preview</a></td><td>スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を停止する。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingpreviewmute">PUT /gotapi/mediaStreamRecording/preview/mute</a></td><td>音声が付加されているPreview映像に対し、 その映像の音声をミュート状態にするリクエストを送る。</td></tr>
        <tr><td><a href="#delete-gotapimediastreamrecordingpreviewmute">DELETE /gotapi/mediaStreamRecording/preview/mute</a></td><td>音声が付加されているPreview映像に対し、 その映像の音声のミュート状態を解除するリクエストを送る。</td></tr>
        <tr><td><a href="#post-gotapimediastreamrecordingrecord">POST /gotapi/mediaStreamRecording/record</a></td><td>スマートデバイスに対して、動画撮影や音声録音の開始リクエストを送る。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingresume">PUT /gotapi/mediaStreamRecording/resume</a></td><td>スマートデバイスに対して一時停止状態にある動画撮影または音声録音の 再開リクエストを送る。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingstop">PUT /gotapi/mediaStreamRecording/stop</a></td><td>スマートデバイスに対して動画撮影または音声録音の終了リクエストを送る。</td></tr>
        <tr><td><a href="#post-gotapimediastreamrecordingtakephoto">POST /gotapi/mediaStreamRecording/takePhoto</a></td><td>スマートデバイスに対して写真撮影リクエストを送る。</td></tr>
        <tr><td><a href="#put-gotapimediastreamrecordingunmutetrack">PUT /gotapi/mediaStreamRecording/unmuteTrack</a></td><td>スマートデバイスに対して動画撮影や音声録音のミュート解除リクエストを送る。</td></tr>
    </tbody>
</table>


## <a id="get-gotapimediastreamrecordingmediarecorder">GET /gotapi/mediaStreamRecording/mediaRecorder</a>

### 種別
one-shot

### 概要
スマートデバイスから使用可能なレコーダーの一覧を取得する。

ストリーミング配信する機能をレコーダーとして扱うことができる。 例えば、スマートフォンのカメラの映像や スマートフォンのデスクトップのスクリーンキャストなどをレコーダとして扱ったりすることができる。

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
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">レコーダーリスト</td><td>recorders</td><td>array(object)</td><td>Yes</td><td>レコーダー情報の配列。</td></tr>
        <tr><td></td><td colspan="2">レコーダーID</td><td>id</td><td>string</td><td>Yes</td><td>レコーダーを識別するID。</td></tr>
        <tr><td></td><td colspan="2">レコーダー名</td><td>name</td><td>string</td><td>Yes</td><td>レコーダー名。</td></tr>
        <tr><td></td><td colspan="2">レコーダーの状態</td><td>state</td><td>string</td><td>Yes</td><td>レコーダーの状態。</td></tr>
        <tr><td></td><td colspan="2">MIME Type</td><td>mimeType</td><td>string</td><td>Yes</td><td>レコーダーのエンコードするタイプ。</td></tr>
        <tr><td></td><td colspan="2">コンフィグ</td><td>config</td><td>string</td><td>Yes</td><td>カメラに設定がある場合には、ここに文字列としてデータが格納されている。</td></tr>
        <tr><td></td><td colspan="2">画像の横幅</td><td>imageWidth</td><td>integer</td><td>No</td><td>レコーダーの現在の横幅。単位はピクセル。録音の場合は省略可。</td></tr>
        <tr><td></td><td colspan="2">画像の縦幅</td><td>imageHeight</td><td>integer</td><td>No</td><td>レコーダーの現在の縦幅。単位はピクセル。録音の場合は省略可。</td></tr>
        <tr><td></td><td colspan="2">プレビューの横幅</td><td>previewWidth</td><td>integer</td><td>No</td><td>プレビューの現在の横幅。単位はピクセル。録音の場合は省略可。</td></tr>
        <tr><td></td><td colspan="2">プレビューの縦幅</td><td>previewHeight</td><td>integer</td><td>No</td><td>プレビューの現在の縦幅。単位はピクセル。録音の場合は省略可。</td></tr>
        <tr><td></td><td colspan="2">プレビューの最大フレームレート</td><td>previewMaxFrameRate</td><td>float</td><td>No</td><td>現在のプレビューのフレームレートの最大値。単位はfps。<br> 録音の場合は省略可。</td></tr>
        <tr><td></td><td colspan="2">音声情報</td><td>audio</td><td>object</td><td>No</td><td>録音する音声に関する情報。</td></tr>
        <tr><td></td><td></td><td colspan="1">チャンネル数</td><td>channels</td><td>integer</td><td>Yes</td><td>音声のチャンネル数。</td></tr>
        <tr><td></td><td></td><td colspan="1">サンプルレート</td><td>sampleRate</td><td>float</td><td>Yes</td><td>音声のサンプルレート。単位はHz。</td></tr>
        <tr><td></td><td></td><td colspan="1">サンプルサイズ</td><td>sampleSize</td><td>integer</td><td>Yes</td><td>音声のサンプルサイズ。単位はビット。</td></tr>
        <tr><td></td><td></td><td colspan="1">ブロックサイズ</td><td>blockSize</td><td>integer</td><td>Yes</td><td>音声のブロックサイズ。単位はバイト。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "recorders" : [ {
    "id" : "photo_0",
    "name" : "Dummy Camera Recorder - back",
    "state" : "inactive",
    "imageWidth" : 3264,
    "imageHeight" : 2448,
    "previewWidth" : 640,
    "previewHeight" : 480,
    "previewMaxFrameRate" : 10,
    "mimeType" : "image/png",
    "config" : ""
  }, {
    "id" : "photo_1",
    "name" : "Dummy Camera Recorder - front",
    "state" : "inactive",
    "imageWidth" : 1280,
    "imageHeight" : 960,
    "previewWidth" : 640,
    "previewHeight" : 480,
    "previewMaxFrameRate" : 10,
    "mimeType" : "image/png",
    "config" : ""
  }, {
    "id" : "video_0",
    "name" : "Dummy Video Recorder - back",
    "state" : "inactive",
    "imageWidth" : 640,
    "imageHeight" : 480,
    "mimeType" : "video/3gp",
    "config" : ""
  }, {
    "id" : "video_1",
    "name" : "Dummy Video Recorder - front",
    "state" : "inactive",
    "imageWidth" : 640,
    "imageHeight" : 480,
    "mimeType" : "video/3gp",
    "config" : ""
  }, {
    "id" : "audio",
    "name" : "Dummy Audio Recorder",
    "state" : "inactive",
    "mimeType" : "audio/3gp",
    "config" : ""
  }, {
    "id" : "screen",
    "name" : "Dummy Screen",
    "state" : "inactive",
    "imageWidth" : 1080,
    "imageHeight" : 1776,
    "previewWidth" : 270,
    "previewHeight" : 444,
    "previewMaxFrameRate" : 10,
    "mimeType" : "video/x-mjpeg",
    "config" : ""
  } ]
}</pre>

## <a id="put-gotapimediastreamrecordingmutetrack">PUT /gotapi/mediaStreamRecording/muteTrack</a>

### 種別
one-shot

### 概要
スマートデバイスに対して動画撮影や音声録音のミュートリクエストを送る。

ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、 オーディオトラックがミュートされる。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="get-gotapimediastreamrecordingonphoto">GET /gotapi/mediaStreamRecording/onPhoto</a>

### 種別
one-shot

### 概要
スマートデバイスの写真撮影通知イベントを取得する。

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
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">写真データ</td><td>photo</td><td>object</td><td>Yes</td><td>撮影された写真データ。</td></tr>
        <tr><td></td><td colspan="1">URI</td><td>uri</td><td>string</td><td>No</td><td>撮影された写真のURI。</td></tr>
        <tr><td></td><td colspan="1">ファイルパス</td><td>path</td><td>string</td><td>Yes</td><td>ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。<br> File APIで使用可能。</td></tr>
        <tr><td></td><td colspan="1">MIME Type</td><td>mimeType</td><td>string</td><td>Yes</td><td>撮影された写真のMIME Type。動画・音声を識別するために使用する。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "uri" : "Dummy URI",
  "path" : "Dummy Path"
}</pre>

## <a id="put-gotapimediastreamrecordingonphoto">PUT /gotapi/mediaStreamRecording/onPhoto</a>

### 種別
event

### 概要
スマートデバイスの写真撮影通知イベントを開始する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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
        <tr><td colspan="2">写真データ</td><td>photo</td><td>object</td><td>Yes</td><td>撮影された写真データ。</td></tr>
        <tr><td></td><td colspan="1">URI</td><td>uri</td><td>string</td><td>No</td><td>撮影された写真のURI。</td></tr>
        <tr><td></td><td colspan="1">ファイルパス</td><td>path</td><td>string</td><td>Yes</td><td>ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。<br> File APIで使用可能。</td></tr>
        <tr><td></td><td colspan="1">MIME Type</td><td>mimeType</td><td>string</td><td>Yes</td><td>撮影された写真のMIME Type。動画・音声を識別するために使用する。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "mediastreamrecording",
  "attribute" : "onphoto",
  "photo" : {
    "uri" : "Dummy URI",
    "path" : "Dummy Path",
    "mimeType" : "image/png"
  }
}</pre>

## <a id="delete-gotapimediastreamrecordingonphoto">DELETE /gotapi/mediaStreamRecording/onPhoto</a>

### 種別
event

### 概要
スマートデバイスの写真撮影通知イベントを停止する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="get-gotapimediastreamrecordingonrecordingchange">GET /gotapi/mediaStreamRecording/onRecordingChange</a>

### 種別
one-shot

### 概要
スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知イベントを 取得する。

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
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">レコーディング情報</td><td>media</td><td>object</td><td>Yes</td><td>レコーディング情報</td></tr>
        <tr><td></td><td colspan="1">レコーディングの状態</td><td>status</td><td>string</td><td>Yes</td><td>レコーディングの状態を識別する文字列。</td></tr>
        <tr><td></td><td colspan="1">URI</td><td>uri</td><td>string</td><td>No</td><td>動画または音声のURI。</td></tr>
        <tr><td></td><td colspan="1">ファイルパス</td><td>path</td><td>string</td><td>No</td><td>ファイルが存在するパス。ルートはデバイスプラグインごとに違う。</td></tr>
        <tr><td></td><td colspan="1">MIME Type</td><td>mimeType</td><td>string</td><td>Yes</td><td>録画・録音が開始されたメディアのMIME Type。<br> このタイプで、動画、音声などを識別する。</td></tr>
        <tr><td></td><td colspan="1">エラーメッセージ</td><td>errorMessasge</td><td>string</td><td>No</td><td>エラー、警告内容を伝える文字列。<br> 状態が error、warning の時のみ付加される。省略可能。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "media" : {
    "status" : "stop",
    "path" : "Dummy Path",
    "mimeType" : "video/3gp"
  }
}</pre>

## <a id="put-gotapimediastreamrecordingonrecordingchange">PUT /gotapi/mediaStreamRecording/onRecordingChange</a>

### 種別
event

### 概要
スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知イベントを 開始する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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
        <tr><td colspan="2">レコーディング情報</td><td>media</td><td>object</td><td>Yes</td><td>レコーディング情報</td></tr>
        <tr><td></td><td colspan="1">レコーディングの状態</td><td>status</td><td>string</td><td>Yes</td><td>レコーディングの状態を識別する文字列。</td></tr>
        <tr><td></td><td colspan="1">URI</td><td>uri</td><td>string</td><td>No</td><td>動画または音声のURI。</td></tr>
        <tr><td></td><td colspan="1">ファイルパス</td><td>path</td><td>string</td><td>No</td><td>ファイルが存在するパス。ルートはデバイスプラグインごとに違う。</td></tr>
        <tr><td></td><td colspan="1">MIME Type</td><td>mimeType</td><td>string</td><td>Yes</td><td>録画・録音が開始されたメディアのMIME Type。<br> このタイプで、動画、音声などを識別する。</td></tr>
        <tr><td></td><td colspan="1">エラーメッセージ</td><td>errorMessasge</td><td>string</td><td>No</td><td>エラー、警告内容を伝える文字列。<br> 状態が error、warning の時のみ付加される。省略可能。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "mediastreamrecording",
  "attribute" : "onrecordingchange",
  "media" : {
    "status" : "stop",
    "path" : "Dummy Path",
    "mimeType" : "image/png"
  }
}</pre>

## <a id="delete-gotapimediastreamrecordingonrecordingchange">DELETE /gotapi/mediaStreamRecording/onRecordingChange</a>

### 種別
event

### 概要
スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知イベントを 停止する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="get-gotapimediastreamrecordingoptions">GET /gotapi/mediaStreamRecording/options</a>

### 種別
one-shot

### 概要
スマートデバイスからサポートしている写真撮影、 動画撮影や音声録音のオプションを取得する。

ターゲットがサポートしている解像度などの一覧を返す。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">MIME Type</td><td>mimeType</td><td>array(string)</td><td>Yes</td><td>録画・録音する際のエンコードするタイプの一覧</td></tr>
        <tr><td colspan="2">撮影時の解像度の一覧</td><td>imageSizes</td><td>array(object)</td><td>No</td><td>レコーダーのサポートする画像の解像度の一覧。録音の場合は省略可。<br> プラグイン側でリサイズすることでサポートするサイズも含めてよい。</td></tr>
        <tr><td></td><td colspan="1">横幅</td><td>width</td><td>integer</td><td>Yes</td><td>画像の横幅。単位はピクセル。</td></tr>
        <tr><td></td><td colspan="1">縦幅</td><td>height</td><td>integer</td><td>Yes</td><td>画像の縦幅。単位はピクセル。</td></tr>
        <tr><td colspan="2">プレビュー時の解像度の一覧</td><td>previewSizes</td><td>array(object)</td><td>No</td><td>プレビューで利用可能な解像度の一覧。<br> 録音の場合、またはプレビューを提供しない場合は省略可。<br> プラグイン側でリサイズすることでサポートするサイズも含めてよい。</td></tr>
        <tr><td></td><td colspan="1">横幅</td><td>width</td><td>integer</td><td>Yes</td><td>画像の横幅。単位はピクセル。</td></tr>
        <tr><td></td><td colspan="1">縦幅</td><td>height</td><td>integer</td><td>Yes</td><td>画像の縦幅。単位はピクセル。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "imageSize" : [ {
    "width" : 3264,
    "height" : 2448
  }, {
    "width" : 3200,
    "height" : 2400
  }, {
    "width" : 2592,
    "height" : 1944
  }, {
    "width" : 2048,
    "height" : 1536
  }, {
    "width" : 1920,
    "height" : 1080
  }, {
    "width" : 1600,
    "height" : 1200
  }, {
    "width" : 1280,
    "height" : 960
  }, {
    "width" : 1280,
    "height" : 768
  }, {
    "width" : 1280,
    "height" : 720
  }, {
    "width" : 1024,
    "height" : 768
  }, {
    "width" : 800,
    "height" : 600
  }, {
    "width" : 800,
    "height" : 480
  }, {
    "width" : 720,
    "height" : 480
  }, {
    "width" : 640,
    "height" : 480
  }, {
    "width" : 352,
    "height" : 288
  }, {
    "width" : 320,
    "height" : 240
  }, {
    "width" : 176,
    "height" : 144
  } ],
  "previewSize" : [ {
    "width" : 1920,
    "height" : 1080
  }, {
    "width" : 1600,
    "height" : 1200
  }, {
    "width" : 1280,
    "height" : 960
  }, {
    "width" : 1280,
    "height" : 768
  }, {
    "width" : 1280,
    "height" : 720
  }, {
    "width" : 1024,
    "height" : 768
  }, {
    "width" : 800,
    "height" : 600
  }, {
    "width" : 800,
    "height" : 480
  }, {
    "width" : 720,
    "height" : 480
  }, {
    "width" : 640,
    "height" : 480
  }, {
    "width" : 352,
    "height" : 288
  }, {
    "width" : 320,
    "height" : 240
  }, {
    "width" : 176,
    "height" : 144
  } ],
  "mimeType" : [ "image/png" ]
}</pre>

## <a id="put-gotapimediastreamrecordingoptions">PUT /gotapi/mediaStreamRecording/options</a>

### 種別
one-shot

### 概要
スマートデバイスからサポートしている写真撮影、 動画撮影や音声録音のオプションを設定する。

スマートデバイスのPreviewSize,PictureSizeや最大フレームレートなどを設定する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
        <tr><td>imageWidth</td><td>integer</td><td>No</td><td>撮影時の横幅。単位はピクセル。previewHeightを指定するときは省略不可。Options API GETで返された値以外を指定した場合はパラメータエラー。</td></tr>
        <tr><td>imageHeight</td><td>integer</td><td>No</td><td>撮影時の縦幅。単位はピクセル。previewWidthを指定するときは省略不可。<br> Options API GETで返された値以外を指定した場合はパラメータエラー。</td></tr>
        <tr><td>previewWidth</td><td>integer</td><td>No</td><td>プレビュー時の横幅。単位はピクセル。previewHeightを指定するときは省略不可。<br> Options API GETで返された値以外を指定した場合はパラメータエラー。</td></tr>
        <tr><td>previewHeight</td><td>integer</td><td>No</td><td>プレビュー時の縦幅。単位はピクセル。previewWidthを指定するときは省略不可。<br> Options API GETで返された値以外を指定した場合はパラメータエラー。</td></tr>
        <tr><td>previewMaxFrameRate</td><td>float</td><td>No</td><td>プレビュー時の最大フレームレート。単位はfps。範囲は0.0より大きい小数値。</td></tr>
        <tr><td>mimeType</td><td>string</td><td>Yes</td><td>MimeType。動画録画・音声録音するときのエンコードするタイプ。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="put-gotapimediastreamrecordingpause">PUT /gotapi/mediaStreamRecording/pause</a>

### 種別
one-shot

### 概要
スマートデバイスに対して動画撮影または音声録音の一時停止リクエストを送る。

すでに撮影または録音が一時停止になっている場合や撮影または録音が行われていない場合は、 エラーを返す。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="get-gotapimediastreamrecordingpreview">GET /gotapi/mediaStreamRecording/preview</a>

### 種別
one-shot

### 概要
スマートデバイスでの動画撮影中に、動画のプレビュー画像を取得する。

このイベント通知を行うタイミングに規定は無く、 デバイスプラグインの実装依存とする。<br> JPEGでデータを受信する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">プレビュー画像URI</td><td>uri</td><td>string</td><td>Yes</td><td>プレビュー画像URI。形式はJPEGとする。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "uri" : "Dummy Preview URI"
}</pre>

## <a id="put-gotapimediastreamrecordingpreview">PUT /gotapi/mediaStreamRecording/preview</a>

### 種別
streaming

### 概要
スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を開始する。

このイベント通知を行うタイミングに規定は無く、 デバイスプラグインの実装依存とする。MotionJPEGでデータを受信する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">プレビュー配信URI</td><td>uri</td><td>string</td><td>Yes</td><td>開始したプレビューの配信用URI。形式はMotionJPEGとする。</td></tr>
        <tr><td colspan="2">ストリームのリスト</td><td>streams</td><td>array(object)</td><td>No</td><td>ストリーム情報の配列。</td></tr>
        <tr><td></td><td colspan="1">ストリームのMIMEType</td><td>mimeType</td><td>string</td><td>Yes</td><td>ストリームのMIMEType。</td></tr>
        <tr><td></td><td colspan="1">ストリームのURI</td><td>uri</td><td>string</td><td>Yes</td><td>ストリームのURI。</td></tr>
        <tr><td colspan="2">音声配信情報</td><td>audio</td><td>object</td><td>No</td><td>音声配信に関する情報。音声のみの配信をサポートしない場合は省略可。</td></tr>
        <tr><td></td><td colspan="1">音声配信URI</td><td>uri</td><td>string</td><td>Yes</td><td>音声配信URI。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "streams" : [ {
    "mimeType" : "video/x-mjpeg",
    "uri" : "http://localhost:9000/xxxxxx"
  }, {
    "mimeType" : "video/x-rtp",
    "uri" : "rtsp://localhost:8086"
  } ],
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "uri" : "Dummy Preview URI"
}</pre>

## <a id="delete-gotapimediastreamrecordingpreview">DELETE /gotapi/mediaStreamRecording/preview</a>

### 種別
streaming

### 概要
スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を停止する。

このイベント通知を行うタイミングに規定は無く、 デバイスプラグインの実装依存とする。<br> MotionJPEGなどでデータを受信する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="put-gotapimediastreamrecordingpreviewmute">PUT /gotapi/mediaStreamRecording/preview/mute</a>

### 種別
one-shot

### 概要
音声が付加されているPreview映像に対し、 その映像の音声をミュート状態にするリクエストを送る。

例えば、Preview映像がRTSPの場合に、このAPIにより音声をミュート状態にする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="delete-gotapimediastreamrecordingpreviewmute">DELETE /gotapi/mediaStreamRecording/preview/mute</a>

### 種別
one-shot

### 概要
音声が付加されているPreview映像に対し、 その映像の音声のミュート状態を解除するリクエストを送る。

例えば、Preview映像がRTSPの場合に、このAPIにより音声のミュート状態を解除する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="post-gotapimediastreamrecordingrecord">POST /gotapi/mediaStreamRecording/record</a>

### 種別
one-shot

### 概要
スマートデバイスに対して、動画撮影や音声録音の開始リクエストを送る。

MediaStreamRecording Stopされない場合は各デバイスが撮影できる最大時間まで 撮影を行い、 その後撮影を停止する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
        <tr><td>timeslice</td><td>long</td><td>No</td><td>タイムスライス。<br> 動画・音声入力などから得られた1フレームを新たに出力先メディアに 書き出すまでの待ち時間。単位はミリ秒。<br> 1000/timesliceが出力メディアの固定フレームレート（フレーム/秒） に相当する。省略された場合には、デバイス毎の挙動でフレーム書き出しを行う。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">URI</td><td>uri</td><td>string</td><td>No</td><td>動画または音声のURI。</td></tr>
        <tr><td colspan="1">ファイルパス</td><td>path</td><td>string</td><td>No</td><td>動画または音声へのファイルパス。ルートはデバイスプラグインごとに異なる。<br> File APIのパラメータとして使用可能。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "uri" : "Dummy URI",
  "path" : "Dummy Path"
}</pre>

## <a id="put-gotapimediastreamrecordingresume">PUT /gotapi/mediaStreamRecording/resume</a>

### 種別
one-shot

### 概要
スマートデバイスに対して一時停止状態にある動画撮影または音声録音の 再開リクエストを送る。

すでに撮影または録音状態になっている場合はエラーを返す。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="put-gotapimediastreamrecordingstop">PUT /gotapi/mediaStreamRecording/stop</a>

### 種別
one-shot

### 概要
スマートデバイスに対して動画撮影または音声録音の終了リクエストを送る。

すでに撮影または録音が行われていない場合はエラーを返す。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">URI</td><td>uri</td><td>string</td><td>No</td><td>動画または音声のURI。</td></tr>
        <tr><td colspan="1">ファイルパス</td><td>path</td><td>string</td><td>No</td><td>動画または音声へのファイルパス。<br> ルートはデバイスプラグインごとに異なる。<br> File APIのパラメータとして使用可能。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="post-gotapimediastreamrecordingtakephoto">POST /gotapi/mediaStreamRecording/takePhoto</a>

### 種別
one-shot

### 概要
スマートデバイスに対して写真撮影リクエストを送る。

targetが指定されていない場合は、GET/mediaStreamRecording/mediaRecorderで 一番最初に見つかるレコーダーが指定される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">URI</td><td>uri</td><td>string</td><td>Yes</td><td>撮影された写真のURI。</td></tr>
        <tr><td colspan="1">ファイルパス</td><td>path</td><td>string</td><td>Yes</td><td>撮影された写真へのファイルパス。ルートはデバイスプラグインごとに異なる。<br> File APIのパラメータとして使用可能。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "uri" : "Dummy URI",
  "path" : "Dummy Path"
}</pre>

## <a id="put-gotapimediastreamrecordingunmutetrack">PUT /gotapi/mediaStreamRecording/unmuteTrack</a>

### 種別
one-shot

### 概要
スマートデバイスに対して動画撮影や音声録音のミュート解除リクエストを送る。

ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、 オーディオトラックがミュート解除される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>target</td><td>string</td><td>No</td><td>ターゲット。レコーダーを識別するID。<br> 省略された場合にはデフォルトのレコーダーを使用する。<br> デバイスが音声・動画の両方のレコーダーをサポートする場合、 どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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
