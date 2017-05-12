## 概要
スマートデバイスの人体検出機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-humandetection-onbodydetection">GET /gotapi/humanDetection/onBodyDetection</a></td><td>体を検出したときの通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-humandetection-onbodydetection">PUT /gotapi/humanDetection/onBodyDetection</a></td><td>体を検出したときの通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-humandetection-onbodydetection">DELETE /gotapi/humanDetection/onBodyDetection</a></td><td>体を検出したときの通知イベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-humandetection-ondetection">GET /gotapi/humanDetection/onDetection</a></td><td>人を検出したときの通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-humandetection-ondetection">PUT /gotapi/humanDetection/onDetection</a></td><td>人を検出したときの通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-humandetection-ondetection">DELETE /gotapi/humanDetection/onDetection</a></td><td>人を検出したときの通知イベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-humandetection-onfacedetection">GET /gotapi/humanDetection/onFaceDetection</a></td><td>顔を検出したときの通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-humandetection-onfacedetection">PUT /gotapi/humanDetection/onFaceDetection</a></td><td>顔を検出したときの通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-humandetection-onfacedetection">DELETE /gotapi/humanDetection/onFaceDetection</a></td><td>顔を検出したときの通知イベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-humandetection-onhanddetection">GET /gotapi/humanDetection/onHandDetection</a></td><td>手を検出したときの通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-humandetection-onhanddetection">PUT /gotapi/humanDetection/onHandDetection</a></td><td>手を検出したときの通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-humandetection-onhanddetection">DELETE /gotapi/humanDetection/onHandDetection</a></td><td>手を検出したときの通知イベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-humandetection-onbodydetection">GET /gotapi/humanDetection/onBodyDetection</a>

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
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。minHeight < maxHeightとすること、省略時デバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。</td></tr>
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
        <tr><td colspan="2">bodyDetects</td><td>array(object)</td><td>Yes</td><td><b>人体検出リスト</b><br>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td><b>検出領域の中心X座標</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td><b>検出領域の中心Y座標</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">width</td><td>float</td><td>No</td><td><b>検出領域のX方向の幅</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">height</td><td>float</td><td>No</td><td><b>検出領域のY方向の幅</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">confidence</td><td>float</td><td>Yes</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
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

## <a name="put--gotapi-humandetection-onbodydetection">PUT /gotapi/humanDetection/onBodyDetection</a>

### 種別
event

### 概要
体を検出したときの通知イベントを開始する。

当該イベントの通知を停止する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。minHeight < maxHeightとすること、省略時デバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。</td></tr>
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
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="2">bodyDetects</td><td>array(object)</td><td>Yes</td><td><b>人体検出リスト</b><br>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td><b>検出領域の中心X座標</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td><b>検出領域の中心Y座標</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">width</td><td>float</td><td>No</td><td><b>検出領域のX方向の幅</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">height</td><td>float</td><td>No</td><td><b>検出領域のY方向の幅</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">confidence</td><td>float</td><td>Yes</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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

## <a name="delete--gotapi-humandetection-onbodydetection">DELETE /gotapi/humanDetection/onBodyDetection</a>

### 種別
event

### 概要
体を検出したときの通知イベントを停止する。

当該イベントの通知を停止する。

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

## <a name="get--gotapi-humandetection-ondetection">GET /gotapi/humanDetection/onDetection</a>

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">humanDetect</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">exist</td><td>boolean</td><td>Yes</td><td><b>人が検出されたかどうかのフラグ。</b><br>検出された : true<br>検出されない : false</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-humandetection-ondetection">PUT /gotapi/humanDetection/onDetection</a>

### 種別
event

### 概要
人を検出したときの通知イベントを開始する。

当該イベントの通知を開始する。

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
        <tr><td colspan="2">humanDetect</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">exist</td><td>boolean</td><td>Yes</td><td><b>人が検出されたかどうかのフラグ。</b><br>検出された : true<br>検出されない : false</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "humandetection",
  "attribute" : "ondetection",
  "humanDetect" : {
    "exist" : true
  }
}</pre>

## <a name="delete--gotapi-humandetection-ondetection">DELETE /gotapi/humanDetection/onDetection</a>

### 種別
event

### 概要
人を検出したときの通知イベントを停止する。

当該イベントの通知を停止する。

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

## <a name="get--gotapi-humandetection-onfacedetection">GET /gotapi/humanDetection/onFaceDetection</a>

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
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。minHeight < maxHeightとすること、省略時デバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>eyeThreshold</td><td>float</td><td>No</td><td>目の座標検出しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>noseThreshold</td><td>float</td><td>No</td><td>鼻の座標検出しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>mouthThreshold</td><td>float</td><td>No</td><td>口の座標検出しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>blinkThreshold</td><td>float</td><td>No</td><td>目つむり検出しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>ageThreshold</td><td>float</td><td>No</td><td>年齢推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>genderThreshold</td><td>float</td><td>No</td><td>性別推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>faceDirectionThreshold</td><td>float</td><td>No</td><td>顔向き推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>gazeThreshold</td><td>float</td><td>No</td><td>視線推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>expressionThreshold</td><td>float</td><td>No</td><td>表情推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">faceDetects</td><td>array(object)</td><td>Yes</td><td><b>顔検出リスト</b><br>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="2">eyePoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">leftEyeX</td><td>float</td><td>No</td><td><b>左目の中心座標(x)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">leftEyeY</td><td>float</td><td>No</td><td><b>左目の中心座標(y)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">leftEyeWidth</td><td>float</td><td>No</td><td><b>左目の領域幅(w)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">leftEyeHeight</td><td>float</td><td>No</td><td><b>左目の領域幅(h)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEyeX</td><td>float</td><td>No</td><td><b>右目の中心座標(x)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEyeY</td><td>float</td><td>No</td><td><b>右目の中心座標(y)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEyeWidth</td><td>float</td><td>No</td><td><b>右目の領域幅(w)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEyeHeight</td><td>float</td><td>No</td><td><b>右目の領域幅(h)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">nosePoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">noseX</td><td>float</td><td>No</td><td><b>鼻の中心座標(x)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">noseY</td><td>float</td><td>No</td><td><b>鼻の中心座標(y)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">noseWidth</td><td>float</td><td>No</td><td><b>鼻の領域幅(w)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">noseHeight</td><td>float</td><td>No</td><td><b>鼻の領域幅(h)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">mouthPoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">mouthX</td><td>float</td><td>No</td><td><b>口の中心座標(x)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">mouthY</td><td>float</td><td>No</td><td><b>口の中心座標(y)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">mouthWidth</td><td>float</td><td>No</td><td><b>口の領域幅(w)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">mouthHeight</td><td>float</td><td>No</td><td><b>口の領域幅(h)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">blinkResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">leftEye</td><td>float</td><td>No</td><td><b>目つむり度合(左)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEye</td><td>float</td><td>No</td><td><b>目つむり度合(右)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">ageResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">age</td><td>integer</td><td>No</td><td><b>年齢</b><br></td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">genderResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">gender</td><td>string</td><td>No</td><td><b>性別</b><br>male : 男性<br>female : 女性</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">faceDirectionResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">yaw</td><td>integer</td><td>No</td><td><b>左右方向角度</b><br>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">pitch</td><td>integer</td><td>No</td><td><b>上下方向角度</b><br>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">roll</td><td>integer</td><td>No</td><td><b>顔傾き角度</b><br>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">gazeResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">gazeLR</td><td>integer</td><td>No</td><td><b>左右角度</b><br>-90~90[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">gateUD</td><td>integer</td><td>No</td><td><b>上下角度</b><br>-90~90[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">expressionResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">expression</td><td>string</td><td>No</td><td><b>左右角度</b><br>unknown : 無表情<br>smile : 笑 い/喜び<br>surprise : 驚き<br>mad : 怒り<br>sad : 悲しみ</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "faceDetects" : [ {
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

## <a name="put--gotapi-humandetection-onfacedetection">PUT /gotapi/humanDetection/onFaceDetection</a>

### 種別
event

### 概要
顔を検出したときの通知イベントを開始する。

当該イベントの通知を開始する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。minHeight < maxHeightとすること、省略時デバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>eyeThreshold</td><td>float</td><td>No</td><td>目の座標検出しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>noseThreshold</td><td>float</td><td>No</td><td>鼻の座標検出しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>mouthThreshold</td><td>float</td><td>No</td><td>口の座標検出しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>blinkThreshold</td><td>float</td><td>No</td><td>目つむり検出しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>ageThreshold</td><td>float</td><td>No</td><td>年齢推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>genderThreshold</td><td>float</td><td>No</td><td>性別推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>faceDirectionThreshold</td><td>float</td><td>No</td><td>顔向き推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>gazeThreshold</td><td>float</td><td>No</td><td>視線推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>expressionThreshold</td><td>float</td><td>No</td><td>表情推定しきい値。省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。</td></tr>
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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">faceDetects</td><td>array(object)</td><td>Yes</td><td><b>顔検出リスト</b><br>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="2">eyePoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">leftEyeX</td><td>float</td><td>No</td><td><b>左目の中心座標(x)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">leftEyeY</td><td>float</td><td>No</td><td><b>左目の中心座標(y)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">leftEyeWidth</td><td>float</td><td>No</td><td><b>左目の領域幅(w)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">leftEyeHeight</td><td>float</td><td>No</td><td><b>左目の領域幅(h)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEyeX</td><td>float</td><td>No</td><td><b>右目の中心座標(x)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEyeY</td><td>float</td><td>No</td><td><b>右目の中心座標(y)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEyeWidth</td><td>float</td><td>No</td><td><b>右目の領域幅(w)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEyeHeight</td><td>float</td><td>No</td><td><b>右目の領域幅(h)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">nosePoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">noseX</td><td>float</td><td>No</td><td><b>鼻の中心座標(x)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">noseY</td><td>float</td><td>No</td><td><b>鼻の中心座標(y)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">noseWidth</td><td>float</td><td>No</td><td><b>鼻の領域幅(w)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">noseHeight</td><td>float</td><td>No</td><td><b>鼻の領域幅(h)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">mouthPoints</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">mouthX</td><td>float</td><td>No</td><td><b>口の中心座標(x)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">mouthY</td><td>float</td><td>No</td><td><b>口の中心座標(y)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">mouthWidth</td><td>float</td><td>No</td><td><b>口の領域幅(w)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">mouthHeight</td><td>float</td><td>No</td><td><b>口の領域幅(h)</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">blinkResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">leftEye</td><td>float</td><td>No</td><td><b>目つむり度合(左)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">rightEye</td><td>float</td><td>No</td><td><b>目つむり度合(右)</b><br>0.0~1.0</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">ageResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">age</td><td>integer</td><td>No</td><td><b>年齢</b><br></td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">genderResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">gender</td><td>string</td><td>No</td><td><b>性別</b><br>male : 男性<br>female : 女性</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">faceDirectionResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">yaw</td><td>integer</td><td>No</td><td><b>左右方向角度</b><br>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">pitch</td><td>integer</td><td>No</td><td><b>上下方向角度</b><br>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">roll</td><td>integer</td><td>No</td><td><b>顔傾き角度</b><br>-180~180[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">gazeResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">gazeLR</td><td>integer</td><td>No</td><td><b>左右角度</b><br>-90~90[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">gateUD</td><td>integer</td><td>No</td><td><b>上下角度</b><br>-90~90[degree]</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="2">expressionResults</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">expression</td><td>string</td><td>No</td><td><b>左右角度</b><br>unknown : 無表情<br>smile : 笑 い/喜び<br>surprise : 驚き<br>mad : 怒り<br>sad : 悲しみ</td></tr>
        <tr><td></td><td></td><td colspan="1">confidence</td><td>float</td><td>No</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "humandetection",
  "attribute" : "onfacedetection",
  "faceDetects" : [ {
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

## <a name="delete--gotapi-humandetection-onfacedetection">DELETE /gotapi/humanDetection/onFaceDetection</a>

### 種別
event

### 概要
顔を検出したときの通知イベントを停止する。

当該イベントの通知を停止する。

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

## <a name="get--gotapi-humandetection-onhanddetection">GET /gotapi/humanDetection/onHandDetection</a>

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
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。minHeight < maxHeightとすること、省略時デバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">handDetects</td><td>array(object)</td><td>Yes</td><td><b>手検出リスト</b><br>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td><b>検出領域の中心X座標</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td><b>検出領域の中心Y座標</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">width</td><td>float</td><td>No</td><td><b>検出領域のX方向の幅</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">height</td><td>float</td><td>No</td><td><b>検出領域のY方向の幅</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">confidence</td><td>float</td><td>Yes</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-humandetection-onhanddetection">PUT /gotapi/humanDetection/onHandDetection</a>

### 種別
event

### 概要
手を検出したときの通知イベントを開始する。

当該イベントの通知を開始する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>threshold</td><td>float</td><td>No</td><td>検出しきい値。省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minWidth</td><td>float</td><td>No</td><td>検出最小サイズ(w)。minHeight < maxHeightとすること、省略時デバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>minHeight</td><td>float</td><td>No</td><td>検出最小サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxWidth</td><td>float</td><td>No</td><td>検出最大サイズ(w)。minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>maxHeight</td><td>float</td><td>No</td><td>検出最大サイズ(h)。minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
        <tr><td>options</td><td>array(string)</td><td>No</td><td>利用するオプション機能。利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。</td></tr>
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
        <tr><td colspan="2">handDetects</td><td>array(object)</td><td>Yes</td><td><b>手検出リスト</b><br>検出された数分出現する。</td></tr>
        <tr><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td><b>検出領域の中心X座標</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td><b>検出領域の中心Y座標</b><br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">width</td><td>float</td><td>No</td><td><b>検出領域のX方向の幅</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">height</td><td>float</td><td>No</td><td><b>検出領域のY方向の幅</b><br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td></tr>
        <tr><td></td><td colspan="1">confidence</td><td>float</td><td>Yes</td><td><b>解析の信頼度</b><br>0.0~1.0</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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

## <a name="delete--gotapi-humandetection-onhanddetection">DELETE /gotapi/humanDetection/onHandDetection</a>

### 種別
event

### 概要
手を検出したときの通知イベントを停止する。

当該イベントの通知を停止する。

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
