## 概要
DeviceConnectシステム情報を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#systemGet">GET /gotapi/system</a></td><td>DeviceConnectシステム情報を提供するAPI。</td></tr>
        <tr><td><a href="#systemDeviceWakeupPut">PUT /gotapi/system/device/wakeup</a></td><td>デバイスプラグインの機能を有効にする。</td></tr>
        <tr><td><a href="#systemEventsDelete">DELETE /gotapi/system/events</a></td><td>リクエスト送信元のオリジンに紐づくイベントを一挙に解除する。</td></tr>
        <tr><td><a href="#systemKeywordPut">PUT /gotapi/system/keyword</a></td><td>DeviceConnectシステムに対し、ユーザーが登録したキーワードの表示要求をする。</td></tr>
    </tbody>
</table>


## <a name="systemGet">GET /gotapi/system</a>

### 種別
one-shot

### 概要
DeviceConnectシステム情報を提供するAPI。

DeviceConnectシステムのバージョンやサポートするAPI一覧、インストールされているプラグイン一覧などのアプリケーション情報を取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">supports</td><td>array(string)</td><td>Yes</td><td><b>プロファイル一覧</b><br>Device Connect Managerのサポートするプロファイル名の配列。</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">plugins</td><td>array(object)</td><td>Yes</td><td><b>プラグイン一覧</b><br>DeviceConnectシステムにインストールされているプラグインについての情報の配列。</td></tr>
        <tr><td></td><td colspan="1">id</td><td>string</td><td>Yes</td><td><b>ID</b><br>DeviceConnectシステム上でプラグインを識別するためのID。</td></tr>
        <tr><td></td><td colspan="1">name</td><td>string</td><td>Yes</td><td><b>名前</b><br>プラグインの名前。</td></tr>
        <tr><td></td><td colspan="1">version</td><td>string</td><td>Yes</td><td><b>バージョン</b><br>プラグインのバージョン名。</td></tr>
        <tr><td></td><td colspan="1">supports</td><td>array(string)</td><td>Yes</td><td><b>プロファイル一覧</b><br>プラグインのサポートするプロファイル名の配列。</td></tr>
        <tr><td></td><td colspan="1">packageName</td><td>string</td><td>No</td><td><b>パッケージ名</b><br>DeviceConnectシステムの実行環境(例:Android)でプラグインを識別するための名前。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

## <a name="systemDeviceWakeupPut">PUT /gotapi/system/device/wakeup</a>

### 種別
one-shot

### 概要
デバイスプラグインの機能を有効にする。

プラグインによっては、設定画面が起動してデバイスとの接続を行う。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>pluginId</td><td>string</td><td>Yes</td><td></td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

## <a name="systemEventsDelete">DELETE /gotapi/system/events</a>

### 種別
one-shot

### 概要
リクエスト送信元のオリジンに紐づくイベントを一挙に解除する。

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
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

## <a name="systemKeywordPut">PUT /gotapi/system/keyword</a>

### 種別
one-shot

### 概要
DeviceConnectシステムに対し、ユーザーが登録したキーワードの表示要求をする。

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
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>
