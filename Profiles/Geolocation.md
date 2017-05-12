## 概要
スマートデバイスの位置情報機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-geolocation-currentposition">GET /gotapi/geolocation/currentPosition</a></td><td>該当デバイスの現在の位置情報を取得する。</td></tr>
        <tr><td><a href="#get--gotapi-geolocation-onwatchposition">GET /gotapi/geolocation/onWatchPosition</a></td><td>該当デバイスの位置情報定期通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-geolocation-onwatchposition">PUT /gotapi/geolocation/onWatchPosition</a></td><td>該当デバイスの位置情報定期通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-geolocation-onwatchposition">DELETE /gotapi/geolocation/onWatchPosition</a></td><td>該当デバイスの位置情報定期通知イベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-geolocation-currentposition">GET /gotapi/geolocation/currentPosition</a>

### 種別
one-shot

### 概要
該当デバイスの現在の位置情報を取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>highAccuracy</td><td>boolean</td><td>No</td><td>測位精度設定。<br> true : 高精度<br>false : 通常精度<br>省略時はfalse</td></tr>
        <tr><td>maximumAge</td><td>double</td><td>No</td><td>位置情報有効時間（ミリ秒単位）省略時は0mSec<br>※前回呼び出し時から該当時間以上経過していた場合に最新の位置情報を返す。それ以外は前回と同じ位置情報を返す。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">position</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">coordinates</td><td>object</td><td>Yes</td><td><b>座標</b><br>座標のオブジェクト</td></tr>
        <tr><td></td><td></td><td colspan="1">latitude</td><td>float</td><td>No</td><td><b>緯度</b><br>-180～180<br>単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">longitude</td><td>float</td><td>No</td><td><b>経度</b><br>-90～90<br>単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">altitude</td><td>float</td><td>No</td><td><b>高度</b><br>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">accuracy</td><td>float</td><td>No</td><td><b>緯度・経度の誤差</b><br>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">altitudeAccuracy</td><td>float</td><td>No</td><td><b>高度の誤差</b><br>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">heading</td><td>float</td><td>No</td><td><b>方角</b><br>0～359<br>単位：degree<br>真北に対して右回りで 0 ≦ heading ＜ 360</td></tr>
        <tr><td></td><td></td><td colspan="1">speed</td><td>float</td><td>No</td><td><b>速度</b><br>単位：m/Sec</td></tr>
        <tr><td></td><td colspan="2">timeStamp</td><td>float</td><td>Yes</td><td><b>測位時刻</b><br>エポックからのミリ秒</td></tr>
        <tr><td></td><td colspan="2">timeStampString</td><td>string</td><td>Yes</td><td><b>測位時刻 (文字列)</b><br>測位時刻を文字列表記<br>[YYYYMMDDHHMMSS.sss+/-HHMM]形式</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
    "timeStampString" : "20170101123456.789+0900"
  }
}</pre>

## <a name="get--gotapi-geolocation-onwatchposition">GET /gotapi/geolocation/onWatchPosition</a>

### 種別
one-shot

### 概要
該当デバイスの位置情報定期通知イベントを取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>highAccuracy</td><td>boolean</td><td>No</td><td>測位精度設定。<br> true : 高精度<br>false : 通常精度<br>省略時はfalse</td></tr>
        <tr><td>interval</td><td>double</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">position</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">coordinates</td><td>object</td><td>Yes</td><td><b>座標</b><br>座標のオブジェクト</td></tr>
        <tr><td></td><td></td><td colspan="1">latitude</td><td>float</td><td>No</td><td><b>緯度</b><br>-180～180<br>単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">longitude</td><td>float</td><td>No</td><td><b>経度</b><br>-90～90<br>単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">altitude</td><td>float</td><td>No</td><td><b>高度</b><br>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">accuracy</td><td>float</td><td>No</td><td><b>緯度・経度の誤差</b><br>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">altitudeAccuracy</td><td>float</td><td>No</td><td><b>高度の誤差</b><br>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">heading</td><td>float</td><td>No</td><td><b>方角</b><br>0～359<br>単位：degree<br>真北に対して右回りで 0 ≦ heading ＜ 360</td></tr>
        <tr><td></td><td></td><td colspan="1">speed</td><td>float</td><td>No</td><td><b>速度</b><br>単位：m/Sec</td></tr>
        <tr><td></td><td colspan="2">timeStamp</td><td>float</td><td>Yes</td><td><b>測位時刻</b><br>エポックからのミリ秒</td></tr>
        <tr><td></td><td colspan="2">timeStampString</td><td>string</td><td>Yes</td><td><b>測位時刻 (文字列)</b><br>測位時刻を文字列表記<br>[YYYYMMDDHHMMSS.sss+/-HHMM]形式</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
    "timeStampString" : "20170101123456.789+0900"
  }
}</pre>

## <a name="put--gotapi-geolocation-onwatchposition">PUT /gotapi/geolocation/onWatchPosition</a>

### 種別
event

### 概要
該当デバイスの位置情報定期通知イベントを開始する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>highAccuracy</td><td>boolean</td><td>No</td><td>測位精度設定。<br> true : 高精度<br>false : 通常精度<br>省略時はfalse</td></tr>
        <tr><td>interval</td><td>double</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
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
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">position</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">coordinates</td><td>object</td><td>Yes</td><td><b>座標</b><br>座標のオブジェクト</td></tr>
        <tr><td></td><td></td><td colspan="1">latitude</td><td>float</td><td>No</td><td><b>緯度</b><br>-180～180<br>単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">longitude</td><td>float</td><td>No</td><td><b>経度</b><br>-90～90<br>単位：degree</td></tr>
        <tr><td></td><td></td><td colspan="1">altitude</td><td>float</td><td>No</td><td><b>高度</b><br>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">accuracy</td><td>float</td><td>No</td><td><b>緯度・経度の誤差</b><br>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">altitudeAccuracy</td><td>float</td><td>No</td><td><b>高度の誤差</b><br>単位：m</td></tr>
        <tr><td></td><td></td><td colspan="1">heading</td><td>float</td><td>No</td><td><b>方角</b><br>0～359<br>単位：degree<br>真北に対して右回りで 0 ≦ heading ＜ 360</td></tr>
        <tr><td></td><td></td><td colspan="1">speed</td><td>float</td><td>No</td><td><b>速度</b><br>単位：m/Sec</td></tr>
        <tr><td></td><td colspan="2">timeStamp</td><td>float</td><td>Yes</td><td><b>測位時刻</b><br>エポックからのミリ秒</td></tr>
        <tr><td></td><td colspan="2">timeStampString</td><td>string</td><td>Yes</td><td><b>測位時刻 (文字列)</b><br>測位時刻を文字列表記<br>[YYYYMMDDHHMMSS.sss+/-HHMM]形式</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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
    "timeStampString" : "20170101123456.789+0900"
  }
}</pre>

## <a name="delete--gotapi-geolocation-onwatchposition">DELETE /gotapi/geolocation/onWatchPosition</a>

### 種別
event

### 概要
該当デバイスの位置情報定期通知イベントを停止する。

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
