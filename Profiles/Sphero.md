## 概要
Spheroに搭載されているセンサーの値を通知するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapispherocollisiononcollision">GET /gotapi/sphero/collision/onCollision</a></td><td>Spheroの衝突イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapispherocollisiononcollision">PUT /gotapi/sphero/collision/onCollision</a></td><td>Spheroの衝突イベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapispherocollisiononcollision">DELETE /gotapi/sphero/collision/onCollision</a></td><td>Spheroの衝突イベントの受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapispherolocatoronlocator">GET /gotapi/sphero/locator/onLocator</a></td><td>Spheroの位置と速度を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapispherolocatoronlocator">PUT /gotapi/sphero/locator/onLocator</a></td><td>Spheroの位置と速度を通知するイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapispherolocatoronlocator">DELETE /gotapi/sphero/locator/onLocator</a></td><td>Spheroの位置と速度を通知するイベントの受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapispheroquaterniononquaternion">GET /gotapi/sphero/quaternion/onQuaternion</a></td><td>Spheroの四元数を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapispheroquaterniononquaternion">PUT /gotapi/sphero/quaternion/onQuaternion</a></td><td>Spheroの四元数を通知するイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapispheroquaterniononquaternion">DELETE /gotapi/sphero/quaternion/onQuaternion</a></td><td>Spheroの四元数を通知するイベントの受信を停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapispherocollisiononcollision">GET /gotapi/sphero/collision/onCollision</a>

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
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">衝突イベント</td><td>collision</td><td>object</td><td>Yes</td><td>衝突イベントオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">衝突加速度</td><td>impactAcceleration</td><td>object</td><td>No</td><td>衝突加速度。</td></tr>
        <tr><td></td><td></td><td colspan="1">x成分</td><td>x</td><td>float</td><td>Yes</td><td>x軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td></td><td colspan="1">y成分</td><td>y</td><td>float</td><td>Yes</td><td>y軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td></td><td colspan="1">z成分</td><td>z</td><td>float</td><td>Yes</td><td>z軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td colspan="2">衝突軸</td><td>impactAxis</td><td>object</td><td>No</td><td>衝突軸。</td></tr>
        <tr><td></td><td></td><td colspan="1">x成分</td><td>x</td><td>boolean</td><td>Yes</td><td>x成分。</td></tr>
        <tr><td></td><td></td><td colspan="1">y成分</td><td>y</td><td>boolean</td><td>Yes</td><td>y成分。</td></tr>
        <tr><td></td><td colspan="2">衝突力</td><td>impactPower</td><td>object</td><td>No</td><td>衝突力。</td></tr>
        <tr><td></td><td></td><td colspan="1">x成分</td><td>x</td><td>float</td><td>Yes</td><td>x成分。</td></tr>
        <tr><td></td><td></td><td colspan="1">y成分</td><td>y</td><td>float</td><td>Yes</td><td>y成分。</td></tr>
        <tr><td></td><td colspan="2">衝突速度</td><td>impactSpeed</td><td>float</td><td>No</td><td>衝突速度(単位: cm/s)</td></tr>
        <tr><td></td><td colspan="2">衝突時刻</td><td>impactTimeStamp</td><td>long</td><td>No</td><td>衝突した時間のタイムスタンプ(単位: ミリ秒)</td></tr>
        <tr><td></td><td colspan="2">衝突時刻の文字列</td><td>impactTimeStampString</td><td>dateTime</td><td>No</td><td>衝突した時間のタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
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
    "impactTimeStampString" : "2015-05-17T10:02:20+09:00",
    "impactAcceleration" : {
      "x" : -1.57421875,
      "y" : -1.53076171875,
      "z" : 0
    }
  }
}</pre>

## <a id="put-gotapispherocollisiononcollision">PUT /gotapi/sphero/collision/onCollision</a>

### 種別
event

### 概要
Spheroの衝突イベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="3">衝突イベント</td><td>collision</td><td>object</td><td>Yes</td><td>衝突イベントオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">衝突加速度</td><td>impactAcceleration</td><td>object</td><td>No</td><td>衝突加速度。</td></tr>
        <tr><td></td><td></td><td colspan="1">x成分</td><td>x</td><td>float</td><td>Yes</td><td>x軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td></td><td colspan="1">y成分</td><td>y</td><td>float</td><td>Yes</td><td>y軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td></td><td colspan="1">z成分</td><td>z</td><td>float</td><td>Yes</td><td>z軸方向への加速度(cm/s2)</td></tr>
        <tr><td></td><td colspan="2">衝突軸</td><td>impactAxis</td><td>object</td><td>No</td><td>衝突軸。</td></tr>
        <tr><td></td><td></td><td colspan="1">x成分</td><td>x</td><td>boolean</td><td>Yes</td><td>x成分。</td></tr>
        <tr><td></td><td></td><td colspan="1">y成分</td><td>y</td><td>boolean</td><td>Yes</td><td>y成分。</td></tr>
        <tr><td></td><td colspan="2">衝突力</td><td>impactPower</td><td>object</td><td>No</td><td>衝突力。</td></tr>
        <tr><td></td><td></td><td colspan="1">x成分</td><td>x</td><td>float</td><td>Yes</td><td>x成分。</td></tr>
        <tr><td></td><td></td><td colspan="1">y成分</td><td>y</td><td>float</td><td>Yes</td><td>y成分。</td></tr>
        <tr><td></td><td colspan="2">衝突速度</td><td>impactSpeed</td><td>float</td><td>No</td><td>衝突速度(単位: cm/s)</td></tr>
        <tr><td></td><td colspan="2">衝突時刻</td><td>impactTimeStamp</td><td>long</td><td>No</td><td>衝突した時間のタイムスタンプ(単位: ミリ秒)</td></tr>
        <tr><td></td><td colspan="2">衝突時刻の文字列</td><td>impactTimeStampString</td><td>dateTime</td><td>No</td><td>衝突した時間のタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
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
    "impactTimeStamp" : 1483241696789,
    "impactTimeStampString" : "2015-05-17T10:02:20+09:00",
    "impactAcceleration" : {
      "x" : -1.57421875,
      "y" : -1.53076171875,
      "z" : 0
    }
  }
}</pre>

## <a id="delete-gotapispherocollisiononcollision">DELETE /gotapi/sphero/collision/onCollision</a>

### 種別
event

### 概要
Spheroの衝突イベントの受信を停止する。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapispherolocatoronlocator">GET /gotapi/sphero/locator/onLocator</a>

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
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">位置</td><td>locator</td><td>object</td><td>Yes</td><td>Spheroの位置座標オブジェクト。</td></tr>
        <tr><td></td><td colspan="1">x座標</td><td>positionX</td><td>float</td><td>Yes</td><td>位置のx座標 (単位: cm)</td></tr>
        <tr><td></td><td colspan="1">y座標</td><td>positionY</td><td>float</td><td>Yes</td><td>位置のy座標 (単位: cm)</td></tr>
        <tr><td></td><td colspan="1">x成分</td><td>velocityX</td><td>float</td><td>Yes</td><td>速度のx成分 (単位:cm/s)</td></tr>
        <tr><td></td><td colspan="1">y成分</td><td>velocityY</td><td>float</td><td>Yes</td><td>速度のy成分 (単位:cm/s)</td></tr>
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

## <a id="put-gotapispherolocatoronlocator">PUT /gotapi/sphero/locator/onLocator</a>

### 種別
event

### 概要
Spheroの位置と速度を通知するイベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">位置</td><td>locator</td><td>object</td><td>Yes</td><td>Spheroの位置座標オブジェクト。</td></tr>
        <tr><td></td><td colspan="1">x座標</td><td>positionX</td><td>float</td><td>Yes</td><td>位置のx座標 (単位: cm)</td></tr>
        <tr><td></td><td colspan="1">y座標</td><td>positionY</td><td>float</td><td>Yes</td><td>位置のy座標 (単位: cm)</td></tr>
        <tr><td></td><td colspan="1">x成分</td><td>velocityX</td><td>float</td><td>Yes</td><td>速度のx成分 (単位:cm/s)</td></tr>
        <tr><td></td><td colspan="1">y成分</td><td>velocityY</td><td>float</td><td>Yes</td><td>速度のy成分 (単位:cm/s)</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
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

## <a id="delete-gotapispherolocatoronlocator">DELETE /gotapi/sphero/locator/onLocator</a>

### 種別
event

### 概要
Spheroの位置と速度を通知するイベントの受信を停止する。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapispheroquaterniononquaternion">GET /gotapi/sphero/quaternion/onQuaternion</a>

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
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">四元数</td><td>quaternion</td><td>object</td><td>Yes</td><td>四元数オブジェクト。</td></tr>
        <tr><td></td><td colspan="1">i軸</td><td>q0</td><td>float</td><td>Yes</td><td>i軸</td></tr>
        <tr><td></td><td colspan="1">j軸</td><td>q1</td><td>float</td><td>Yes</td><td>j軸</td></tr>
        <tr><td></td><td colspan="1">k軸</td><td>q2</td><td>float</td><td>Yes</td><td>k軸</td></tr>
        <tr><td></td><td colspan="1">s軸</td><td>q3</td><td>float</td><td>Yes</td><td>s軸</td></tr>
        <tr><td></td><td colspan="1">インターバル</td><td>interval</td><td>long</td><td>Yes</td><td>計測のインターバル。(単位: ミリ秒)</td></tr>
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

## <a id="put-gotapispheroquaterniononquaternion">PUT /gotapi/sphero/quaternion/onQuaternion</a>

### 種別
event

### 概要
Spheroの四元数を通知するイベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">四元数</td><td>quaternion</td><td>object</td><td>Yes</td><td>四元数オブジェクト。</td></tr>
        <tr><td></td><td colspan="1">i軸</td><td>q0</td><td>float</td><td>Yes</td><td>i軸</td></tr>
        <tr><td></td><td colspan="1">j軸</td><td>q1</td><td>float</td><td>Yes</td><td>j軸</td></tr>
        <tr><td></td><td colspan="1">k軸</td><td>q2</td><td>float</td><td>Yes</td><td>k軸</td></tr>
        <tr><td></td><td colspan="1">s軸</td><td>q3</td><td>float</td><td>Yes</td><td>s軸</td></tr>
        <tr><td></td><td colspan="1">インターバル</td><td>interval</td><td>long</td><td>Yes</td><td>計測のインターバル。(単位: ミリ秒)</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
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

## <a id="delete-gotapispheroquaterniononquaternion">DELETE /gotapi/sphero/quaternion/onQuaternion</a>

### 種別
event

### 概要
Spheroの四元数を通知するイベントの受信を停止する。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
