## 概要
スマートデバイスの計測または管理している温度を提供するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapitemperature">GET /gotapi/temperature</a></td><td>スマートデバイスの温度設定値を取得する。</td></tr>
        <tr><td><a href="#put-gotapitemperature">PUT /gotapi/temperature</a></td><td>スマートデバイスの温度設定値を設定する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapitemperature">GET /gotapi/temperature</a>

### 種別
one-shot

### 概要
スマートデバイスの温度設定値を取得する。

typeはそれぞれ<br> 1:摂氏<br> 2:華氏<br> を表している。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>type</td><td>integer</td><td>No</td><td>1:摂氏<br> 2:華氏</td></tr>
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
        <tr><td colspan="1">温度</td><td>tempareture</td><td>float</td><td>Yes</td><td>温度の値。</td></tr>
        <tr><td colspan="1">単位</td><td>type</td><td>integer</td><td>Yes</td><td>1:摂氏<br> 2:華氏</td></tr>
        <tr><td colspan="1">温度のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td colspan="1">温度のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0,
  "temperature" : 25,
  "type" : 1,
  "timeStamp" : 1431856940275,
  "timeStampString" : "2015-05-17T10:02:20+09:00"
}</pre>

## <a id="put-gotapitemperature">PUT /gotapi/temperature</a>

### 種別
one-shot

### 概要
スマートデバイスの温度設定値を設定する。

typeはそれぞれ<br> 1:摂氏<br> 2:華氏<br> を表している。<br> temperatureに設定できる値は、摂氏の場合は0以上50以下, 華氏の場合は32以上122以下。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>temperature</td><td>integer</td><td>Yes</td><td>温度の値。</td></tr>
        <tr><td>type</td><td>integer</td><td>No</td><td>1:摂氏<br> 2:華氏</td></tr>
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
  "product" : "Example System",
  "version" : "1.0",
  "result" : 0
}</pre>
