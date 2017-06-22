## 概要
スマートデバイスの近接センサーの物/人の検知を通知するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#proximityOnDeviceProximityGet">GET /gotapi/proximity/onDeviceProximity</a></td><td>スマートデバイスの近接センサーの物の検知を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#proximityOnDeviceProximityPut">PUT /gotapi/proximity/onDeviceProximity</a></td><td>スマートデバイスの近接センサーの物の検知を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#proximityOnDeviceProximityDelete">DELETE /gotapi/proximity/onDeviceProximity</a></td><td>スマートデバイスの近接センサーの物の検知を通知するイベントを停止する。</td></tr>
        <tr><td><a href="#proximityOnUserProximityGet">GET /gotapi/proximity/onUserProximity</a></td><td>スマートデバイスの近接センサーのユーザ検知を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#proximityOnUserProximityPut">PUT /gotapi/proximity/onUserProximity</a></td><td>スマートデバイスの近接センサーのユーザ検知を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#proximityOnUserProximityDelete">DELETE /gotapi/proximity/onUserProximity</a></td><td>スマートデバイスの近接センサーのユーザ検知を通知するイベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="proximityOnDeviceProximityGet">GET /gotapi/proximity/onDeviceProximity</a>

### 種別
one-shot

### 概要
スマートデバイスの近接センサーの物の検知を通知するイベントを取得する。

スマートデバイスの近接センサーの情報を近接距離最小/最大値の範囲で連続的にイベント発行する。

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
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">近接イベント</td><td>proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">近接距離</td><td>value</td><td>integer</td><td>No</td><td>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">近接距離最小値</td><td>min</td><td>integer</td><td>No</td><td>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">近接距離最大値</td><td>max</td><td>integer</td><td>No</td><td>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">閾値</td><td>threshold</td><td>integer</td><td>No</td><td>cm単位の距離の閾値。</td></tr>
        <tr><td></td><td colspan="1">距離識別子</td><td>range</td><td>string</td><td>No</td><td>距離を示す文字列。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "proximity" : {
    "value" : 12.3456,
    "min" : 1.23456,
    "max" : 123.456,
    "threshold" : 12.3456,
    "range" : "NEAR"
  }
}</pre>

## <a name="proximityOnDeviceProximityPut">PUT /gotapi/proximity/onDeviceProximity</a>

### 種別
event

### 概要
スマートデバイスの近接センサーの物の検知を通知するイベントを開始する。

スマートデバイスの近接センサーの情報を近接距離最小/最大値の範囲で連続的にイベント発行する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">近接イベント</td><td>proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">近接距離</td><td>value</td><td>integer</td><td>No</td><td>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">近接距離最小値</td><td>min</td><td>integer</td><td>No</td><td>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">近接距離最大値</td><td>max</td><td>integer</td><td>No</td><td>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">閾値</td><td>threshold</td><td>integer</td><td>No</td><td>cm単位の距離の閾値。</td></tr>
        <tr><td></td><td colspan="1">距離識別子</td><td>range</td><td>string</td><td>No</td><td>距離を示す文字列。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "proximity",
  "attribute" : "ondeviceproximity",
  "proximity" : {
    "value" : 12.3456,
    "min" : 1.23456,
    "max" : 123.456,
    "threshold" : 12.3456,
    "range" : "NEAR"
  }
}</pre>

## <a name="proximityOnDeviceProximityDelete">DELETE /gotapi/proximity/onDeviceProximity</a>

### 種別
event

### 概要
スマートデバイスの近接センサーの物の検知を通知するイベントを停止する。

スマートデバイスの近接センサーの情報を近接距離最小/最大値の範囲で連続的にイベント発行する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">近接イベント</td><td>proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">近接距離</td><td>value</td><td>integer</td><td>No</td><td>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">近接距離最小値</td><td>min</td><td>integer</td><td>No</td><td>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">近接距離最大値</td><td>max</td><td>integer</td><td>No</td><td>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">閾値</td><td>threshold</td><td>integer</td><td>No</td><td>cm単位の距離の閾値。</td></tr>
        <tr><td></td><td colspan="1">距離識別子</td><td>range</td><td>string</td><td>No</td><td>距離を示す文字列。</td></tr>
    </tbody>
</table>

## <a name="proximityOnUserProximityGet">GET /gotapi/proximity/onUserProximity</a>

### 種別
one-shot

### 概要
スマートデバイスの近接センサーのユーザ検知を通知するイベントを取得する。

ユーザ検知とは、例えば通話時にスマートフォンの画面を耳元に近接させた場合等に発生する。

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
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">近接イベント</td><td>proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">近接の有無</td><td>near</td><td>boolean</td><td>Yes</td><td>ユーザがデバイスに近接しているかどうか。<br>true: 近接している<br>false: 近接していない</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "proximity" : {
    "near" : true
  }
}</pre>

## <a name="proximityOnUserProximityPut">PUT /gotapi/proximity/onUserProximity</a>

### 種別
event

### 概要
スマートデバイスの近接センサーのユーザ検知を通知するイベントを開始する。

ユーザ検知とは、例えば通話時にスマートフォンの画面を耳元に近接させた場合等に発生する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">近接イベント</td><td>proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">近接の有無</td><td>near</td><td>boolean</td><td>Yes</td><td>ユーザがデバイスに近接しているかどうか。<br>true: 近接している<br>false: 近接していない</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "proximity",
  "attribute" : "onuserproximity",
  "proximity" : {
    "near" : true
  }
}</pre>

## <a name="proximityOnUserProximityDelete">DELETE /gotapi/proximity/onUserProximity</a>

### 種別
event

### 概要
スマートデバイスの近接センサーのユーザ検知を通知するイベントを停止する。

ユーザ検知とは、例えば通話時にスマートフォンの画面を耳元に近接させた場合等に発生する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">近接イベント</td><td>proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">近接の有無</td><td>near</td><td>boolean</td><td>Yes</td><td>ユーザがデバイスに近接しているかどうか。<br>true: 近接している<br>false: 近接していない</td></tr>
    </tbody>
</table>
