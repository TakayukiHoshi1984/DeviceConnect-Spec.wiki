## 概要
スマートデバイスが持つエアーコンディショナー機器を操作する機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiairconditioner">GET /gotapi/airConditioner</a></td><td>スマートデバイスの電源状態を取得する。</td></tr>
        <tr><td><a href="#put-gotapiairconditioner">PUT /gotapi/airConditioner</a></td><td>スマートデバイスの電源を点ける。</td></tr>
        <tr><td><a href="#delete-gotapiairconditioner">DELETE /gotapi/airConditioner</a></td><td>スマートデバイスの電源を消す。</td></tr>
        <tr><td><a href="#get-gotapiairconditionerairflow">GET /gotapi/airConditioner/airFlow</a></td><td>スマートデバイスの風量設定値を取得する。</td></tr>
        <tr><td><a href="#put-gotapiairconditionerairflow">PUT /gotapi/airConditioner/airFlow</a></td><td>スマートデバイスの風量設定値を設定する。</td></tr>
        <tr><td><a href="#get-gotapiairconditionerenlproperty">GET /gotapi/airConditioner/enlProperty</a></td><td>スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの 設定内容を取得する（必須プロパティのみ）。</td></tr>
        <tr><td><a href="#put-gotapiairconditionerenlproperty">PUT /gotapi/airConditioner/enlProperty</a></td><td>スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに 設定を行う（必須プロパティのみ）。</td></tr>
        <tr><td><a href="#get-gotapiairconditionermodesetting">GET /gotapi/airConditioner/modeSetting</a></td><td>スマートデバイスの運転モード設定を取得する。</td></tr>
        <tr><td><a href="#put-gotapiairconditionermodesetting">PUT /gotapi/airConditioner/modeSetting</a></td><td>スマートデバイスの運転モード設定を設定する。</td></tr>
        <tr><td><a href="#get-gotapiairconditionerpowersaving">GET /gotapi/airConditioner/powerSaving</a></td><td>スマートデバイスの節電動作設定を取得する。</td></tr>
        <tr><td><a href="#put-gotapiairconditionerpowersaving">PUT /gotapi/airConditioner/powerSaving</a></td><td>スマートデバイスの節電動作設定を設定する。</td></tr>
        <tr><td><a href="#get-gotapiairconditionerroomtemperature">GET /gotapi/airConditioner/roomTemperature</a></td><td>スマートデバイスの室温計測値を取得する。</td></tr>
        <tr><td><a href="#get-gotapiairconditionertargettemperature">GET /gotapi/airConditioner/targetTemperature</a></td><td>スマートデバイスの温度設定値を取得する。</td></tr>
        <tr><td><a href="#put-gotapiairconditionertargettemperature">PUT /gotapi/airConditioner/targetTemperature</a></td><td>スマートデバイスの温度設定値を設定する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiairconditioner">GET /gotapi/airConditioner</a>

### 種別
one-shot

### 概要
スマートデバイスの電源状態を取得する。

スマートデバイスの電源がONかOFFであるかを返す。状態を取得できない場合はUNKNOWNを返す。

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
        <tr><td colspan="1">電源状態</td><td>powerstatus</td><td>string</td><td>Yes</td><td>ON:電源オン<br> OFF:電源オフ<br> UNKNOWN:不明</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "powerstatus" : "OFF"
}</pre>

## <a id="put-gotapiairconditioner">PUT /gotapi/airConditioner</a>

### 種別
one-shot

### 概要
スマートデバイスの電源を点ける。

スマートデバイスの電源をONにする。取得に失敗した場合はエラーを返す。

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

## <a id="delete-gotapiairconditioner">DELETE /gotapi/airConditioner</a>

### 種別
one-shot

### 概要
スマートデバイスの電源を消す。

スマートデバイスの電源をOFFにした結果を返す。取得に失敗した場合はエラーを返す。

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

## <a id="get-gotapiairconditionerairflow">GET /gotapi/airConditioner/airFlow</a>

### 種別
one-shot

### 概要
スマートデバイスの風量設定値を取得する。

スマートデバイスの風量設定値を取得する。失敗した場合はエラーを返す。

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
        <tr><td colspan="1">風量設定値</td><td>airflow</td><td>float</td><td>Yes</td><td>0.0〜1.0</td></tr>
        <tr><td colspan="1">風量自動モード設定</td><td>airflowauto</td><td>boolean</td><td>No</td><td>true:自動モード有効<br> false:自動モード無効<br> ※(注1)風量自動モード設定をtrue設定した時のみ省略可。<br> ※(注2) 省略時及びfalse設定時は、「風量設定値」が反映される。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "airflowauto" : "true",
  "airflow" : "0.0"
}</pre>

## <a id="put-gotapiairconditionerairflow">PUT /gotapi/airConditioner/airFlow</a>

### 種別
one-shot

### 概要
スマートデバイスの風量設定値を設定する。

スマートデバイスの風量設定値を設定する。失敗した場合はエラーを返す。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>airflow</td><td>float</td><td>No</td><td>風量設定値。<br> 0.0〜1.0</td></tr>
        <tr><td>airflowauto</td><td>boolean</td><td>No</td><td>風量自動モード設定。<br>
true : 自動モード有効<br>
false : 自動モード無効</td></tr>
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

## <a id="get-gotapiairconditionerenlproperty">GET /gotapi/airConditioner/enlProperty</a>

### 種別
one-shot

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの 設定内容を取得する（必須プロパティのみ）。

※enlproperty:ECHONET Lite Propertyのこと。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>epc</td><td>array(string)</td><td>Yes</td><td>取得プロパティのEPC。<br> 取得するプロパティのEPCをカンマ区切りで列挙。10進または16進(0xXX)の値</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">EPCのリスト</td><td>properties</td><td>array(object)</td><td>Yes</td><td>指定されたEPCの配列。</td></tr>
        <tr><td></td><td colspan="1">EPC</td><td>epc</td><td>string</td><td>Yes</td><td>ECHONET Property Code</td></tr>
        <tr><td></td><td colspan="1">設定値</td><td>value</td><td>string</td><td>Yes</td><td>ECHONET Property Codeの設定値。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "properties" : [ {
    "epc" : "OperationStatus",
    "value" : "49"
  }, {
    "epc" : "InstallationLocation",
    "value" : "0"
  } ]
}</pre>

## <a id="put-gotapiairconditionerenlproperty">PUT /gotapi/airConditioner/enlProperty</a>

### 種別
one-shot

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに 設定を行う（必須プロパティのみ）。

※enlproperty:ECHONET Lite Propertyのこと。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>epc</td><td>string</td><td>Yes</td><td>EPC。<br> ECHONET Property Code</td></tr>
        <tr><td>value</td><td>string</td><td>Yes</td><td>EPCの設定値。</td></tr>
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
  "version" : "1.0.0",
  "epc" : "OperationStatus",
  "value" : "49"
}</pre>

## <a id="get-gotapiairconditionermodesetting">GET /gotapi/airConditioner/modeSetting</a>

### 種別
one-shot

### 概要
スマートデバイスの運転モード設定を取得する。

スマートデバイスの運転モード設定を取得する。失敗した場合はエラーを返す。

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
        <tr><td colspan="1">運転モード設定</td><td>modesetting</td><td>string</td><td>Yes</td><td>Automatic:自動<br> Cooling:冷房<br> Heating:暖房<br> Dehumidification:除湿<br> AirCirculator:送風<br> Other:その他</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "modesetting" : "Automatic"
}</pre>

## <a id="put-gotapiairconditionermodesetting">PUT /gotapi/airConditioner/modeSetting</a>

### 種別
one-shot

### 概要
スマートデバイスの運転モード設定を設定する。

スマートデバイスの運転モード設定を設定する。失敗した場合はエラーを返す。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>modesetting</td><td>string</td><td>Yes</td><td>運転モード設定。<br> Automatic:自動<br> Cooling:冷房<br> Heating:暖房<br> Dehumidification:除湿<br> AirCirculator:送風<br> Other:その他</td></tr>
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

## <a id="get-gotapiairconditionerpowersaving">GET /gotapi/airConditioner/powerSaving</a>

### 種別
one-shot

### 概要
スマートデバイスの節電動作設定を取得する。

スマートデバイスの節電動作設定を取得する。取得に失敗した場合はエラーを返す。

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
        <tr><td colspan="1">節電動作設定</td><td>powersaving</td><td>string</td><td>Yes</td><td>PowerSaving：節電動作中<br> Normal：通常動作中<br> Unknown：不明</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "powersaving" : "Normal"
}</pre>

## <a id="put-gotapiairconditionerpowersaving">PUT /gotapi/airConditioner/powerSaving</a>

### 種別
one-shot

### 概要
スマートデバイスの節電動作設定を設定する。

スマートデバイスの節電動作設定を設定する。失敗した場合はエラーを返す。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>powersaving</td><td>string</td><td>Yes</td><td>節電動作設定。<br> PowerSaving：節電動作中<br> Normal：通常動作中<br> Unknown：不明</td></tr>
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

## <a id="get-gotapiairconditionerroomtemperature">GET /gotapi/airConditioner/roomTemperature</a>

### 種別
one-shot

### 概要
スマートデバイスの室温計測値を取得する。

スマートデバイスの室温計測値を取得する。失敗した場合はエラーを返す。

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
        <tr><td colspan="1">室内温度計測値</td><td>roomtemperature</td><td>integer</td><td>Yes</td><td>-127〜125 (℃)</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "roomtemperature" : "25"
}</pre>

## <a id="get-gotapiairconditionertargettemperature">GET /gotapi/airConditioner/targetTemperature</a>

### 種別
one-shot

### 概要
スマートデバイスの温度設定値を取得する。

スマートデバイスの温度設定値を取得する。失敗した場合はエラーを返す。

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
        <tr><td colspan="1">温度設定値</td><td>temperature</td><td>integer</td><td>Yes</td><td>0〜50 (℃)</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "temperature" : "20"
}</pre>

## <a id="put-gotapiairconditionertargettemperature">PUT /gotapi/airConditioner/targetTemperature</a>

### 種別
one-shot

### 概要
スマートデバイスの温度設定値を設定する。

スマートデバイスの温度設定値を設定する。失敗した場合はエラーを返す。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>temperature</td><td>integer</td><td>Yes</td><td>温度設定値。<br> 0〜50 (℃)</td></tr>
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
