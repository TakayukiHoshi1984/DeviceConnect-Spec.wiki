## 概要
ホストデバイス上でDevice Connect Managerが起動しているかどうかを確認する機能を提供する。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-availability">GET /gotapi/availability</a></td><td>Device Connect Managerが起動しているかどうかを確認する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-availability">GET /gotapi/availability</a>

### 種別
one-shot

### 概要
Device Connect Managerが起動しているかどうかを確認する。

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
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">name</td><td>string</td><td>No</td><td><b>Managerの名前</b><br>Managerの設定画面の「Managerの名前を表示」をONにすることで追加される。</td></tr>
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
  "name" : "Manager-xxxx"
}</pre>
