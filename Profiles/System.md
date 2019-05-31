## 概要
DeviceConnectシステム情報を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapisystem">GET /gotapi/system</a></td><td>DeviceConnectシステム情報を提供するAPI。</td></tr>
        <tr><td><a href="#put-gotapisystemdevicewakeup">PUT /gotapi/system/device/wakeup</a></td><td>デバイスプラグインの機能を有効にする。</td></tr>
        <tr><td><a href="#delete-gotapisystemevents">DELETE /gotapi/system/events</a></td><td>リクエスト送信元のOriginに紐づくイベントを一挙に解除する。</td></tr>
        <tr><td><a href="#put-gotapisystemkeyword">PUT /gotapi/system/keyword</a></td><td>DeviceConnectシステムに対し、ユーザーが登録したキーワードの表示リクエストをする。</td></tr>
    </tbody>
</table>


## <a id="get-gotapisystem">GET /gotapi/system</a>

### 種別
one-shot

### 概要
DeviceConnectシステム情報を提供するAPI。

DeviceConnectシステムのバージョンやサポートするAPI一覧、 インストールされているプラグイン一覧などのアプリケーション情報を取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">プロファイル一覧</td><td>supports</td><td>array(string)</td><td>Yes</td><td>Device Connect Managerのサポートするプロファイル名の配列。</td></tr>
        <tr><td colspan="2">プラグイン一覧</td><td>plugins</td><td>array(object)</td><td>Yes</td><td>DeviceConnectシステムにインストールされているプラグインについての情報の配列。</td></tr>
        <tr><td></td><td colspan="1">ID</td><td>id</td><td>string</td><td>Yes</td><td>DeviceConnectシステム上でプラグインを識別するためのID。</td></tr>
        <tr><td></td><td colspan="1">名前</td><td>name</td><td>string</td><td>Yes</td><td>プラグインの名前。</td></tr>
        <tr><td></td><td colspan="1">バージョン</td><td>version</td><td>string</td><td>Yes</td><td>プラグインのバージョン名。</td></tr>
        <tr><td></td><td colspan="1">プロファイル一覧</td><td>supports</td><td>array(string)</td><td>Yes</td><td>プラグインのサポートするプロファイル名の配列。</td></tr>
        <tr><td></td><td colspan="1">パッケージ名</td><td>packageName</td><td>string</td><td>No</td><td>DeviceConnectシステムの実行環境 (例:Android)でプラグインを識別するための名前。</td></tr>
    </tbody>
</table>

## <a id="put-gotapisystemdevicewakeup">PUT /gotapi/system/device/wakeup</a>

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

## <a id="delete-gotapisystemevents">DELETE /gotapi/system/events</a>

### 種別
one-shot

### 概要
リクエスト送信元のOriginに紐づくイベントを一挙に解除する。

デバイスプラグインの仕様によっては対応していない場合もある。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

## <a id="put-gotapisystemkeyword">PUT /gotapi/system/keyword</a>

### 種別
one-shot

### 概要
DeviceConnectシステムに対し、ユーザーが登録したキーワードの表示リクエストをする。

デフォルト値はDeviceConnectシステム側で設定しておくものとする。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>
