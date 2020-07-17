## 概要
スマートデバイス上でのタッチイベントを通知するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapitouchondoubletap">GET /gotapi/touch/onDoubleTap</a></td><td>デバイスでダブルタップされたイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapitouchondoubletap">PUT /gotapi/touch/onDoubleTap</a></td><td>デバイスでダブルタップされたイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapitouchondoubletap">DELETE /gotapi/touch/onDoubleTap</a></td><td>デバイスでダブルタップされたイベントの受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapitouchontouch">GET /gotapi/touch/onTouch</a></td><td>デバイスでタッチ(touchstart,touchendされた後)されたイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapitouchontouch">PUT /gotapi/touch/onTouch</a></td><td>デバイスでタッチ(touchstart,touchendされた後)されたイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapitouchontouch">DELETE /gotapi/touch/onTouch</a></td><td>デバイスでタッチ(touchstart,touchendされた後)されたイベントの受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapitouchontouchcancel">GET /gotapi/touch/onTouchCancel</a></td><td>デバイスでタッチがキャンセルされたイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapitouchontouchcancel">PUT /gotapi/touch/onTouchCancel</a></td><td>デバイスでタッチがキャンセルされたイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapitouchontouchcancel">DELETE /gotapi/touch/onTouchCancel</a></td><td>デバイスでタッチがキャンセルされたイベントの受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapitouchontouchchange">GET /gotapi/touch/onTouchChange</a></td><td>デバイスでタッチされた座標と状態をイベントとして取得する。</td></tr>
        <tr><td><a href="#put-gotapitouchontouchchange">PUT /gotapi/touch/onTouchChange</a></td><td>デバイスでタッチされた座標と状態をイベントとしての受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapitouchontouchchange">DELETE /gotapi/touch/onTouchChange</a></td><td>デバイスでタッチされた座標と状態をイベントとしての受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapitouchontouchend">GET /gotapi/touch/onTouchEnd</a></td><td>デバイスでタッチが終了したイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapitouchontouchend">PUT /gotapi/touch/onTouchEnd</a></td><td>デバイスでタッチが終了したイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapitouchontouchend">DELETE /gotapi/touch/onTouchEnd</a></td><td>デバイスでタッチが終了したイベントの受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapitouchontouchmove">GET /gotapi/touch/onTouchMove</a></td><td>デバイスでタッチされ続けているイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapitouchontouchmove">PUT /gotapi/touch/onTouchMove</a></td><td>デバイスでタッチされ続けているイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapitouchontouchmove">DELETE /gotapi/touch/onTouchMove</a></td><td>デバイスでタッチされ続けているイベントの受信を停止する。</td></tr>
        <tr><td><a href="#get-gotapitouchontouchstart">GET /gotapi/touch/onTouchStart</a></td><td>デバイスでタッチが開始されたイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapitouchontouchstart">PUT /gotapi/touch/onTouchStart</a></td><td>デバイスでタッチが開始されたイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete-gotapitouchontouchstart">DELETE /gotapi/touch/onTouchStart</a></td><td>デバイスでタッチが開始されたイベントの受信を停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapitouchondoubletap">GET /gotapi/touch/onDoubleTap</a>

### 種別
one-shot

### 概要
デバイスでダブルタップされたイベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "touch" : {
    "touches" : [ {
      "x" : 192,
      "y" : 168,
      "id" : 0
    }, {
      "x" : 54,
      "y" : 200,
      "id" : 1
    } ]
  }
}</pre>

## <a id="put-gotapitouchondoubletap">PUT /gotapi/touch/onDoubleTap</a>

### 種別
event

### 概要
デバイスでダブルタップされたイベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "touch",
  "attribute" : "ondoubletap",
  "touch" : {
    "touches" : [ {
      "x" : 192,
      "y" : 168,
      "id" : 0
    }, {
      "x" : 54,
      "y" : 200,
      "id" : 1
    } ]
  }
}</pre>

## <a id="delete-gotapitouchondoubletap">DELETE /gotapi/touch/onDoubleTap</a>

### 種別
event

### 概要
デバイスでダブルタップされたイベントの受信を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapitouchontouch">GET /gotapi/touch/onTouch</a>

### 種別
one-shot

### 概要
デバイスでタッチ(touchstart,touchendされた後)されたイベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "touch" : {
    "touches" : [ {
      "x" : 256,
      "y" : 128,
      "id" : 0
    }, {
      "x" : 64,
      "y" : 32,
      "id" : 1
    } ]
  }
}</pre>

## <a id="put-gotapitouchontouch">PUT /gotapi/touch/onTouch</a>

### 種別
event

### 概要
デバイスでタッチ(touchstart,touchendされた後)されたイベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "touch",
  "attribute" : "ontouch",
  "touch" : {
    "touches" : [ {
      "x" : 256,
      "y" : 128,
      "id" : 0
    }, {
      "x" : 64,
      "y" : 32,
      "id" : 1
    } ]
  }
}</pre>

## <a id="delete-gotapitouchontouch">DELETE /gotapi/touch/onTouch</a>

### 種別
event

### 概要
デバイスでタッチ(touchstart,touchendされた後)されたイベントの受信を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapitouchontouchcancel">GET /gotapi/touch/onTouchCancel</a>

### 種別
one-shot

### 概要
デバイスでタッチがキャンセルされたイベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "touch" : {
    "touches" : [ {
      "x" : 384,
      "y" : 192,
      "id" : 0
    }, {
      "x" : 512,
      "y" : 256,
      "id" : 1
    } ]
  }
}</pre>

## <a id="put-gotapitouchontouchcancel">PUT /gotapi/touch/onTouchCancel</a>

### 種別
event

### 概要
デバイスでタッチがキャンセルされたイベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "touch",
  "attribute" : "ontouchcancel",
  "touch" : {
    "touches" : [ {
      "x" : 384,
      "y" : 192,
      "id" : 0
    }, {
      "x" : 512,
      "y" : 256,
      "id" : 1
    } ]
  }
}</pre>

## <a id="delete-gotapitouchontouchcancel">DELETE /gotapi/touch/onTouchCancel</a>

### 種別
event

### 概要
デバイスでタッチがキャンセルされたイベントの受信を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapitouchontouchchange">GET /gotapi/touch/onTouchChange</a>

### 種別
one-shot

### 概要
デバイスでタッチされた座標と状態をイベントとして取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
        <tr><td colspan="2">タッチの状態</td><td>state</td><td>string</td><td>No</td><td>start:タッチを開始した。<br> end:タッチが終了した。<br> doubletap:ダブルタップが行われた。<br> move:タッチされ続けている。<br> cancel:タッチが中断された。<br></td></tr>
        <tr><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "touch" : {
    "touches" : [ {
      "x" : 192,
      "y" : 168,
      "id" : 0
    }, {
      "x" : 54,
      "y" : 200,
      "id" : 1
    } ]
  }
}</pre>

## <a id="put-gotapitouchontouchchange">PUT /gotapi/touch/onTouchChange</a>

### 種別
event

### 概要
デバイスでタッチされた座標と状態をイベントとしての受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="2">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="2">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">タッチの状態</td><td>state</td><td>string</td><td>No</td><td>start:タッチを開始した。<br> end:タッチが終了した。<br> doubletap:ダブルタップが行われた。<br> move:タッチされ続けている。<br> cancel:タッチが中断された。<br></td></tr>
        <tr><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "touch",
  "attribute" : "ondoubletap",
  "touch" : {
    "touches" : [ {
      "x" : 192,
      "y" : 168,
      "id" : 0
    }, {
      "x" : 54,
      "y" : 200,
      "id" : 1
    } ]
  }
}</pre>

## <a id="delete-gotapitouchontouchchange">DELETE /gotapi/touch/onTouchChange</a>

### 種別
event

### 概要
デバイスでタッチされた座標と状態をイベントとしての受信を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapitouchontouchend">GET /gotapi/touch/onTouchEnd</a>

### 種別
one-shot

### 概要
デバイスでタッチが終了したイベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "touch" : {
    "touches" : [ {
      "x" : 384,
      "y" : 512,
      "id" : 0
    }, {
      "x" : 512,
      "y" : 768,
      "id" : 1
    } ]
  }
}</pre>

## <a id="put-gotapitouchontouchend">PUT /gotapi/touch/onTouchEnd</a>

### 種別
event

### 概要
デバイスでタッチが終了したイベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "touch",
  "attribute" : "ontouchend",
  "touch" : {
    "touches" : [ {
      "x" : 384,
      "y" : 512,
      "id" : 0
    }, {
      "x" : 512,
      "y" : 768,
      "id" : 1
    } ]
  }
}</pre>

## <a id="delete-gotapitouchontouchend">DELETE /gotapi/touch/onTouchEnd</a>

### 種別
event

### 概要
デバイスでタッチが終了したイベントの受信を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapitouchontouchmove">GET /gotapi/touch/onTouchMove</a>

### 種別
one-shot

### 概要
デバイスでタッチされ続けているイベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "touch" : {
    "touches" : [ {
      "x" : 16,
      "y" : 32,
      "id" : 0
    }, {
      "x" : 32,
      "y" : 64,
      "id" : 1
    } ]
  }
}</pre>

## <a id="put-gotapitouchontouchmove">PUT /gotapi/touch/onTouchMove</a>

### 種別
event

### 概要
デバイスでタッチされ続けているイベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "touch",
  "attribute" : "ontouchmove",
  "touch" : {
    "touches" : [ {
      "x" : 16,
      "y" : 32,
      "id" : 0
    }, {
      "x" : 32,
      "y" : 64,
      "id" : 1
    } ]
  }
}</pre>

## <a id="delete-gotapitouchontouchmove">DELETE /gotapi/touch/onTouchMove</a>

### 種別
event

### 概要
デバイスでタッチされ続けているイベントの受信を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapitouchontouchstart">GET /gotapi/touch/onTouchStart</a>

### 種別
one-shot

### 概要
デバイスでタッチが開始されたイベントを取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "touch" : {
    "touches" : [ {
      "x" : 64,
      "y" : 32,
      "id" : 0
    }, {
      "x" : 128,
      "y" : 256,
      "id" : 1
    } ]
  }
}</pre>

## <a id="put-gotapitouchontouchstart">PUT /gotapi/touch/onTouchStart</a>

### 種別
event

### 概要
デバイスでタッチが開始されたイベントの受信を開始する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
        <tr><td>interval</td><td>long</td><td>No</td><td>イベント受信間隔。単位：mSec</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

### イベント
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">タッチイベント</td><td>touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">タッチ情報の配列</td><td>touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">ID</td><td>id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x座標</td><td>x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y座標</td><td>y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "touch",
  "attribute" : "ontouchstart",
  "touch" : {
    "touches" : [ {
      "x" : 64,
      "y" : 32,
      "id" : 0
    }, {
      "x" : 128,
      "y" : 256,
      "id" : 1
    } ]
  }
}</pre>

## <a id="delete-gotapitouchontouchstart">DELETE /gotapi/touch/onTouchStart</a>

### 種別
event

### 概要
デバイスでタッチが開始されたイベントの受信を停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。</td></tr>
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
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
