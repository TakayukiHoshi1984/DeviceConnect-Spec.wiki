## 概要
スマートデバイスの加速度センサー機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-deviceorientation-ondeviceorientation">GET /gotapi/deviceOrientation/onDeviceOrientation</a></td><td>スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-deviceorientation-ondeviceorientation">PUT /gotapi/deviceOrientation/onDeviceOrientation</a></td><td>スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-deviceorientation-ondeviceorientation">DELETE /gotapi/deviceOrientation/onDeviceOrientation</a></td><td>スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-deviceorientation-ondeviceorientation">GET /gotapi/deviceOrientation/onDeviceOrientation</a>

### 種別
one-shot

### 概要
スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを取得する。

スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">orientation</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">interval</td><td>long</td><td>Yes</td><td><b>インターバル</b><br>インターバル (単位: ミリ秒)</td></tr>
        <tr><td></td><td colspan="2">acceleration</td><td>object</td><td>No</td><td><b>加速度</b><br>加速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td><b>x軸成分</b><br>x軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td><b>y軸成分</b><br>y軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">z</td><td>float</td><td>Yes</td><td><b>z軸成分</b><br>z軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td colspan="2">accelerationIncludingGravity</td><td>object</td><td>No</td><td><b>重力込みの加速度</b><br>重力込みの加速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td><b>x軸成分</b><br>x軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td><b>y軸成分</b><br>y軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">z</td><td>float</td><td>Yes</td><td><b>z軸成分</b><br>z軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td colspan="2">rotationRate</td><td>object</td><td>No</td><td><b>角速度</b><br>角速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">alpha</td><td>float</td><td>Yes</td><td><b>z軸回り成分</b><br>z軸回りの角速度(degree/s)。</td></tr>
        <tr><td></td><td></td><td colspan="1">beta</td><td>float</td><td>Yes</td><td><b>x軸回り成分</b><br>x軸回りの角速度(degree/s)。</td></tr>
        <tr><td></td><td></td><td colspan="1">gamma</td><td>float</td><td>Yes</td><td><b>y軸回り成分</b><br>y軸回りの角速度(degree/s)。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "orientation" : {
    "acceleration" : {
      "x" : 0.12345678901234566,
      "y" : 0.9876543210987654,
      "z" : 0.24680135792468014
    },
    "rotationRate" : {
      "alpha" : -0.24680135792468014,
      "beta" : 0.12345678901234566,
      "gamma" : -0.9876543210987654
    },
    "accelerationIncludingGravity" : {
      "x" : 0.24680135792468014,
      "y" : 0.12345678901234566,
      "z" : 9.87654321098
    },
    "interval" : 0
  }
}</pre>

## <a name="put--gotapi-deviceorientation-ondeviceorientation">PUT /gotapi/deviceOrientation/onDeviceOrientation</a>

### 種別
event

### 概要
スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを開始する。

スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">orientation</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">interval</td><td>long</td><td>Yes</td><td><b>インターバル</b><br>インターバル (単位: ミリ秒)</td></tr>
        <tr><td></td><td colspan="2">acceleration</td><td>object</td><td>No</td><td><b>加速度</b><br>加速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td><b>x軸成分</b><br>x軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td><b>y軸成分</b><br>y軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">z</td><td>float</td><td>Yes</td><td><b>z軸成分</b><br>z軸方向への加速度（m/s2）。</td></tr>
        <tr><td></td><td colspan="2">accelerationIncludingGravity</td><td>object</td><td>No</td><td><b>重力込みの加速度</b><br>重力込みの加速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td><b>x軸成分</b><br>x軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td><b>y軸成分</b><br>y軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td></td><td colspan="1">z</td><td>float</td><td>Yes</td><td><b>z軸成分</b><br>z軸方向への重力込みの加速度（m/s2）。</td></tr>
        <tr><td></td><td colspan="2">rotationRate</td><td>object</td><td>No</td><td><b>角速度</b><br>角速度のオブジェクト。</td></tr>
        <tr><td></td><td></td><td colspan="1">alpha</td><td>float</td><td>Yes</td><td><b>z軸回り成分</b><br>z軸回りの角速度(degree/s)。</td></tr>
        <tr><td></td><td></td><td colspan="1">beta</td><td>float</td><td>Yes</td><td><b>x軸回り成分</b><br>x軸回りの角速度(degree/s)。</td></tr>
        <tr><td></td><td></td><td colspan="1">gamma</td><td>float</td><td>Yes</td><td><b>y軸回り成分</b><br>y軸回りの角速度(degree/s)。</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "deviceorientation",
  "attribute" : "ondeviceorientation",
  "orientation" : {
    "acceleration" : {
      "x" : 0.12345678901234566,
      "y" : 0.9876543210987654,
      "z" : 0.24680135792468014
    },
    "rotationRate" : {
      "alpha" : -0.24680135792468014,
      "beta" : 0.12345678901234566,
      "gamma" : -0.9876543210987654
    },
    "accelerationIncludingGravity" : {
      "x" : 0.24680135792468014,
      "y" : 0.12345678901234566,
      "z" : 9.87654321098
    },
    "interval" : 100
  }
}</pre>

## <a name="delete--gotapi-deviceorientation-ondeviceorientation">DELETE /gotapi/deviceOrientation/onDeviceOrientation</a>

### 種別
event

### 概要
スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を通知するイベントを停止する。

スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。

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
