## 概要
歩行状態を通知する機能を提供するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-walkstate-onwalkstate">GET /gotapi/walkState/onWalkState</a></td><td>該当デバイスの歩行状態計測イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-walkstate-onwalkstate">PUT /gotapi/walkState/onWalkState</a></td><td>該当デバイスの歩行状態計測イベントを通知する。</td></tr>
        <tr><td><a href="#delete--gotapi-walkstate-onwalkstate">DELETE /gotapi/walkState/onWalkState</a></td><td>該当デバイスの歩行状態計測イベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-walkstate-onwalkstate">GET /gotapi/walkState/onWalkState</a>

### 種別
one-shot

### 概要
該当デバイスの歩行状態計測イベントを取得する。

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
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">walk</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">step</td><td>double</td><td>Yes</td><td>歩数。単位は歩。</td></tr>
        <tr><td></td><td colspan="1">state</td><td>string</td><td>Yes</td><td><ul><li>Stop:停止</li><li>Walking:歩行</li><li>Running:走行</li></ul></td></tr>
        <tr><td></td><td colspan="1">speed</td><td>double</td><td>Yes</td><td>距離。単位はkm。</td></tr>
        <tr><td></td><td colspan="1">balance</td><td>double</td><td>Yes</td><td>左右のバランス。1に近いほど左右のバランスが良い。<br>-1.0〜1.0</td></tr>
        <tr><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">timeStampString</td><td>string</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "walk" : {
    "step" : 123456,
    "state" : "Walking",
    "speed" : 5.799,
    "distance" : 12.3456,
    "balance" : 0.16,
    "timeStamp" : 1483241696789,
    "timeStampString" : "20170101123456.789+0900"
  }
}</pre>

## <a name="put--gotapi-walkstate-onwalkstate">PUT /gotapi/walkState/onWalkState</a>

### 種別
event

### 概要
該当デバイスの歩行状態計測イベントを通知する。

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
        <tr><td colspan="2">walk</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">step</td><td>double</td><td>Yes</td><td>歩数。単位は歩。</td></tr>
        <tr><td></td><td colspan="1">state</td><td>string</td><td>Yes</td><td><ul><li>Stop:停止</li><li>Walking:歩行</li><li>Running:走行</li></ul></td></tr>
        <tr><td></td><td colspan="1">speed</td><td>double</td><td>Yes</td><td>距離。単位はkm。</td></tr>
        <tr><td></td><td colspan="1">balance</td><td>double</td><td>Yes</td><td>左右のバランス。1に近いほど左右のバランスが良い。<br>-1.0〜1.0</td></tr>
        <tr><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">timeStampString</td><td>string</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "walkstate",
  "attribute" : "onwalkstate",
  "walk" : {
    "step" : 123456,
    "state" : "Walking",
    "speed" : 5.799,
    "distance" : 12.3456,
    "balance" : 0.16,
    "timeStamp" : 1483241696789,
    "timeStampString" : "20170101123456.789+0900"
  }
}</pre>

## <a name="delete--gotapi-walkstate-onwalkstate">DELETE /gotapi/walkState/onWalkState</a>

### 種別
event

### 概要
該当デバイスの歩行状態計測イベントを停止する。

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
