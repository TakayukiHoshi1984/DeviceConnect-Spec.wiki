## 概要
Spheroに搭載されているセンサーの値を通知するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-sphero-collision-oncollision">GET /gotapi/sphero/collision/onCollision</a></td><td>Spheroの衝突イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-sphero-collision-oncollision">PUT /gotapi/sphero/collision/onCollision</a></td><td>Spheroの衝突イベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-sphero-collision-oncollision">DELETE /gotapi/sphero/collision/onCollision</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-sphero-locator-onlocator">GET /gotapi/sphero/locator/onLocator</a></td><td>Spheroの位置と速度を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-sphero-locator-onlocator">PUT /gotapi/sphero/locator/onLocator</a></td><td>Spheroの位置と速度を通知するイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-sphero-locator-onlocator">DELETE /gotapi/sphero/locator/onLocator</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-sphero-quaternion-onquaternion">GET /gotapi/sphero/quaternion/onQuaternion</a></td><td>Spheroの四元数を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-sphero-quaternion-onquaternion">PUT /gotapi/sphero/quaternion/onQuaternion</a></td><td>Spheroの四元数を通知するイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-sphero-quaternion-onquaternion">DELETE /gotapi/sphero/quaternion/onQuaternion</a></td><td>当該イベントの通知を停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-sphero-collision-oncollision">GET /gotapi/sphero/collision/onCollision</a>

### 種別
one-shot

### 概要
Spheroの衝突イベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">collision</td><td>object</td><td>Yes</td><td>衝突イベントオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">impactAcceleration</td><td>object</td><td>No</td><td>衝突加速度。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td>x軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td>y軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td></td><td colspan="1">z</td><td>float</td><td>Yes</td><td>z軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td colspan="2">impactAxis</td><td>object</td><td>No</td><td>衝突軸。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>boolean</td><td>Yes</td><td>x軸成分。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>boolean</td><td>Yes</td><td>y軸成分。</td></tr>
        <tr><td></td><td colspan="2">impactPower</td><td>object</td><td>No</td><td>衝突力。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td>x軸成分。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td>y軸成分。</td></tr>
        <tr><td></td><td colspan="2">impactSpeed</td><td>float</td><td>No</td><td>衝突速度(単位: cm/s)</td></tr>
        <tr><td></td><td colspan="2">impactTimestamp</td><td>long</td><td>No</td><td>衝突した時間のタイムスタンプ(単位: ミリ秒)</td></tr>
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
  "collision" : {
    "impactAxis" : {
      "x" : true,
      "y" : false
    },
    "impactPower" : {
      "x" : 152,
      "y" : 75
    },
    "impactSpeed" : 0,
    "impactTimestamp" : 1483241696789,
    "impactAcceleration" : {
      "x" : -1.57421875,
      "y" : -1.53076171875,
      "z" : 0
    }
  }
}</pre>

## <a name="put--gotapi-sphero-collision-oncollision">PUT /gotapi/sphero/collision/onCollision</a>

### 種別
event

### 概要
Spheroの衝突イベントの受信を開始する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">collision</td><td>object</td><td>Yes</td><td>衝突イベントオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">impactAcceleration</td><td>object</td><td>No</td><td>衝突加速度。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td>x軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td>y軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td></td><td colspan="1">z</td><td>float</td><td>Yes</td><td>z軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td colspan="2">impactAxis</td><td>object</td><td>No</td><td>衝突軸。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>boolean</td><td>Yes</td><td>x軸成分。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>boolean</td><td>Yes</td><td>y軸成分。</td></tr>
        <tr><td></td><td colspan="2">impactPower</td><td>object</td><td>No</td><td>衝突力。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>float</td><td>Yes</td><td>x軸成分。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>float</td><td>Yes</td><td>y軸成分。</td></tr>
        <tr><td></td><td colspan="2">impactSpeed</td><td>float</td><td>No</td><td>衝突速度(単位: cm/s)</td></tr>
        <tr><td></td><td colspan="2">impactTimestamp</td><td>long</td><td>No</td><td>衝突した時間のタイムスタンプ(単位: ミリ秒)</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "sphero",
  "interface" : "collision",
  "attribute" : "oncollision",
  "collision" : {
    "impactAxis" : {
      "x" : true,
      "y" : false
    },
    "impactPower" : {
      "x" : 152,
      "y" : 75
    },
    "impactSpeed" : 0,
    "impactTimestamp" : 1483241696789,
    "impactAcceleration" : {
      "x" : -1.57421875,
      "y" : -1.53076171875,
      "z" : 0
    }
  }
}</pre>

## <a name="delete--gotapi-sphero-collision-oncollision">DELETE /gotapi/sphero/collision/onCollision</a>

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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="get--gotapi-sphero-locator-onlocator">GET /gotapi/sphero/locator/onLocator</a>

### 種別
one-shot

### 概要
Spheroの位置と速度を通知するイベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">locator</td><td>object</td><td>Yes</td><td>Spheroの位置座標オブジェクト。</td></tr>
        <tr><td></td><td colspan="1">positionX</td><td>float</td><td>Yes</td><td>位置のx座標 (単位: cm)</td></tr>
        <tr><td></td><td colspan="1">positionY</td><td>float</td><td>Yes</td><td>位置のy座標 (単位: cm)</td></tr>
        <tr><td></td><td colspan="1">velocityX</td><td>float</td><td>Yes</td><td>速度のx成分 (単位:cm/s)</td></tr>
        <tr><td></td><td colspan="1">velocityY</td><td>float</td><td>Yes</td><td>速度のy成分 (単位:cm/s)</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "locator" : {
    "positionX" : -3,
    "positionY" : 5,
    "velocityX" : -10,
    "velocityY" : -1.5
  }
}</pre>

## <a name="put--gotapi-sphero-locator-onlocator">PUT /gotapi/sphero/locator/onLocator</a>

### 種別
event

### 概要
Spheroの位置と速度を通知するイベントの受信を開始する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
        <tr><td colspan="2">locator</td><td>object</td><td>Yes</td><td>Spheroの位置座標オブジェクト。</td></tr>
        <tr><td></td><td colspan="1">positionX</td><td>float</td><td>Yes</td><td>位置のx座標 (単位: cm)</td></tr>
        <tr><td></td><td colspan="1">positionY</td><td>float</td><td>Yes</td><td>位置のy座標 (単位: cm)</td></tr>
        <tr><td></td><td colspan="1">velocityX</td><td>float</td><td>Yes</td><td>速度のx成分 (単位:cm/s)</td></tr>
        <tr><td></td><td colspan="1">velocityY</td><td>float</td><td>Yes</td><td>速度のy成分 (単位:cm/s)</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "sphero",
  "interface" : "locator",
  "attribute" : "onlocator",
  "locator" : {
    "positionX" : -3,
    "positionY" : 5,
    "velocityX" : -10,
    "velocityY" : -1.5
  }
}</pre>

## <a name="delete--gotapi-sphero-locator-onlocator">DELETE /gotapi/sphero/locator/onLocator</a>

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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="get--gotapi-sphero-quaternion-onquaternion">GET /gotapi/sphero/quaternion/onQuaternion</a>

### 種別
one-shot

### 概要
Spheroの四元数を通知するイベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">quaternion</td><td>object</td><td>Yes</td><td>四元数オブジェクト。</td></tr>
        <tr><td></td><td colspan="1">q0</td><td>float</td><td>Yes</td><td>i軸</td></tr>
        <tr><td></td><td colspan="1">q1</td><td>float</td><td>Yes</td><td>j軸</td></tr>
        <tr><td></td><td colspan="1">q2</td><td>float</td><td>Yes</td><td>k軸</td></tr>
        <tr><td></td><td colspan="1">q3</td><td>float</td><td>Yes</td><td>s軸</td></tr>
        <tr><td></td><td colspan="1">interval</td><td>long</td><td>Yes</td><td>計測のインターバル。(単位: ミリ秒)</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "quaternion" : {
    "q0" : 0.9998000264167786,
    "q1" : -0.0027000000700354576,
    "q2" : -0.010099999606609344,
    "q3" : 0.010900000110268593,
    "interval" : 220
  }
}</pre>

## <a name="put--gotapi-sphero-quaternion-onquaternion">PUT /gotapi/sphero/quaternion/onQuaternion</a>

### 種別
event

### 概要
Spheroの四元数を通知するイベントの受信を開始する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
        <tr><td colspan="2">quaternion</td><td>object</td><td>Yes</td><td>四元数オブジェクト。</td></tr>
        <tr><td></td><td colspan="1">q0</td><td>float</td><td>Yes</td><td>i軸</td></tr>
        <tr><td></td><td colspan="1">q1</td><td>float</td><td>Yes</td><td>j軸</td></tr>
        <tr><td></td><td colspan="1">q2</td><td>float</td><td>Yes</td><td>k軸</td></tr>
        <tr><td></td><td colspan="1">q3</td><td>float</td><td>Yes</td><td>s軸</td></tr>
        <tr><td></td><td colspan="1">interval</td><td>long</td><td>Yes</td><td>計測のインターバル。(単位: ミリ秒)</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "sphero",
  "interface" : "quaternion",
  "attribute" : "onquaternion",
  "quaternion" : {
    "q0" : 0.9998000264167786,
    "q1" : -0.0027000000700354576,
    "q2" : -0.010099999606609344,
    "q3" : 0.010900000110268593,
    "interval" : 220
  }
}</pre>

## <a name="delete--gotapi-sphero-quaternion-onquaternion">DELETE /gotapi/sphero/quaternion/onQuaternion</a>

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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
