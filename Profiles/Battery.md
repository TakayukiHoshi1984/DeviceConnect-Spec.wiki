## 概要
スマートデバイスのバッテリー情報を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-battery">GET /gotapi/battery</a></td><td>スマートデバイスのバッテリー情報を取得する。</td></tr>
        <tr><td><a href="#get--gotapi-battery-charging">GET /gotapi/battery/charging</a></td><td>スマートデバイスの充電状態フラグを取得する。</td></tr>
        <tr><td><a href="#get--gotapi-battery-chargingtime">GET /gotapi/battery/chargingTime</a></td><td>スマートデバイスの充電完了時間を取得する。</td></tr>
        <tr><td><a href="#get--gotapi-battery-dischargingtime">GET /gotapi/battery/dischargingTime</a></td><td>スマートデバイスの放電完了時間を取得する。</td></tr>
        <tr><td><a href="#get--gotapi-battery-level">GET /gotapi/battery/level</a></td><td>スマートデバイスのバッテリー残量を取得する。</td></tr>
        <tr><td><a href="#get--gotapi-battery-onbatterychange">GET /gotapi/battery/onBatteryChange</a></td><td>スマートデバイスのバッテリー状態変化通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-battery-onbatterychange">PUT /gotapi/battery/onBatteryChange</a></td><td>スマートデバイスのバッテリーの状態が変化したことを通知する。</td></tr>
        <tr><td><a href="#delete--gotapi-battery-onbatterychange">DELETE /gotapi/battery/onBatteryChange</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-battery-onchargingchange">GET /gotapi/battery/onChargingChange</a></td><td>スマートデバイスのバッテリー充電状態変化通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-battery-onchargingchange">PUT /gotapi/battery/onChargingChange</a></td><td>スマートフォンもしくは周辺機器へ他方のスマートデバイスのバッテリーの充電状態が変化したことを通知する。</td></tr>
        <tr><td><a href="#delete--gotapi-battery-onchargingchange">DELETE /gotapi/battery/onChargingChange</a></td><td>当該イベントの通知を停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-battery">GET /gotapi/battery</a>

### 種別
one-shot

### 概要
スマートデバイスのバッテリー情報を取得する。

スマートデバイスのバッテリー情報として取得できない値がある場合は適切な値を代入してレスポンスを返却する。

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
        <tr><td colspan="1">level</td><td>float</td><td>No</td><td><b>バッテリー残量。</b><br>範囲: 0.0 <= level <= 1.0</td></tr>
        <tr><td colspan="1">chargingTime</td><td>long</td><td>No</td><td><b>完全充電までの時間(秒)。</b><br>満充電、または非充電中の場合は0。<br>システムとして取得出来ない場合はNumber.MAX_VALUE。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">charging</td><td>boolean</td><td>Yes</td><td><b>充電状態フラグ。</b><br>充電中:true<br>非充電中:false</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">dischargingTime</td><td>long</td><td>No</td><td><b>完全放電までの時間(秒)。</b><br>充電中、またはシステムとして取得出来ない場合はNumber.MAX_VALUE</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "charging" : true,
  "chargingTime" : 10,
  "dischargingTime" : 0,
  "level" : 0.8
}</pre>

## <a name="get--gotapi-battery-charging">GET /gotapi/battery/charging</a>

### 種別
one-shot

### 概要
スマートデバイスの充電状態フラグを取得する。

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
        <tr><td colspan="1">charging</td><td>boolean</td><td>Yes</td><td><b>充電状態フラグ</b><br>充電中:true<br>非充電中:false</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "charging" : true
}</pre>

## <a name="get--gotapi-battery-chargingtime">GET /gotapi/battery/chargingTime</a>

### 種別
one-shot

### 概要
スマートデバイスの充電完了時間を取得する。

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
        <tr><td colspan="1">chargingTime</td><td>long</td><td>Yes</td><td><b>完全充電までの時間(秒)。</b><br>満充電、または非充電中の場合は0。システムとして取得出来ない場合はNumber.MAX_VALUE。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "chargingTime" : 10
}</pre>

## <a name="get--gotapi-battery-dischargingtime">GET /gotapi/battery/dischargingTime</a>

### 種別
one-shot

### 概要
スマートデバイスの放電完了時間を取得する。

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
        <tr><td colspan="1">dischargingTime</td><td>long</td><td>Yes</td><td><b>完全放電までの時間(秒)。</b><br>充電中、またはシステムとして取得出来ない場合はNumber.MAX_VALUE。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "dischargingTime" : 0
}</pre>

## <a name="get--gotapi-battery-level">GET /gotapi/battery/level</a>

### 種別
one-shot

### 概要
スマートデバイスのバッテリー残量を取得する。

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
        <tr><td colspan="1">level</td><td>float</td><td>Yes</td><td><b>バッテリー残量。</b><br>範囲: 0.0 <= level <= 1.0</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "level" : 0.8
}</pre>

## <a name="get--gotapi-battery-onbatterychange">GET /gotapi/battery/onBatteryChange</a>

### 種別
one-shot

### 概要
スマートデバイスのバッテリー状態変化通知イベントを取得する。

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
        <tr><td colspan="2">battery</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">chargingTime</td><td>long</td><td>Yes</td><td><b>完全充電までの時間(秒)。</b><br>満充電、または非充電中の場合は0。<br>システムとして取得出来ない場合はNumber.MAX_VALUE。</td></tr>
        <tr><td></td><td colspan="1">dischargingTime</td><td>long</td><td>Yes</td><td><b>完全放電までの時間(秒)。</b><br>充電中、またはシステムとして取得出来ない場合はNumber.MAX_VALUE。</td></tr>
        <tr><td></td><td colspan="1">level</td><td>float</td><td>Yes</td><td><b>バッテリー残量。</b><br>範囲: 0.0 <= level <= 1.0</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "battery" : {
    "chargingTime" : 10,
    "dischargingTime" : 0,
    "level" : 0.8
  }
}</pre>

## <a name="put--gotapi-battery-onbatterychange">PUT /gotapi/battery/onBatteryChange</a>

### 種別
event

### 概要
スマートデバイスのバッテリーの状態が変化したことを通知する。

充電時間、放電時間、バッテリー残量の値が変わった時にイベントが発行される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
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
        <tr><td colspan="2">battery</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">chargingTime</td><td>long</td><td>Yes</td><td><b>完全充電までの時間(秒)。</b><br>満充電、または非充電中の場合は0。<br>システムとして取得出来ない場合はNumber.MAX_VALUE。</td></tr>
        <tr><td></td><td colspan="1">dischargingTime</td><td>long</td><td>Yes</td><td><b>完全放電までの時間(秒)。</b><br>充電中、またはシステムとして取得出来ない場合はNumber.MAX_VALUE。</td></tr>
        <tr><td></td><td colspan="1">level</td><td>float</td><td>Yes</td><td><b>バッテリー残量。</b><br>範囲: 0.0 <= level <= 1.0</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "example-service-id",
  "profile" : "battery",
  "attribute" : "onBatteryChange",
  "battery" : {
    "chargingTime" : 10,
    "dischargingTime" : 0,
    "level" : 0.8
  }
}</pre>

## <a name="delete--gotapi-battery-onbatterychange">DELETE /gotapi/battery/onBatteryChange</a>

### 種別
event

### 概要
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

## <a name="get--gotapi-battery-onchargingchange">GET /gotapi/battery/onChargingChange</a>

### 種別
one-shot

### 概要
スマートデバイスのバッテリー充電状態変化通知イベントを取得する。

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
        <tr><td colspan="2">battery</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">charging</td><td>boolean</td><td>Yes</td><td><b>充電状態フラグ</b><br>充電中:true<br>非充電中:false</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "battery" : {
    "charging" : true
  }
}</pre>

## <a name="put--gotapi-battery-onchargingchange">PUT /gotapi/battery/onChargingChange</a>

### 種別
event

### 概要
スマートフォンもしくは周辺機器へ他方のスマートデバイスのバッテリーの充電状態が変化したことを通知する。

充電中フラグの値がtrueからfalse、もしくは、falseからtrueへ変わった時にイベントが発行される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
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
        <tr><td colspan="2">battery</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">charging</td><td>boolean</td><td>Yes</td><td><b>充電状態フラグ</b><br>充電中:true<br>非充電中:false</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "example-service-id",
  "profile" : "battery",
  "attribute" : "onChargingChange",
  "battery" : {
    "charging" : true
  }
}</pre>

## <a name="delete--gotapi-battery-onchargingchange">DELETE /gotapi/battery/onChargingChange</a>

### 種別
event

### 概要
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
