## 概要
スマートデバイスの近接センサーの物/人の検知を通知するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-proximity-ondeviceproximity">GET /gotapi/proximity/onDeviceProximity</a></td><td>スマートデバイスの近接センサーの物の検知を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-proximity-ondeviceproximity">PUT /gotapi/proximity/onDeviceProximity</a></td><td>スマートデバイスの近接センサーの物の検知を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-proximity-ondeviceproximity">DELETE /gotapi/proximity/onDeviceProximity</a></td><td>スマートデバイスの近接センサーの物の検知を通知するイベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-proximity-onuserproximity">GET /gotapi/proximity/onUserProximity</a></td><td>スマートデバイスの近接センサーのユーザ検知を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-proximity-onuserproximity">PUT /gotapi/proximity/onUserProximity</a></td><td>スマートデバイスの近接センサーのユーザ検知を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-proximity-onuserproximity">DELETE /gotapi/proximity/onUserProximity</a></td><td>スマートデバイスの近接センサーのユーザ検知を通知するイベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-proximity-ondeviceproximity">GET /gotapi/proximity/onDeviceProximity</a>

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="2">proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>近接距離</b><br>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">min</td><td>integer</td><td>No</td><td><b>近接距離最小値</b><br>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">max</td><td>integer</td><td>No</td><td><b>近接距離最大値</b><br>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">threshold</td><td>integer</td><td>No</td><td><b>閾値</b><br>cm単位の距離の閾値。</td></tr>
        <tr><td></td><td colspan="1">range</td><td>string</td><td>No</td><td><b>距離識別子</b><br>距離を示す文字列。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-proximity-ondeviceproximity">PUT /gotapi/proximity/onDeviceProximity</a>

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td><b>アトリビュート名</b><br></td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td><b>サービスID</b><br></td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td><b>インターフェース名</b><br></td></tr>
        <tr><td colspan="2">proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>近接距離</b><br>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">min</td><td>integer</td><td>No</td><td><b>近接距離最小値</b><br>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">max</td><td>integer</td><td>No</td><td><b>近接距離最大値</b><br>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">threshold</td><td>integer</td><td>No</td><td><b>閾値</b><br>cm単位の距離の閾値。</td></tr>
        <tr><td></td><td colspan="1">range</td><td>string</td><td>No</td><td><b>距離識別子</b><br>距離を示す文字列。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td><b>プロファイル名</b><br></td></tr>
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

## <a name="delete--gotapi-proximity-ondeviceproximity">DELETE /gotapi/proximity/onDeviceProximity</a>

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td><b>アトリビュート名</b><br></td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td><b>サービスID</b><br></td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td><b>インターフェース名</b><br></td></tr>
        <tr><td colspan="2">proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>近接距離</b><br>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">min</td><td>integer</td><td>No</td><td><b>近接距離最小値</b><br>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">max</td><td>integer</td><td>No</td><td><b>近接距離最大値</b><br>cm単位の距離。</td></tr>
        <tr><td></td><td colspan="1">threshold</td><td>integer</td><td>No</td><td><b>閾値</b><br>cm単位の距離の閾値。</td></tr>
        <tr><td></td><td colspan="1">range</td><td>string</td><td>No</td><td><b>距離識別子</b><br>距離を示す文字列。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td><b>プロファイル名</b><br></td></tr>
    </tbody>
</table>

## <a name="get--gotapi-proximity-onuserproximity">GET /gotapi/proximity/onUserProximity</a>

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="2">proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">near</td><td>boolean</td><td>Yes</td><td><b>近接の有無</b><br>ユーザがデバイスに近接しているかどうか。<br>true: 近接している<br>false: 近接していない</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-proximity-onuserproximity">PUT /gotapi/proximity/onUserProximity</a>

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td><b>アトリビュート名</b><br></td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td><b>サービスID</b><br></td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td><b>インターフェース名</b><br></td></tr>
        <tr><td colspan="2">proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">near</td><td>boolean</td><td>Yes</td><td><b>近接の有無</b><br>ユーザがデバイスに近接しているかどうか。<br>true: 近接している<br>false: 近接していない</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td><b>プロファイル名</b><br></td></tr>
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

## <a name="delete--gotapi-proximity-onuserproximity">DELETE /gotapi/proximity/onUserProximity</a>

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td><b>アトリビュート名</b><br></td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td><b>サービスID</b><br></td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td><b>インターフェース名</b><br></td></tr>
        <tr><td colspan="2">proximity</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">near</td><td>boolean</td><td>Yes</td><td><b>近接の有無</b><br>ユーザがデバイスに近接しているかどうか。<br>true: 近接している<br>false: 近接していない</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td><b>プロファイル名</b><br></td></tr>
    </tbody>
</table>
