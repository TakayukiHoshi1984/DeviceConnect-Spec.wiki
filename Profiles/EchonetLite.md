## 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を操作する。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-echonetlite-property">GET /gotapi/echonetLite/property</a></td><td>スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を取得する。</td></tr>
        <tr><td><a href="#put--gotapi-echonetlite-property">PUT /gotapi/echonetLite/property</a></td><td>スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-echonetlite-property">GET /gotapi/echonetLite/property</a>

### 種別
one-shot

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を取得する。

EPC:ECHONET Property Code

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>epc</td><td>array(string)</td><td>Yes</td><td>取得プロパティのEPC。取得するプロパティのEPCをカンマ区切りで列挙。10進または16進(0xXX)の値</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="2">properties</td><td>array(object)</td><td>Yes</td><td><b>EPCのリスト</b><br>指定されたEPCの配列。</td></tr>
        <tr><td></td><td colspan="1">epc</td><td>string</td><td>Yes</td><td><b>ECHONET Property Code</b><br>ECHONET Property Code</td></tr>
        <tr><td></td><td colspan="1">value</td><td>string</td><td>Yes</td><td><b>ECHONET Property Codeの設定値。</b><br>ECHONET Property Codeの設定値。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "properties" : [ {
    "epc" : "OperationStatus",
    "value" : "49"
  }, {
    "epc" : "InstallationLocation",
    "value" : "0"
  } ]
}</pre>

## <a name="put--gotapi-echonetlite-property">PUT /gotapi/echonetLite/property</a>

### 種別
one-shot

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>epc</td><td>string</td><td>Yes</td><td>EPC。<br>ECHONET Property Code</td></tr>
        <tr><td>value</td><td>string</td><td>Yes</td><td>EPCの設定値。</td></tr>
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
  "version" : "1.0.0",
  "epc" : "OperationStatus",
  "value" : "49"
}</pre>
