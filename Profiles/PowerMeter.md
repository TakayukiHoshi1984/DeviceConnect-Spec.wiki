## 概要
スマートデバイスが計測した電力を取得する機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-powermeter">GET /gotapi/powerMeter</a></td><td>スマートデバイスの電源状態を取得する。</td></tr>
        <tr><td><a href="#put--gotapi-powermeter">PUT /gotapi/powerMeter</a></td><td>スマートデバイスの電源を付ける。</td></tr>
        <tr><td><a href="#delete--gotapi-powermeter">DELETE /gotapi/powerMeter</a></td><td>スマートデバイスの電源を消す。</td></tr>
        <tr><td><a href="#get--gotapi-powermeter-instantaneouspower">GET /gotapi/powerMeter/instantaneousPower</a></td><td>スマートデバイスが計測した瞬間電力量を取得する。</td></tr>
        <tr><td><a href="#get--gotapi-powermeter-integratedpower">GET /gotapi/powerMeter/integratedPower</a></td><td>スマートデバイスが計測した積算電力量を取得する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-powermeter">GET /gotapi/powerMeter</a>

### 種別
one-shot

### 概要
スマートデバイスの電源状態を取得する。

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
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">powerstate</td><td>string</td><td>Yes</td><td><b>電源状態</b><br>電源状態を示す文字列。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "powerstate" : "OFF"
}</pre>

## <a name="put--gotapi-powermeter">PUT /gotapi/powerMeter</a>

### 種別
one-shot

### 概要
スマートデバイスの電源を付ける。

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
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="delete--gotapi-powermeter">DELETE /gotapi/powerMeter</a>

### 種別
one-shot

### 概要
スマートデバイスの電源を消す。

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
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="get--gotapi-powermeter-instantaneouspower">GET /gotapi/powerMeter/instantaneousPower</a>

### 種別
one-shot

### 概要
スマートデバイスが計測した瞬間電力量を取得する。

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
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">instantaneouspowervalue</td><td>float</td><td>Yes</td><td><b>瞬間電力量</b><br>瞬間電力量を表す実数。単位はW。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "instantaneouspowervalue" : 38.4
}</pre>

## <a name="get--gotapi-powermeter-integratedpower">GET /gotapi/powerMeter/integratedPower</a>

### 種別
one-shot

### 概要
スマートデバイスが計測した積算電力量を取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>date</td><td>dateTime</td><td>No</td><td>取得日付。RFC 3339 例: 2014-01-01T00:00:00+0900</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="1">integratedpowervalue</td><td>array(float)</td><td>Yes</td><td><b>積算電力量</b><br>サイズが24のnumberの配列。各値は積算電力量を表す実数。単位はWh。時間順に格納されているため、最初の要素は24時間前のもの。<br><br>例: リクエストで date=2015-08-24T15:14:00+0900 を指定した場合、0から23までの各インデックスに対応する時間帯は下記のとおり。<br>0 : 2015-08-23T15:00 ~ 15:59<br> :<br>23 :2015-08-24T14:00 ~ 14:59</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "integratedpowervalue" : [ 0, 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536, 131072, 262144, 524288, 1048576, 2097152, 4194304 ]
}</pre>
