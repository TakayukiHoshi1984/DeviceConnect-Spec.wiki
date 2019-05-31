## 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティ の設定内容を操作する。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiechonetliteproperty">GET /gotapi/echonetLite/property</a></td><td>スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティ の設定内容を取得する。</td></tr>
        <tr><td><a href="#put-gotapiechonetliteproperty">PUT /gotapi/echonetLite/property</a></td><td>スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティ に設定を行う。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiechonetliteproperty">GET /gotapi/echonetLite/property</a>

### 種別
one-shot

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティ の設定内容を取得する。

EPC:ECHONET Property Code

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>epc</td><td>array(string)</td><td>Yes</td><td>取得プロパティのEPC。<br> 取得するプロパティのEPCをカンマ区切りで列挙。 10進または16進(0xXX)の値</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">EPCのリスト</td><td>properties</td><td>array(object)</td><td>Yes</td><td>指定されたEPCの配列。</td></tr>
        <tr><td></td><td colspan="1">EPC</td><td>epc</td><td>string</td><td>Yes</td><td>ECHONET Property Code</td></tr>
        <tr><td></td><td colspan="1">設定値</td><td>value</td><td>string</td><td>Yes</td><td>ECHONET Property Codeの設定値。</td></tr>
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

## <a id="put-gotapiechonetliteproperty">PUT /gotapi/echonetLite/property</a>

### 種別
one-shot

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティ に設定を行う。

EPC:ECHONET Property Code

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
