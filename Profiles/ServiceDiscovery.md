## 概要
DeviceConnectシステム上のサービス検索機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#serviceDiscoveryGet">GET /gotapi/serviceDiscovery</a></td><td>DeviceConnectサービスの検索を行う。</td></tr>
        <tr><td><a href="#serviceDiscoveryOnServiceChangePut">PUT /gotapi/serviceDiscovery/onServiceChange</a></td><td>DeviceConnectサービス一覧の変更通知を受領する。</td></tr>
        <tr><td><a href="#serviceDiscoveryOnServiceChangeDelete">DELETE /gotapi/serviceDiscovery/onServiceChange</a></td><td>DeviceConnectサービス一覧の変更通知の受領を停止する。</td></tr>
    </tbody>
</table>


## <a name="serviceDiscoveryGet">GET /gotapi/serviceDiscovery</a>

### 種別
one-shot

### 概要
DeviceConnectサービスの検索を行う。

DeviceConnectサービス検索機能を提供するAPI。 取得できる情報としては、サービスID、サービス名、ネットワーク種別、利用可能状態やデバイス固有のコンフィグ情報がある。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">services</td><td>array(object)</td><td>Yes</td><td><b>サービス一覧</b><br>DeviceConnectサービスの配列。</td></tr>
        <tr><td></td><td colspan="1">id</td><td>string</td><td>Yes</td><td><b>サービスID</b><br>サービスを識別するためのID。</td></tr>
        <tr><td></td><td colspan="1">name</td><td>string</td><td>Yes</td><td><b>サービス名</b><br>サービスの名前。</td></tr>
        <tr><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>ネットワーク種別</b><br>ホストデバイスと接続するためのネットワークの種別。</td></tr>
        <tr><td></td><td colspan="1">online</td><td>boolean</td><td>Yes</td><td><b>利用可能状態</b><br>サービスが利用可能であるかどうかを示すフラグ。</td></tr>
        <tr><td></td><td colspan="1">config</td><td>string</td><td>No</td><td><b>コンフィグ</b><br>サービス固有の設定がある場合には、ここに文字列として格納される。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "services" : [ {
    "id" : "example-service-id",
    "name" : "Example Service",
    "online" : true
  } ]
}</pre>

## <a name="serviceDiscoveryOnServiceChangePut">PUT /gotapi/serviceDiscovery/onServiceChange</a>

### 種別
event

### 概要
DeviceConnectサービス一覧の変更通知を受領する。

DeviceConnectサービスの追加・削除・利用可能状態変更を通知するためのイベント。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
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
        <tr><td colspan="3">networkService</td><td>object</td><td>Yes</td><td><b>オブジェクト</b><br>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">services</td><td>array(object)</td><td>Yes</td><td><b>サービス一覧</b><br>DeviceConnectサービスの配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>string</td><td>Yes</td><td><b>サービスID</b><br>サービスを識別するためのID。</td></tr>
        <tr><td></td><td></td><td colspan="1">name</td><td>string</td><td>Yes</td><td><b>サービス名</b><br>サービスの名前。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>ネットワーク種別</b><br>ホストデバイスと接続するためのネットワークの種別。</td></tr>
        <tr><td></td><td></td><td colspan="1">online</td><td>boolean</td><td>Yes</td><td><b>利用可能状態</b><br>サービスが利用可能であるかどうかを示すフラグ。</td></tr>
        <tr><td></td><td></td><td colspan="1">config</td><td>string</td><td>No</td><td><b>コンフィグ</b><br>サービス固有の設定がある場合には、ここに文字列として格納される。</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "profile" : "serviceDiscovery",
  "attribute" : "onServiceChange",
  "networkService" : {
    "services" : [ {
      "id" : "example-service-id",
      "name" : "Example Service",
      "online" : true
    } ]
  }
}</pre>

## <a name="serviceDiscoveryOnServiceChangeDelete">DELETE /gotapi/serviceDiscovery/onServiceChange</a>

### 種別
event

### 概要
DeviceConnectサービス一覧の変更通知の受領を停止する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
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
