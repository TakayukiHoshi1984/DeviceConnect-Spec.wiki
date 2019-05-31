## 概要
DeviceConnectシステム上のサービス検索機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiservicediscovery">GET /gotapi/serviceDiscovery</a></td><td>DeviceConnectサービスの検索を行う。</td></tr>
        <tr><td><a href="#put-gotapiservicediscoveryonservicechange">PUT /gotapi/serviceDiscovery/onServiceChange</a></td><td>DeviceConnectサービス一覧の変更通知を受領する。</td></tr>
        <tr><td><a href="#delete-gotapiservicediscoveryonservicechange">DELETE /gotapi/serviceDiscovery/onServiceChange</a></td><td>DeviceConnectサービス一覧の変更通知イベントを停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiservicediscovery">GET /gotapi/serviceDiscovery</a>

### 種別
one-shot

### 概要
DeviceConnectサービスの検索を行う。

DeviceConnectサービス検索機能を提供するAPI。<br> 取得できる情報としては、サービスID、サービス名、ネットワーク種別、 利用可能状態やデバイス固有のコンフィグ情報がある。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">サービス一覧</td><td>services</td><td>array(object)</td><td>Yes</td><td>DeviceConnectサービスの配列。</td></tr>
        <tr><td></td><td colspan="1">サービスID</td><td>id</td><td>string</td><td>Yes</td><td>サービスを識別するためのID。</td></tr>
        <tr><td></td><td colspan="1">サービス名</td><td>name</td><td>string</td><td>Yes</td><td>サービスの名前。</td></tr>
        <tr><td></td><td colspan="1">ネットワーク種別</td><td>type</td><td>string</td><td>No</td><td>ホストデバイスと接続するためのネットワークの種別。</td></tr>
        <tr><td></td><td colspan="1">利用可能状態</td><td>online</td><td>boolean</td><td>Yes</td><td>サービスが利用可能であるかどうかを示すフラグ。</td></tr>
        <tr><td></td><td colspan="1">コンフィグ</td><td>config</td><td>string</td><td>No</td><td>サービス固有の設定がある場合には、ここに文字列として格納される。</td></tr>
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

## <a id="put-gotapiservicediscoveryonservicechange">PUT /gotapi/serviceDiscovery/onServiceChange</a>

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
        <tr><td colspan="3">オブジェクト</td><td>networkService</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">サービス一覧</td><td>services</td><td>array(object)</td><td>Yes</td><td>DeviceConnectサービスの配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">サービスID</td><td>id</td><td>string</td><td>Yes</td><td>サービスを識別するためのID。</td></tr>
        <tr><td></td><td></td><td colspan="1">サービス名</td><td>name</td><td>string</td><td>Yes</td><td>サービスの名前。</td></tr>
        <tr><td></td><td></td><td colspan="1">ネットワーク種別</td><td>type</td><td>string</td><td>No</td><td>ホストデバイスと接続するためのネットワークの種別。</td></tr>
        <tr><td></td><td></td><td colspan="1">利用可能状態</td><td>online</td><td>boolean</td><td>Yes</td><td>サービスが利用可能であるかどうかを示すフラグ。</td></tr>
        <tr><td></td><td></td><td colspan="1">コンフィグ</td><td>config</td><td>string</td><td>No</td><td>サービス固有の設定がある場合には、ここに文字列として格納される。</td></tr>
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

## <a id="delete-gotapiservicediscoveryonservicechange">DELETE /gotapi/serviceDiscovery/onServiceChange</a>

### 種別
event

### 概要
DeviceConnectサービス一覧の変更通知イベントを停止する。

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
