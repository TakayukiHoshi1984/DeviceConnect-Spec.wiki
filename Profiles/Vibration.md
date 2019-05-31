## 概要
バイブレーション操作機能を提供するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#put-gotapivibrationvibrate">PUT /gotapi/vibration/vibrate</a></td><td>スマートデバイスに対してバイブレーションリクエストを送る。</td></tr>
        <tr><td><a href="#delete-gotapivibrationvibrate">DELETE /gotapi/vibration/vibrate</a></td><td>スマートデバイスに対してバイブレーション停止リクエストを送る。</td></tr>
    </tbody>
</table>


## <a id="put-gotapivibrationvibrate">PUT /gotapi/vibration/vibrate</a>

### 種別
one-shot

### 概要
スマートデバイスに対してバイブレーションリクエストを送る。

バイブレーションの鳴動パターンは、できるだけDeviceConnectの仕様にあわせるようにする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象デバイス</td></tr>
        <tr><td>pattern</td><td>array(long)</td><td>No</td><td>バイブレーションのパターン。<br> カンマ区切りで、震える、止まるを繰り返しバイブレーションする。<br> カンマ区切りされていない場合は、そのms分バイブレーションする。<br> 省略された場合は、デバイス毎のMax値分バイブレーションする。<br> デバイス毎にMax値が設定されていない場合は、500ms分バイブレーションする。<br> 例)<br> 100, 100, 100, 100</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="delete-gotapivibrationvibrate">DELETE /gotapi/vibration/vibrate</a>

### 種別
one-shot

### 概要
スマートデバイスに対してバイブレーション停止リクエストを送る。

バイブレーションの鳴動パターンは、できるだけDeviceConnectの仕様にあわせるようにする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象デバイス</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
