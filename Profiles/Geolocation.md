## 概要
スマートデバイスの位置情報機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapigeolocationcurrentposition">GET /gotapi/geolocation/currentPosition</a></td><td>該当デバイスの現在の位置情報を取得する。</td></tr>
        <tr><td><a href="#get-gotapigeolocationonwatchposition">GET /gotapi/geolocation/onWatchPosition</a></td><td>該当デバイスの位置情報定期通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapigeolocationonwatchposition">PUT /gotapi/geolocation/onWatchPosition</a></td><td>該当デバイスの位置情報定期通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapigeolocationonwatchposition">DELETE /gotapi/geolocation/onWatchPosition</a></td><td>該当デバイスの位置情報定期通知イベントを停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapigeolocationcurrentposition">GET /gotapi/geolocation/currentPosition</a>

### 種別
one-shot

### 概要
該当デバイスの現在の位置情報を取得する。

現在位置が取得できない場合は、取得するまでリクエストを待たせる。 以前の位置情報を返しても良い場合は、GET /geolocation/onWatchPositionを使用すること。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>highAccuracy</td><td>boolean</td><td>No</td><td>測位精度設定。<br> true : 高精度<br> false : 通常精度<br> 省略時はfalse</td></tr>
        <tr><td>maximumAge</td><td>double</td><td>No</td><td>位置情報有効時間（ミリ秒単位）省略時は0mSec<br> ※前回呼び出し時から該当時間以上経過していた場合に最新の位置情報を返す。<br> それ以外は前回と同じ位置情報を返す。</td></tr>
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
        <tr><td colspan="3">位置情報</td><td>position</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">座標</td><td>coordinates</td><td>object</td><td>Yes</td><td>座標のオブジェクト</td></tr>
        <tr><td></td><td></td><td colspan="1">緯度</td><td>latitude</td><td>float</td><td>No</td><td>-180～180<br> 単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">経度</td><td>longitude</td><td>float</td><td>No</td><td>-90～90<br> 単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">高度</td><td>altitude</td><td>float</td><td>No</td><td>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">緯度・経度の誤差</td><td>accuracy</td><td>float</td><td>No</td><td>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">高度の誤差</td><td>altitudeAccuracy</td><td>float</td><td>No</td><td>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">方角</td><td>heading</td><td>float</td><td>No</td><td>0～359<br> 単位：degree<br> 真北に対して右回りで 0 ≦ heading ＜ 360</td></tr>
        <tr><td></td><td></td><td colspan="1">速度</td><td>speed</td><td>float</td><td>No</td><td>単位：m/Sec</td></tr>
        <tr><td></td><td colspan="2">測位時刻</td><td>timeStamp</td><td>float</td><td>Yes</td><td>エポックからのミリ秒</td></tr>
        <tr><td></td><td colspan="2">測位時刻 (文字列)</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>測位時刻を文字列表記<br>RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "position" : {
    "coordinates" : {
      "latitude" : 37.52104948,
      "longitude" : 139.93875834,
      "altitude" : 285,
      "accuracy" : 31,
      "altitudeAccuracy" : 15,
      "heading" : 0,
      "speed" : 0
    },
    "timeStamp" : 1483241696789,
    "timeStampString" : "2015-05-17T10:02:20+09:00"
  }
}</pre>

## <a id="get-gotapigeolocationonwatchposition">GET /gotapi/geolocation/onWatchPosition</a>

### 種別
one-shot

### 概要
該当デバイスの位置情報定期通知イベントを取得する。

現在の位置情報の取得ができない場合は、以前取得した位置情報を返しても良い。 以前の位置情報も取得できなかった場合はエラーを返す。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>highAccuracy</td><td>boolean</td><td>No</td><td>測位精度設定。<br> true : 高精度<br> false : 通常精度<br> 省略時はfalse</td></tr>
        <tr><td>interval</td><td>double</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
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
        <tr><td colspan="3">位置情報</td><td>position</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">座標</td><td>coordinates</td><td>object</td><td>Yes</td><td>座標のオブジェクト</td></tr>
        <tr><td></td><td></td><td colspan="1">緯度</td><td>latitude</td><td>float</td><td>No</td><td>-180～180<br> 単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">経度</td><td>longitude</td><td>float</td><td>No</td><td>-90～90<br> 単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">高度</td><td>altitude</td><td>float</td><td>No</td><td>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">緯度・経度の誤差</td><td>accuracy</td><td>float</td><td>No</td><td>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">高度の誤差</td><td>altitudeAccuracy</td><td>float</td><td>No</td><td>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">方角</td><td>heading</td><td>float</td><td>No</td><td>0～359<br> 単位：degree<br> 真北に対して右回りで 0 ≦ heading ＜ 360</td></tr>
        <tr><td></td><td></td><td colspan="1">速度</td><td>speed</td><td>float</td><td>No</td><td>単位：m/Sec</td></tr>
        <tr><td></td><td colspan="2">測位時刻</td><td>timeStamp</td><td>float</td><td>Yes</td><td>エポックからのミリ秒</td></tr>
        <tr><td></td><td colspan="2">測位時刻 (文字列)</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>測位時刻を文字列表記<br>RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "position" : {
    "coordinates" : {
      "latitude" : 37.52104948,
      "longitude" : 139.93875834,
      "altitude" : 285,
      "accuracy" : 31,
      "altitudeAccuracy" : 15,
      "heading" : 0,
      "speed" : 0
    },
    "timeStamp" : 1483241696789,
    "timeStampString" : "2015-05-17T10:02:20+09:00"
  }
}</pre>

## <a id="put-gotapigeolocationonwatchposition">PUT /gotapi/geolocation/onWatchPosition</a>

### 種別
event

### 概要
該当デバイスの位置情報定期通知イベントを開始する。

該当デバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>highAccuracy</td><td>boolean</td><td>No</td><td>測位精度設定。<br> true : 高精度<br> false : 通常精度<br> 省略時はfalse</td></tr>
        <tr><td>interval</td><td>double</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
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
        <tr><td colspan="3">位置情報</td><td>position</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">座標</td><td>coordinates</td><td>object</td><td>Yes</td><td>座標のオブジェクト</td></tr>
        <tr><td></td><td></td><td colspan="1">緯度</td><td>latitude</td><td>float</td><td>No</td><td>-180～180<br> 単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">経度</td><td>longitude</td><td>float</td><td>No</td><td>-90～90<br> 単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">高度</td><td>altitude</td><td>float</td><td>No</td><td>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">緯度・経度の誤差</td><td>accuracy</td><td>float</td><td>No</td><td>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">高度の誤差</td><td>altitudeAccuracy</td><td>float</td><td>No</td><td>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">方角</td><td>heading</td><td>float</td><td>No</td><td>0～359<br> 単位：degree<br> 真北に対して右回りで 0 ≦ heading ＜ 360</td></tr>
        <tr><td></td><td></td><td colspan="1">速度</td><td>speed</td><td>float</td><td>No</td><td>単位：m/Sec</td></tr>
        <tr><td></td><td colspan="2">測位時刻</td><td>timeStamp</td><td>float</td><td>Yes</td><td>エポックからのミリ秒</td></tr>
        <tr><td></td><td colspan="2">測位時刻 (文字列)</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>測位時刻を文字列表記<br>RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "geolocation",
  "attribute" : "onwatchposition",
  "position" : {
    "coordinates" : {
      "latitude" : 37.52104948,
      "longitude" : 139.93875834,
      "altitude" : 285,
      "accuracy" : 31,
      "altitudeAccuracy" : 15,
      "heading" : 0,
      "speed" : 0
    },
    "timeStamp" : 1483241696789,
    "timeStampString" : "2015-05-17T10:02:20+09:00"
  }
}</pre>

## <a id="delete-gotapigeolocationonwatchposition">DELETE /gotapi/geolocation/onWatchPosition</a>

### 種別
event

### 概要
該当デバイスの位置情報定期通知イベントを停止する。

該当デバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
