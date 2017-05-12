## 概要
スマートデバイス上でのタッチイベントを通知するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-touch-ondoubletap">GET /gotapi/touch/onDoubleTap</a></td><td>デバイスでダブルタップされたイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-touch-ondoubletap">PUT /gotapi/touch/onDoubleTap</a></td><td>デバイスでダブルタップされたイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-touch-ondoubletap">DELETE /gotapi/touch/onDoubleTap</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-touch-ontouch">GET /gotapi/touch/onTouch</a></td><td>デバイスでタッチ(touchstart,touchendされた後)されたイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-touch-ontouch">PUT /gotapi/touch/onTouch</a></td><td>デバイスでタッチ(touchstart,touchendされた後)されたイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-touch-ontouch">DELETE /gotapi/touch/onTouch</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-touch-ontouchcancel">GET /gotapi/touch/onTouchCancel</a></td><td>デバイスでタッチがキャンセルされたイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-touch-ontouchcancel">PUT /gotapi/touch/onTouchCancel</a></td><td>デバイスでタッチがキャンセルされたイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-touch-ontouchcancel">DELETE /gotapi/touch/onTouchCancel</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-touch-ontouchend">GET /gotapi/touch/onTouchEnd</a></td><td>デバイスでタッチが終了したイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-touch-ontouchend">PUT /gotapi/touch/onTouchEnd</a></td><td>デバイスでタッチが終了したイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-touch-ontouchend">DELETE /gotapi/touch/onTouchEnd</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-touch-ontouchmove">GET /gotapi/touch/onTouchMove</a></td><td>デバイスでタッチされ続けているイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-touch-ontouchmove">PUT /gotapi/touch/onTouchMove</a></td><td>デバイスでタッチされ続けているイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-touch-ontouchmove">DELETE /gotapi/touch/onTouchMove</a></td><td>当該イベントの通知を停止する。</td></tr>
        <tr><td><a href="#get--gotapi-touch-ontouchstart">GET /gotapi/touch/onTouchStart</a></td><td>デバイスでタッチが開始されたイベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-touch-ontouchstart">PUT /gotapi/touch/onTouchStart</a></td><td>デバイスでタッチが開始されたイベントの受信を開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-touch-ontouchstart">DELETE /gotapi/touch/onTouchStart</a></td><td>当該イベントの通知を停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-touch-ondoubletap">GET /gotapi/touch/onDoubleTap</a>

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-touch-ondoubletap">PUT /gotapi/touch/onDoubleTap</a>

### 種別
event

### 概要
デバイスでダブルタップされたイベントの受信を開始する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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

## <a name="delete--gotapi-touch-ondoubletap">DELETE /gotapi/touch/onDoubleTap</a>

### 種別
event

### 概要
当該イベントの通知を停止する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="get--gotapi-touch-ontouch">GET /gotapi/touch/onTouch</a>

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-touch-ontouch">PUT /gotapi/touch/onTouch</a>

### 種別
event

### 概要
デバイスでタッチ(touchstart,touchendされた後)されたイベントの受信を開始する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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

## <a name="delete--gotapi-touch-ontouch">DELETE /gotapi/touch/onTouch</a>

### 種別
event

### 概要
当該イベントの通知を停止する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="get--gotapi-touch-ontouchcancel">GET /gotapi/touch/onTouchCancel</a>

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-touch-ontouchcancel">PUT /gotapi/touch/onTouchCancel</a>

### 種別
event

### 概要
デバイスでタッチがキャンセルされたイベントの受信を開始する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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

## <a name="delete--gotapi-touch-ontouchcancel">DELETE /gotapi/touch/onTouchCancel</a>

### 種別
event

### 概要
当該イベントの通知を停止する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="get--gotapi-touch-ontouchend">GET /gotapi/touch/onTouchEnd</a>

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-touch-ontouchend">PUT /gotapi/touch/onTouchEnd</a>

### 種別
event

### 概要
デバイスでタッチが終了したイベントの受信を開始する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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

## <a name="delete--gotapi-touch-ontouchend">DELETE /gotapi/touch/onTouchEnd</a>

### 種別
event

### 概要
当該イベントの通知を停止する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="get--gotapi-touch-ontouchmove">GET /gotapi/touch/onTouchMove</a>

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-touch-ontouchmove">PUT /gotapi/touch/onTouchMove</a>

### 種別
event

### 概要
デバイスでタッチされ続けているイベントの受信を開始する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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

## <a name="delete--gotapi-touch-ontouchmove">DELETE /gotapi/touch/onTouchMove</a>

### 種別
event

### 概要
当該イベントの通知を停止する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a name="get--gotapi-touch-ontouchstart">GET /gotapi/touch/onTouchStart</a>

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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

## <a name="put--gotapi-touch-ontouchstart">PUT /gotapi/touch/onTouchStart</a>

### 種別
event

### 概要
デバイスでタッチが開始されたイベントの受信を開始する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">touch</td><td>object</td><td>Yes</td><td>イベントの内容を保持するオブジェクト。</td></tr>
        <tr><td></td><td colspan="2">touches</td><td>array(object)</td><td>Yes</td><td>各タッチに関する情報の配列。</td></tr>
        <tr><td></td><td></td><td colspan="1">id</td><td>integer</td><td>Yes</td><td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td></tr>
        <tr><td></td><td></td><td colspan="1">x</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたx座標。</td></tr>
        <tr><td></td><td></td><td colspan="1">y</td><td>integer</td><td>Yes</td><td>デバイスが持つ空間の左上を原点としたy座標。</td></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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

## <a name="delete--gotapi-touch-ontouchstart">DELETE /gotapi/touch/onTouchStart</a>

### 種別
event

### 概要
当該イベントの通知を停止する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
