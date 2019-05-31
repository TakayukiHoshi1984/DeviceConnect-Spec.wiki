## 概要
DeviceConnectシステム上の特定のサービスに関する情報を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiserviceinformation">GET /gotapi/serviceInformation</a></td><td>DeviceConnectシステム上の特定のサービスに関する情報を提供するAPI。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiserviceinformation">GET /gotapi/serviceInformation</a>

### 種別
one-shot

### 概要
DeviceConnectシステム上の特定のサービスに関する情報を提供するAPI。

サポートするプロファイル一覧、ネットワークへの接続状態を取得する。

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
        <tr><td colspan="2">オブジェクト</td><td>connect</td><td>object</td><td>Yes</td><td>ネットワークの接続状態</td></tr>
        <tr><td></td><td colspan="1">Wi-Fi接続フラグ</td><td>wifi</td><td>boolean</td><td>No</td><td>Wi-Fiの接続を提供しない場合は省略。</td></tr>
        <tr><td></td><td colspan="1">Bluetooth接続フラグ</td><td>bluetooth</td><td>boolean</td><td>No</td><td>Bluetoothの接続を提供しない場合は省略。</td></tr>
        <tr><td></td><td colspan="1">BLE接続フラグ</td><td>ble</td><td>boolean</td><td>No</td><td>BLEの接続を提供しない場合は省略。</td></tr>
        <tr><td></td><td colspan="1">NFC接続フラグ</td><td>NFC</td><td>boolean</td><td>No</td><td>NFCの接続を提供しない場合は省略。</td></tr>
        <tr><td colspan="2">プロファイル一覧</td><td>supports</td><td>array(string)</td><td>Yes</td><td>サポートしているプロファイル名の配列。</td></tr>
        <tr><td colspan="2">各プロファイルのDeviceConnectAPI仕様定義</td><td>supportApis</td><td>object</td><td>No</td><td>指定されたサービスのサポートするプロファイル名をキーとして、 そのプロファイルのAPIを定義するSwagger 2.0ドキュメントを提供する。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "connect" : {
    "ble" : true
  },
  "supports" : [ "example" ],
  "supportApis" : {
    "example" : {
      "swagger" : "2.0",
      "basePath" : "/gotapi/example",
      "info" : {
        "title" : "Example Profile",
        "version" : "1.0",
        "description" : "Example description"
      },
      "paths" : {
        "/message" : {
          "post" : {
            "x-type" : "one-shot",
            "summary" : "Post a message.",
            "parameters" : [ {
              "name" : "serviceId",
              "in" : "query",
              "required" : true,
              "type" : "string"
            }, {
              "name" : "message",
              "in" : "query",
              "required" : true,
              "type" : "string"
            } ],
            "responses" : {
              "200" : {
                "description" : "ServiceInformation Response"
              }
            }
          }
        }
      }
    }
  }
}</pre>
