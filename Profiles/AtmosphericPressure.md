## 概要
気圧の値を取得する機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-atmosphericpressure">GET /gotapi/atmosphericPressure</a></td><td>スマートデバイスの気圧情報を取得する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-atmosphericpressure">GET /gotapi/atmosphericPressure</a>

### 種別
one-shot

### 概要
スマートデバイスの気圧情報を取得する。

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
        <tr><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>気圧のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">timeStampString</td><td>string</td><td>Yes</td><td><b>気圧のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">atmosphericPressure</td><td>float</td><td>Yes</td><td><b>気圧</b><br>気圧<br>単位: ヘクトパスカル(hPa)</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "atmosphericPressure" : 1016.12,
  "timeStamp" : 1431856940275,
  "timeStampString" : "20150517100220.000-0000"
}</pre>
