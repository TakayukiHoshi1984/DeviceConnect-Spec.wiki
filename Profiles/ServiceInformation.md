## 概要
DeviceConnectシステム上の特定のサービスに関する情報を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#serviceInformationGet">GET /gotapi/serviceInformation</a></td><td>DeviceConnectシステム上の特定のサービスに関する情報を提供するAPI。</td></tr>
    </tbody>
</table>


## <a name="serviceInformationGet">GET /gotapi/serviceInformation</a>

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">supportApis</td><td>object</td><td>No</td><td><b>各プロファイルのDeviceConnectAPI仕様定義</b><br>指定されたサービスのサポートするプロファイル名をキーとして、そのプロファイルのAPIを定義するSwagger 2.0ドキュメントを提供する。</td></tr>
        <tr><td colspan="2">supports</td><td>array(string)</td><td>Yes</td><td><b>プロファイル一覧</b><br>サポートしているプロファイル名の配列。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">connect</td><td>object</td><td>Yes</td><td><b>オブジェクト</b><br>ネットワークの接続状態</td></tr>
        <tr><td></td><td colspan="1">wifi</td><td>boolean</td><td>No</td><td><b>Wi-Fiの接続フラグ。</b><br>Wi-Fiの接続を提供しない場合は省略。</td></tr>
        <tr><td></td><td colspan="1">bluetooth</td><td>boolean</td><td>No</td><td><b>Bluetoothの接続フラグ。</b><br>Bluetoothの接続を提供しない場合は省略。</td></tr>
        <tr><td></td><td colspan="1">ble</td><td>boolean</td><td>No</td><td><b>BLEの接続フラグ。</b><br>BLEの接続を提供しない場合は省略。</td></tr>
        <tr><td></td><td colspan="1">NFC</td><td>boolean</td><td>No</td><td><b>NFCの接続フラグ。</b><br>NFCの接続を提供しない場合は省略。</td></tr>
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
        "description" : ""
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
                "description" : ""
              }
            }
          }
        }
      }
    }
  }
}</pre>
