## 概要
スマートデバイスの人体検出機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapihumandetectiononbodydetection">GET /gotapi/humanDetection/onBodyDetection</a></td><td>体を検出したときの通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapihumandetectiononbodydetection">PUT /gotapi/humanDetection/onBodyDetection</a></td><td>体を検出したときの通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapihumandetectiononbodydetection">DELETE /gotapi/humanDetection/onBodyDetection</a></td><td>体を検出したときの通知イベントを停止する。</td></tr>
        <tr><td><a href="#get-gotapihumandetectionondetection">GET /gotapi/humanDetection/onDetection</a></td><td>人を検出したときの通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapihumandetectionondetection">PUT /gotapi/humanDetection/onDetection</a></td><td>人を検出したときの通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapihumandetectionondetection">DELETE /gotapi/humanDetection/onDetection</a></td><td>人を検出したときの通知イベントを停止する。</td></tr>
        <tr><td><a href="#get-gotapihumandetectiononfacedetection">GET /gotapi/humanDetection/onFaceDetection</a></td><td>顔を検出したときの通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapihumandetectiononfacedetection">PUT /gotapi/humanDetection/onFaceDetection</a></td><td>顔を検出したときの通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapihumandetectiononfacedetection">DELETE /gotapi/humanDetection/onFaceDetection</a></td><td>顔を検出したときの通知イベントを停止する。</td></tr>
        <tr><td><a href="#get-gotapihumandetectiononhanddetection">GET /gotapi/humanDetection/onHandDetection</a></td><td>手を検出したときの通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapihumandetectiononhanddetection">PUT /gotapi/humanDetection/onHandDetection</a></td><td>手を検出したときの通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapihumandetectiononhanddetection">DELETE /gotapi/humanDetection/onHandDetection</a></td><td>手を検出したときの通知イベントを停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapihumandetectiononbodydetection">GET /gotapi/humanDetection/onBodyDetection</a>

### 種別
one-shot

### 概要
体を検出したときの通知イベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。<br> minHeight < maxHeightとすること、省略時デバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。<br> minWidth < maxWidthとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。<br> 省略時は指定なし。<br> ※使用できるオプションは無し。</td></tr>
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
        <tr><td colspan="2">人体検出リスト</td><td>bodyDetects</td><td>array(object)</td><td>Yes</td><td>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="1">検出領域の中心X座標</td><td>x</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域の中心Y座標</td><td>y</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域のX方向の幅</td><td>width</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域のY方向の幅</td><td>height</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "bodyDetects" : [ {
    "x" : 0.47291666666666665,
    "y" : 0.6712962962962963,
    "width" : 0.271875,
    "height" : 0.48333333333333334,
    "confidence" : 0.907
  }, {
    "x" : 0.034375,
    "y" : 0.8925925925925926,
    "width" : 0.036458333333333336,
    "height" : 0.06481481481481481,
    "confidence" : 0.746
  }, {
    "x" : 0.9515625,
    "y" : 0.9592592592592593,
    "width" : 0.03177083333333333,
    "height" : 0.05648148148148148,
    "confidence" : 0.619
  } ]
}</pre>

## <a id="put-gotapihumandetectiononbodydetection">PUT /gotapi/humanDetection/onBodyDetection</a>

### 種別
event

### 概要
体を検出したときの通知イベントを開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。<br> minHeight < maxHeightとすること、省略時デバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。<br> minWidth < maxWidthとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。<br> 省略時は指定なし。<br> ※使用できるオプションは無し。</td></tr>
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
        <tr><td colspan="2">人体検出リスト</td><td>bodyDetects</td><td>array(object)</td><td>Yes</td><td>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="1">検出領域の中心X座標</td><td>x</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域の中心Y座標</td><td>y</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域のX方向の幅</td><td>width</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域のY方向の幅</td><td>height</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "humandetection",
  "attribute" : "onbodydetection",
  "bodyDetects" : [ {
    "x" : 0.47291666666666665,
    "y" : 0.6712962962962963,
    "width" : 0.271875,
    "height" : 0.48333333333333334,
    "confidence" : 0.907
  }, {
    "x" : 0.034375,
    "y" : 0.8925925925925926,
    "width" : 0.036458333333333336,
    "height" : 0.06481481481481481,
    "confidence" : 0.746
  }, {
    "x" : 0.9515625,
    "y" : 0.9592592592592593,
    "width" : 0.03177083333333333,
    "height" : 0.05648148148148148,
    "confidence" : 0.619
  } ]
}</pre>

## <a id="delete-gotapihumandetectiononbodydetection">DELETE /gotapi/humanDetection/onBodyDetection</a>

### 種別
event

### 概要
体を検出したときの通知イベントを停止する。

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

## <a id="get-gotapihumandetectionondetection">GET /gotapi/humanDetection/onDetection</a>

### 種別
one-shot

### 概要
人を検出したときの通知イベントを取得する。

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
        <tr><td colspan="2">人検出情報</td><td>humanDetect</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">人検出フラグ</td><td>exist</td><td>boolean</td><td>Yes</td><td>検出された : true<br> 検出されない : false'</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "humanDetect" : {
    "exist" : true
  }
}</pre>

## <a id="put-gotapihumandetectionondetection">PUT /gotapi/humanDetection/onDetection</a>

### 種別
event

### 概要
人を検出したときの通知イベントを開始する。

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
        <tr><td colspan="2">人検出情報</td><td>humanDetect</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">人検出フラグ</td><td>exist</td><td>boolean</td><td>Yes</td><td>検出された : true<br> 検出されない : false'</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "humandetection",
  "attribute" : "ondetection",
  "humanDetect" : {
    "exist" : true
  }
}</pre>

## <a id="delete-gotapihumandetectionondetection">DELETE /gotapi/humanDetection/onDetection</a>

### 種別
event

### 概要
人を検出したときの通知イベントを停止する。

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

## <a id="get-gotapihumandetectiononfacedetection">GET /gotapi/humanDetection/onFaceDetection</a>

### 種別
one-shot

### 概要
顔を検出したときの通知イベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。<br> minHeight < maxHeightとすること、省略時デバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。<br> minWidth < maxWidthとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>eyeThreshold</td><td>float</td><td>No</td><td>目の座標検出しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>noseThreshold</td><td>float</td><td>No</td><td>鼻の座標検出しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>mouthThreshold</td><td>float</td><td>No</td><td>口の座標検出しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>blinkThreshold</td><td>float</td><td>No</td><td>目つむり検出しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>ageThreshold</td><td>float</td><td>No</td><td>年齢推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>genderThreshold</td><td>float</td><td>No</td><td>性別推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>faceDirectionThreshold</td><td>float</td><td>No</td><td>顔向き推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>gazeThreshold</td><td>float</td><td>No</td><td>視線推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>expressionThreshold</td><td>float</td><td>No</td><td>表情推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。<br> 省略時は指定なし。<br> ※使用できるオプションはデバイスプラグインによって違う。<br> 例)<br> eye,nose, mouth,blink,age,gender,faceDirection,gaze,expression<br> をカンマ区切りで指定することで、 それぞれの検出値がある場合はレスポンスに含めることができる。<br> ただし、デバイスによって対応していない値がある。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">顔検出リスト</td><td>faceDetects</td><td>array(object)</td><td>Yes</td><td>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="2">検出領域の中心X座標</td><td>x</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">検出領域の中心Y座標</td><td>y</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">検出領域のX方向の幅</td><td>width</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">検出領域のY方向の幅</td><td>height</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">解析の信頼度</td><td>confidence</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">目検出情報</td><td>eyePoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">左目の中心座標(x)</td><td>leftEyeX</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">左目の中心座標(y)</td><td>leftEyeY</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">左目の領域幅(w)</td><td>leftEyeWidth</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">左目の領域幅(h)</td><td>leftEyeHeight</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">右目の中心座標(x)</td><td>rightEyeX</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">右目の中心座標(y)</td><td>rightEyeY</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">右目の領域幅(w)</td><td>rightEyeWidth</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">右目の領域幅(h)</td><td>rightEyeHeight</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">鼻検出情報</td><td>nosePoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">鼻の中心座標(x)</td><td>noseX</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">鼻の中心座標(y)</td><td>noseY</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">鼻の領域幅(w)</td><td>noseWidth</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">鼻の領域幅(h)</td><td>noseHeight</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">口検出情報</td><td>mouthPoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">口の中心座標(x)</td><td>mouthX</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">口の中心座標(y)</td><td>mouthY</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">口の領域幅(w)</td><td>mouthWidth</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">口の領域幅(h)</td><td>mouthHeight</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">まばたき検出情報</td><td>blinkResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">目つむり度合(左)</td><td>leftEye</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">目つむり度合(右)</td><td>rightEye</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">年齢判定結果</td><td>ageResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">年齢</td><td>age</td><td>integer</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">性別判定結果</td><td>genderResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">性別</td><td>gender</td><td>string</td><td>No</td><td>male : 男性<br> female : 女性</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">顔の向き判定結果</td><td>faceDirectionResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">左右方向角度</td><td>yaw</td><td>integer</td><td>No</td><td>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">上下方向角度</td><td>pitch</td><td>integer</td><td>No</td><td>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">顔傾き角度</td><td>roll</td><td>integer</td><td>No</td><td>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">目の向き判定結果</td><td>gazeResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">左右角度</td><td>gazeLR</td><td>integer</td><td>No</td><td>-90~90[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">上下角度</td><td>gateUD</td><td>integer</td><td>No</td><td>-90~90[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">表情判定結果</td><td>expressionResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">左右角度</td><td>expression</td><td>string</td><td>No</td><td>unknown : 無表情<br> smile : 笑い/喜び<br> surprise : 驚き<br> mad : 怒り<br> sad : 悲しみ</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "faceDetects" : [ {
    "x" : 0.9515625,
    "y" : 0.9592592592592593,
    "width" : 0.03177083333333333,
    "height" : 0.05648148148148148,
    "confidence" : 0.619,
    "ageResults" : {
      "age" : "35",
      "confidence" : "0.82"
    },
    "genderResults" : {
      "gender" : "male",
      "confidence" : "0.75"
    },
    "expressionResults" : {
      "expression" : "surprise",
      "confidence" : "0.69"
    }
  } ]
}</pre>

## <a id="put-gotapihumandetectiononfacedetection">PUT /gotapi/humanDetection/onFaceDetection</a>

### 種別
event

### 概要
顔を検出したときの通知イベントを開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。<br> minHeight < maxHeightとすること、省略時デバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。<br> minWidth < maxWidthとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>eyeThreshold</td><td>float</td><td>No</td><td>目の座標検出しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>noseThreshold</td><td>float</td><td>No</td><td>鼻の座標検出しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>mouthThreshold</td><td>float</td><td>No</td><td>口の座標検出しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>blinkThreshold</td><td>float</td><td>No</td><td>目つむり検出しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>ageThreshold</td><td>float</td><td>No</td><td>年齢推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>genderThreshold</td><td>float</td><td>No</td><td>性別推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>faceDirectionThreshold</td><td>float</td><td>No</td><td>顔向き推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>gazeThreshold</td><td>float</td><td>No</td><td>視線推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>expressionThreshold</td><td>float</td><td>No</td><td>表情推定しきい値。省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。<br> 複数指定可能。省略時は指定なし。<br> ※使用できるオプションはデバイスプラグインによって違う。<br> 例)<br> eye,nose, mouth,blink,age,gender,faceDirection,gaze,expression<br> をカンマ区切りで指定することで、 それぞれの検出値がある場合はレスポンスに含めることができる。<br> ただし、デバイスによって対応していない値がある。</td></tr>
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
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">顔検出リスト</td><td>faceDetects</td><td>array(object)</td><td>Yes</td><td>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="2">検出領域の中心X座標</td><td>x</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">検出領域の中心Y座標</td><td>y</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">検出領域のX方向の幅</td><td>width</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">検出領域のY方向の幅</td><td>height</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">解析の信頼度</td><td>confidence</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">目検出情報</td><td>eyePoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">左目の中心座標(x)</td><td>leftEyeX</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">左目の中心座標(y)</td><td>leftEyeY</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">左目の領域幅(w)</td><td>leftEyeWidth</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">左目の領域幅(h)</td><td>leftEyeHeight</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">右目の中心座標(x)</td><td>rightEyeX</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">右目の中心座標(y)</td><td>rightEyeY</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">右目の領域幅(w)</td><td>rightEyeWidth</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">右目の領域幅(h)</td><td>rightEyeHeight</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">鼻検出情報</td><td>nosePoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">鼻の中心座標(x)</td><td>noseX</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">鼻の中心座標(y)</td><td>noseY</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">鼻の領域幅(w)</td><td>noseWidth</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">鼻の領域幅(h)</td><td>noseHeight</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">口検出情報</td><td>mouthPoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">口の中心座標(x)</td><td>mouthX</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">口の中心座標(y)</td><td>mouthY</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">口の領域幅(w)</td><td>mouthWidth</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">口の領域幅(h)</td><td>mouthHeight</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">まばたき検出情報</td><td>blinkResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">目つむり度合(左)</td><td>leftEye</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">目つむり度合(右)</td><td>rightEye</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">年齢判定結果</td><td>ageResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">年齢</td><td>age</td><td>integer</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">性別判定結果</td><td>genderResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">性別</td><td>gender</td><td>string</td><td>No</td><td>male : 男性<br> female : 女性</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">顔の向き判定結果</td><td>faceDirectionResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">左右方向角度</td><td>yaw</td><td>integer</td><td>No</td><td>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">上下方向角度</td><td>pitch</td><td>integer</td><td>No</td><td>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">顔傾き角度</td><td>roll</td><td>integer</td><td>No</td><td>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">目の向き判定結果</td><td>gazeResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">左右角度</td><td>gazeLR</td><td>integer</td><td>No</td><td>-90~90[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">上下角度</td><td>gateUD</td><td>integer</td><td>No</td><td>-90~90[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">表情判定結果</td><td>expressionResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">左右角度</td><td>expression</td><td>string</td><td>No</td><td>unknown : 無表情<br> smile : 笑い/喜び<br> surprise : 驚き<br> mad : 怒り<br> sad : 悲しみ</td></tr>
        <tr><td></td><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>No</td><td>0.0~1.0</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "humandetection",
  "attribute" : "onfacedetection",
  "faceDetects" : [ {
    "x" : 0.9515625,
    "y" : 0.9592592592592593,
    "width" : 0.03177083333333333,
    "height" : 0.05648148148148148,
    "confidence" : 0.619,
    "ageResults" : {
      "age" : "35",
      "confidence" : "0.82"
    },
    "genderResults" : {
      "gender" : "male",
      "confidence" : "0.75"
    },
    "expressionResults" : {
      "expression" : "surprise",
      "confidence" : "0.69"
    }
  } ]
}</pre>

## <a id="delete-gotapihumandetectiononfacedetection">DELETE /gotapi/humanDetection/onFaceDetection</a>

### 種別
event

### 概要
顔を検出したときの通知イベントを停止する。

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

## <a id="get-gotapihumandetectiononhanddetection">GET /gotapi/humanDetection/onHandDetection</a>

### 種別
one-shot

### 概要
手を検出したときの通知イベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。<br> minHeight < maxHeightとすること、省略時デバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。<br> minWidth < maxWidthとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0'</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。<br> 省略時は指定なし。<br> ※使用できるオプションは無し。</td></tr>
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
        <tr><td colspan="2">手検出リスト</td><td>handDetects</td><td>array(object)</td><td>Yes</td><td>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="1">検出領域の中心X座標</td><td>x</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域の中心Y座標</td><td>y</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域のX方向の幅</td><td>width</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域のY方向の幅</td><td>height</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "handDetects" : [ {
    "x" : 0.5114583333333333,
    "y" : 0.6018518518518519,
    "width" : 0.15833333333333333,
    "height" : 0.2814814814814815,
    "confidence" : 0.962
  } ]
}</pre>

## <a id="put-gotapihumandetectiononhanddetection">PUT /gotapi/humanDetection/onHandDetection</a>

### 種別
event

### 概要
手を検出したときの通知イベントを開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。<br> minHeight < maxHeightとすること、省略時デバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。<br> minWidth < maxWidthとすること、省略時はデバイス初期値<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。<br> minHeight < maxHeightとすること、省略時はデバイス初期値。<br> 設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。<br> 省略時は指定なし。<br> ※使用できるオプションは無し。</td></tr>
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
        <tr><td colspan="2">手検出リスト</td><td>handDetects</td><td>array(object)</td><td>Yes</td><td>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="1">検出領域の中心X座標</td><td>x</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域の中心Y座標</td><td>y</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域のX方向の幅</td><td>width</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">検出領域のY方向の幅</td><td>height</td><td>float</td><td>No</td><td>※領域幅が提供できない場合は出現しない。<br> 0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">解析の信頼度</td><td>confidence</td><td>float</td><td>Yes</td><td>0.0~1.0</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "humandetection",
  "attribute" : "onhanddetection",
  "handDetects" : [ {
    "x" : 0.5114583333333333,
    "y" : 0.6018518518518519,
    "width" : 0.15833333333333333,
    "height" : 0.2814814814814815,
    "confidence" : 0.962
  } ]
}</pre>

## <a id="delete-gotapihumandetectiononhanddetection">DELETE /gotapi/humanDetection/onHandDetection</a>

### 種別
event

### 概要
手を検出したときの通知イベントを停止する。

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
