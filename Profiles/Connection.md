## 概要
スマートデバイスとのネットワーク接続情報を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-connection-ble">GET /gotapi/connection/ble</a></td><td>スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。</td></tr>
        <tr><td><a href="#put--gotapi-connection-ble">PUT /gotapi/connection/ble</a></td><td>スマートデバイスのBLE機能有効状態を有効に設定する。</td></tr>
        <tr><td><a href="#delete--gotapi-connection-ble">DELETE /gotapi/connection/ble</a></td><td>スマートデバイスのBLE機能有効状態を無効に設定する。</td></tr>
        <tr><td><a href="#get--gotapi-connection-bluetooth">GET /gotapi/connection/bluetooth</a></td><td>スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。</td></tr>
        <tr><td><a href="#put--gotapi-connection-bluetooth">PUT /gotapi/connection/bluetooth</a></td><td>スマートデバイスのBluetooth機能有効状態を有効に設定する。</td></tr>
        <tr><td><a href="#delete--gotapi-connection-bluetooth">DELETE /gotapi/connection/bluetooth</a></td><td>スマートデバイスのBluetooth機能有効状態を無効に設定する。</td></tr>
        <tr><td><a href="#put--gotapi-connection-bluetooth-discoverable">PUT /gotapi/connection/bluetooth/discoverable</a></td><td>スマートデバイスのBluetooth検索可能状態を有効に設定する。</td></tr>
        <tr><td><a href="#delete--gotapi-connection-bluetooth-discoverable">DELETE /gotapi/connection/bluetooth/discoverable</a></td><td>スマートデバイスのBluetooth検索可能状態を無効に設定する。</td></tr>
        <tr><td><a href="#get--gotapi-connection-nfc">GET /gotapi/connection/nfc</a></td><td>スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。</td></tr>
        <tr><td><a href="#put--gotapi-connection-nfc">PUT /gotapi/connection/nfc</a></td><td>スマートデバイスのNFC機能有効状態を有効に設定する。</td></tr>
        <tr><td><a href="#delete--gotapi-connection-nfc">DELETE /gotapi/connection/nfc</a></td><td>スマートデバイスのNFC機能有効状態を無効に設定する。</td></tr>
        <tr><td><a href="#get--gotapi-connection-onblechange">GET /gotapi/connection/onBleChange</a></td><td>スマートデバイスのBLE機能有効状態(ON/OFF)の変化を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-connection-onblechange">PUT /gotapi/connection/onBleChange</a></td><td>スマートデバイスのBLE機能有効状態(ON/OFF)の変化を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-connection-onblechange">DELETE /gotapi/connection/onBleChange</a></td><td>スマートデバイスのBLE機能有効状態(ON/OFF)の変化を通知するイベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-connection-onbluetoothchange">GET /gotapi/connection/onBluetoothChange</a></td><td>スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-connection-onbluetoothchange">PUT /gotapi/connection/onBluetoothChange</a></td><td>スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-connection-onbluetoothchange">DELETE /gotapi/connection/onBluetoothChange</a></td><td>スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-connection-onnfcchange">GET /gotapi/connection/onNfcChange</a></td><td>スマートデバイスのNFC機能有効状態(ON/OFF)の変化を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-connection-onnfcchange">PUT /gotapi/connection/onNfcChange</a></td><td>スマートデバイスのNFC機能有効状態(ON/OFF)の変化を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-connection-onnfcchange">DELETE /gotapi/connection/onNfcChange</a></td><td>スマートデバイスのNFC機能有効状態(ON/OFF)の変化を通知するイベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-connection-onwifichange">GET /gotapi/connection/onWifiChange</a></td><td>スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-connection-onwifichange">PUT /gotapi/connection/onWifiChange</a></td><td>スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-connection-onwifichange">DELETE /gotapi/connection/onWifiChange</a></td><td>スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-connection-wifi">GET /gotapi/connection/wifi</a></td><td>スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。</td></tr>
        <tr><td><a href="#put--gotapi-connection-wifi">PUT /gotapi/connection/wifi</a></td><td>スマートデバイスのWIFI機能有効状態を有効に設定する。</td></tr>
        <tr><td><a href="#delete--gotapi-connection-wifi">DELETE /gotapi/connection/wifi</a></td><td>スマートデバイスのWIFI機能有効状態を無効に設定する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-connection-ble">GET /gotapi/connection/ble</a>

### 種別
one-shot

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。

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
        <tr><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>BLE有効状態</b><br>BLE機能有効状態。<br>ON : true<br>OFF : false</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "enable" : true
}</pre>

## <a name="put--gotapi-connection-ble">PUT /gotapi/connection/ble</a>

### 種別
one-shot

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。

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

## <a name="delete--gotapi-connection-ble">DELETE /gotapi/connection/ble</a>

### 種別
one-shot

### 概要
スマートデバイスのBLE機能有効状態を無効に設定する。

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

## <a name="get--gotapi-connection-bluetooth">GET /gotapi/connection/bluetooth</a>

### 種別
one-shot

### 概要
スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。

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
        <tr><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>Bluetooth機能有効状態</b><br>Bluetooth機能有効状態。<br>ON : true<br>OFF : false</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "enable" : true
}</pre>

## <a name="put--gotapi-connection-bluetooth">PUT /gotapi/connection/bluetooth</a>

### 種別
one-shot

### 概要
スマートデバイスのBluetooth機能有効状態を有効に設定する。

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

## <a name="delete--gotapi-connection-bluetooth">DELETE /gotapi/connection/bluetooth</a>

### 種別
one-shot

### 概要
スマートデバイスのBluetooth機能有効状態を無効に設定する。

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

## <a name="put--gotapi-connection-bluetooth-discoverable">PUT /gotapi/connection/bluetooth/discoverable</a>

### 種別
one-shot

### 概要
スマートデバイスのBluetooth検索可能状態を有効に設定する。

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

## <a name="delete--gotapi-connection-bluetooth-discoverable">DELETE /gotapi/connection/bluetooth/discoverable</a>

### 種別
one-shot

### 概要
スマートデバイスのBluetooth検索可能状態を無効に設定する。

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

## <a name="get--gotapi-connection-nfc">GET /gotapi/connection/nfc</a>

### 種別
one-shot

### 概要
スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。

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
        <tr><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>NFC機能有効状態</b><br>NFC機能有効状態。<br>ON : true<br>OFF : false</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "enable" : true
}</pre>

## <a name="put--gotapi-connection-nfc">PUT /gotapi/connection/nfc</a>

### 種別
one-shot

### 概要
スマートデバイスのNFC機能有効状態を有効に設定する。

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

## <a name="delete--gotapi-connection-nfc">DELETE /gotapi/connection/nfc</a>

### 種別
one-shot

### 概要
スマートデバイスのNFC機能有効状態を無効に設定する。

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

## <a name="get--gotapi-connection-onblechange">GET /gotapi/connection/onBleChange</a>

### 種別
one-shot

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)の変化を通知するイベントを取得する。

BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="2">connectStatus</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>BLE機能有効状態</b><br>BLE機能有効状態<br>ON: true<br>OFF: false</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "connectStatus" : {
    "enable" : true
  }
}</pre>

## <a name="put--gotapi-connection-onblechange">PUT /gotapi/connection/onBleChange</a>

### 種別
event

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)の変化を通知するイベントを開始する。

BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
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

### イベント
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">connectStatus</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>BLE機能有効状態</b><br>BLE機能有効状態<br>ON: true<br>OFF: false</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "connect",
  "attribute" : "onblechange",
  "connectStatus" : {
    "enable" : true
  }
}</pre>

## <a name="delete--gotapi-connection-onblechange">DELETE /gotapi/connection/onBleChange</a>

### 種別
event

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)の変化を通知するイベントを停止する。

BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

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

## <a name="get--gotapi-connection-onbluetoothchange">GET /gotapi/connection/onBluetoothChange</a>

### 種別
one-shot

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを取得する。

Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="2">connectStatus</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>Bluetooth機能有効状態</b><br>Bluetooth機能有効状態<br>ON: true<br>OFF: false</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "connectStatus" : {
    "enable" : true
  }
}</pre>

## <a name="put--gotapi-connection-onbluetoothchange">PUT /gotapi/connection/onBluetoothChange</a>

### 種別
event

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを開始する。

Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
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

### イベント
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">connectStatus</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>Bluetooth機能有効状態</b><br>Bluetooth機能有効状態<br>ON: true<br>OFF: false</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "connect",
  "attribute" : "onbluetoothchange",
  "connectStatus" : {
    "enable" : true
  }
}</pre>

## <a name="delete--gotapi-connection-onbluetoothchange">DELETE /gotapi/connection/onBluetoothChange</a>

### 種別
event

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを停止する。

Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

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

## <a name="get--gotapi-connection-onnfcchange">GET /gotapi/connection/onNfcChange</a>

### 種別
one-shot

### 概要
スマートデバイスのNFC機能有効状態(ON/OFF)の変化を通知するイベントを取得する。

NFC機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="2">connectStatus</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>NFC機能有効状態</b><br>NFC機能有効状態<br>ON: true<br>OFF: false</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "connectStatus" : {
    "enable" : true
  }
}</pre>

## <a name="put--gotapi-connection-onnfcchange">PUT /gotapi/connection/onNfcChange</a>

### 種別
event

### 概要
スマートデバイスのNFC機能有効状態(ON/OFF)の変化を通知するイベントを開始する。

NFC機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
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

### イベント
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">connectStatus</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>NFC機能有効状態</b><br>NFC機能有効状態<br>ON: true<br>OFF: false</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "connect",
  "attribute" : "onnfcchange",
  "connectStatus" : {
    "enable" : true
  }
}</pre>

## <a name="delete--gotapi-connection-onnfcchange">DELETE /gotapi/connection/onNfcChange</a>

### 種別
event

### 概要
スマートデバイスのNFC機能有効状態(ON/OFF)の変化を通知するイベントを停止する。

NFC機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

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

## <a name="get--gotapi-connection-onwifichange">GET /gotapi/connection/onWifiChange</a>

### 種別
one-shot

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを取得する。

WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td><b>処理結果</b><br>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムの名前</b><br></td></tr>
        <tr><td colspan="2">connectStatus</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>WIFI機能有効状態</b><br>WIFI機能有効状態<br>ON: true<br>OFF: false</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td><b>DeviceConnectシステムのバージョン名</b><br></td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "connectStatus" : {
    "enable" : true
  }
}</pre>

## <a name="put--gotapi-connection-onwifichange">PUT /gotapi/connection/onWifiChange</a>

### 種別
event

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを開始する。

WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>デバイスプラグインがイベントを送信する間隔。</td></tr>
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

### イベント
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">connectStatus</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>WIFI機能有効状態</b><br>WIFI機能有効状態<br>ON: true<br>OFF: false</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "connect",
  "attribute" : "onwifichange",
  "connectStatus" : {
    "enable" : true
  }
}</pre>

## <a name="delete--gotapi-connection-onwifichange">DELETE /gotapi/connection/onWifiChange</a>

### 種別
event

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化を通知するイベントを停止する。

WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。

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

## <a name="get--gotapi-connection-wifi">GET /gotapi/connection/wifi</a>

### 種別
one-shot

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。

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
        <tr><td colspan="1">enable</td><td>boolean</td><td>Yes</td><td><b>WIFI機能有効状態</b><br>WIFI機能有効状態。<br>ON : true<br>OFF : false</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td><b>レスポンスに対する署名</b><br>アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "enable" : true
}</pre>

## <a name="put--gotapi-connection-wifi">PUT /gotapi/connection/wifi</a>

### 種別
one-shot

### 概要
スマートデバイスのWIFI機能有効状態を有効に設定する。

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

## <a name="delete--gotapi-connection-wifi">DELETE /gotapi/connection/wifi</a>

### 種別
one-shot

### 概要
スマートデバイスのWIFI機能有効状態を無効に設定する。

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
