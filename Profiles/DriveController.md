## 概要
スマートデバイスの駆動処理を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#post-gotapidrivecontrollermove">POST /gotapi/driveController/move</a></td><td>スマートデバイスを指定された方向に移動開始する。</td></tr>
        <tr><td><a href="#put-gotapidrivecontrollerrotate">PUT /gotapi/driveController/rotate</a></td><td>スマートデバイスを指定された向きに回転を行う。</td></tr>
        <tr><td><a href="#delete-gotapidrivecontrollerstop">DELETE /gotapi/driveController/stop</a></td><td>スマートデバイスに移動停止リクエストを送る。</td></tr>
    </tbody>
</table>


## <a id="post-gotapidrivecontrollermove">POST /gotapi/driveController/move</a>

### 種別
one-shot

### 概要
スマートデバイスを指定された方向に移動開始する。

デバイスが動作する方向のキャリブレーションなどに関しては、 デバイスの仕様により変わってくる。 speedが指定されていない場合は移動を行わないこと。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>angle</td><td>float</td><td>Yes</td><td>角度。デバイスの方向 (degree)<br> 0~360</td></tr>
        <tr><td>speed</td><td>float</td><td>Yes</td><td>速度。デバイスの動く速度<br> 0.0~1.0</td></tr>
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
  "version" : "1.0.0"
}</pre>

## <a id="put-gotapidrivecontrollerrotate">PUT /gotapi/driveController/rotate</a>

### 種別
one-shot

### 概要
スマートデバイスを指定された向きに回転を行う。

デバイスが動作する角度のキャリブレーションなどに関しては、 デバイスの仕様により変わってくる。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>angle</td><td>float</td><td>Yes</td><td>角度。デバイスの方向 (degree)<br> 0~360</td></tr>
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
  "version" : "1.0.0"
}</pre>

## <a id="delete-gotapidrivecontrollerstop">DELETE /gotapi/driveController/stop</a>

### 種別
one-shot

### 概要
スマートデバイスに移動停止リクエストを送る。

すでにスマートデバイスが移動停止している場合に、 移動停止リクエストが送られた場合は、エラーを返すことが望ましい。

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
  "version" : "1.0.0"
}</pre>
