## 概要
スマートデバイスのライト機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapilight">GET /gotapi/light</a></td><td>ライトを識別するIDなどを取得するAPI。</td></tr>
        <tr><td><a href="#post-gotapilight">POST /gotapi/light</a></td><td>ライトを点灯するAPI。</td></tr>
        <tr><td><a href="#put-gotapilight">PUT /gotapi/light</a></td><td>ライトのステータスを変更するAPI。</td></tr>
        <tr><td><a href="#delete-gotapilight">DELETE /gotapi/light</a></td><td>ライトを消灯するAPI。</td></tr>
    </tbody>
</table>


## <a id="get-gotapilight">GET /gotapi/light</a>

### 種別
one-shot

### 概要
ライトを識別するIDなどを取得するAPI。

スマートデバイスが認識しているライトデバイスの一覧を取得する。 取得できる情報には、ライトの識別子、ライトの名前と状態を持つ。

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
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">ライト一覧</td><td>lights</td><td>array(object)</td><td>Yes</td><td>ライト一覧を格納する配列。</td></tr>
        <tr><td></td><td colspan="1">ライトID</td><td>lightId</td><td>string</td><td>Yes</td><td>ライトを識別するID。</td></tr>
        <tr><td></td><td colspan="1">ライト名</td><td>name</td><td>string</td><td>Yes</td><td>ライト名。</td></tr>
        <tr><td></td><td colspan="1">ライトの点灯状態</td><td>on</td><td>boolean</td><td>Yes</td><td>ライトの点灯状態を示す。<br> 点灯 : true <br> 消灯 : false</td></tr>
        <tr><td></td><td colspan="1">コンフィグ</td><td>config</td><td>string</td><td>Yes</td><td>ライトに設定がある場合には、ここに文字列としてデータが格納されている。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "lights" : [ {
    "config" : "Bridge-1",
    "on" : false,
    "name" : "Example Light 1",
    "lightId" : "0"
  }, {
    "config" : "Bridge-1",
    "on" : true,
    "name" : "Example Light 2",
    "lightId" : "1"
  } ]
}</pre>

## <a id="post-gotapilight">POST /gotapi/light</a>

### 種別
one-shot

### 概要
ライトを点灯するAPI。

点灯するライトは、GET/serviceDiscoveryあるいはGET/lightで取得したもの。 lightIdが省略された場合は、GET/lightで一番最初に見つかるライトを点灯する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>lightId</td><td>string</td><td>No</td><td>ライトID。操作の対象となるライト。<br> 省略された場合、デフォルトのライトが選択される。</td></tr>
        <tr><td>brightness</td><td>float</td><td>No</td><td>ライトの明るさ。ライトの明るさを0.0-1.0で表す。</td></tr>
        <tr><td>color</td><td>string</td><td>No</td><td>ライトの色。RGB形式の16進数で指定。</td></tr>
        <tr><td>flashing</td><td>array(long)</td><td>No</td><td>ライトの点滅間隔。<br> 点滅間隔をカンマ区切りのmsecで点灯、消灯を繰り返し指定できる。<br> このパラメータを指定しなかった場合は、 常時点灯。</td></tr>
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

## <a id="put-gotapilight">PUT /gotapi/light</a>

### 種別
one-shot

### 概要
ライトのステータスを変更するAPI。

ライトの色、明るさ及び、名前の変更ができる。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>lightId</td><td>string</td><td>No</td><td>ライトID。操作の対象となるライト。<br> 省略された場合、デフォルトのライトが選択される。</td></tr>
        <tr><td>name</td><td>string</td><td>Yes</td><td>ライト名。</td></tr>
        <tr><td>brightness</td><td>float</td><td>No</td><td>ライトの明るさ。ライトの明るさを0.0-1.0で表す。</td></tr>
        <tr><td>color</td><td>string</td><td>No</td><td>ライトの色。RGB形式の16進数で指定。</td></tr>
        <tr><td>flashing</td><td>array(long)</td><td>No</td><td>ライトの点滅間隔。<br> 点滅間隔をカンマ区切りのmsecで点灯、消灯を繰り返し指定できる。<br> このパラメータを指定しなかった場合は、 常時点灯。</td></tr>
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

## <a id="delete-gotapilight">DELETE /gotapi/light</a>

### 種別
one-shot

### 概要
ライトを消灯するAPI。

消灯するライトは、GET/serviceDiscoveryあるいはGET/lightで取得したもの。 lightIdが省略された場合は、GET/lightで一番最初に見つかるライトを消灯する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>lightId</td><td>string</td><td>No</td><td>ライトID。操作の対象となるライト。<br> 省略された場合、デフォルトのライトが選択される。</td></tr>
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
