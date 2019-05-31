## 概要
スマートデバイスが保持する赤外線などの信号の送受信機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiremotecontroller">GET /gotapi/remoteController</a></td><td>スマートデバイスが保持する赤外線などの信号を取得する。</td></tr>
        <tr><td><a href="#post-gotapiremotecontroller">POST /gotapi/remoteController</a></td><td>スマートデバイスに対して赤外線などの信号送信リクエストを送る。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiremotecontroller">GET /gotapi/remoteController</a>

### 種別
one-shot

### 概要
スマートデバイスが保持する赤外線などの信号を取得する。

赤外線信号の仕様などについてはデバイスに依存する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">メッセージ(赤外線など）</td><td>message</td><td>string</td><td>Yes</td><td>赤外線などの信号。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "message" : "{data[18031,8755,1190,1190,1190,3341,1190,3341,1190,3341,1190,1190, 1190,3341,1190,3341,1190,3341,1190,3341,1190,3341,1190,3341,1190, 1190,1190,1190,1190,1190,1190,1190,1190,3341,1190,3341,1190,1190, 1190,3341,1190,1190,1190,1190,1190,1190,1190,1190,1190,1190,1190, 1190,1190,1190,1190,1190,1190,3341,1190,3341,1190,3341,1190,3341, 1190,3341,1190,65535,0,9379,18031,4400,1190]}"
}</pre>

## <a id="post-gotapiremotecontroller">POST /gotapi/remoteController</a>

### 種別
one-shot

### 概要
スマートデバイスに対して赤外線などの信号送信リクエストを送る。

赤外線信号の仕様などについてはデバイスに依存する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>message</td><td>string</td><td>Yes</td><td>メッセージ(赤外線など)。赤外線などの信号。</td></tr>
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
