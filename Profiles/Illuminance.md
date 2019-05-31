## 概要
スマートデバイスが計測した照度を取得する機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiilluminance">GET /gotapi/illuminance</a></td><td>スマートデバイスの照度を取得する機能を提供する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiilluminance">GET /gotapi/illuminance</a>

### 種別
one-shot

### 概要
スマートデバイスの照度を取得する機能を提供する。

照度の値はデバイスプラグイン側で0.0〜1.0の範囲に正規化して返すこと。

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
        <tr><td colspan="1">照度</td><td>illuminance</td><td>float</td><td>Yes</td><td>照度センサーが検知した照度。単位はルクス(lx)。</td></tr>
        <tr><td colspan="1">照度のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td colspan="1">照度のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "illuminance" : 240,
  "timeStamp" : 1431856940275,
  "timeStampString" : "2015-05-17T10:02:20+09:00"
}</pre>
