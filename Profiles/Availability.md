## 概要
ホストデバイス上でDevice Connect Managerが起動しているかどうかを確認する機能を提供する。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiavailability">GET /gotapi/availability</a></td><td>Device Connect Managerが起動しているかどうかを確認する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiavailability">GET /gotapi/availability</a>

### 種別
one-shot

### 概要
Device Connect Managerが起動しているかどうかを確認する。

Managerの設定によっては、Managerの名前を取得することができる。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">Managerの名前</td><td>name</td><td>string</td><td>No</td><td>Managerの設定画面の「Managerの名前を表示」をONにすることで追加される。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "name" : "Manager-xxxx"
}</pre>
