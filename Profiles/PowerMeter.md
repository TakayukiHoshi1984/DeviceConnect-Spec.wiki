## 概要
スマートデバイスが計測した電力を取得する機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapipowermeter">GET /gotapi/powerMeter</a></td><td>スマートデバイスの電源状態を取得する。</td></tr>
        <tr><td><a href="#put-gotapipowermeter">PUT /gotapi/powerMeter</a></td><td>スマートデバイスの電源をONにする。</td></tr>
        <tr><td><a href="#delete-gotapipowermeter">DELETE /gotapi/powerMeter</a></td><td>スマートデバイスの電源を消す。</td></tr>
        <tr><td><a href="#get-gotapipowermeterinstantaneouscurrent">GET /gotapi/powerMeter/instantaneousCurrent</a></td><td>スマートデバイスが計測した瞬時電流量を取得する。</td></tr>
        <tr><td><a href="#get-gotapipowermeterinstantaneouspower">GET /gotapi/powerMeter/instantaneousPower</a></td><td>スマートデバイスが計測した瞬時電力量を取得する。</td></tr>
        <tr><td><a href="#get-gotapipowermeterintegratedpower">GET /gotapi/powerMeter/integratedPower</a></td><td>スマートデバイスが計測した積算電力量を取得する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapipowermeter">GET /gotapi/powerMeter</a>

### 種別
one-shot

### 概要
スマートデバイスの電源状態を取得する。

状態が不明の場合はUNKNOWNを返す。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">電源状態</td><td>powerstatus</td><td>string</td><td>Yes</td><td>電源状態を示す文字列。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "powerstatus" : "OFF"
}</pre>

## <a id="put-gotapipowermeter">PUT /gotapi/powerMeter</a>

### 種別
one-shot

### 概要
スマートデバイスの電源をONにする。

既にONの場合はエラーを返す。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="delete-gotapipowermeter">DELETE /gotapi/powerMeter</a>

### 種別
one-shot

### 概要
スマートデバイスの電源を消す。

既にOFFの場合はエラーを返す。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapipowermeterinstantaneouscurrent">GET /gotapi/powerMeter/instantaneousCurrent</a>

### 種別
one-shot

### 概要
スマートデバイスが計測した瞬時電流量を取得する。

スマートデバイス側の計測値が仕様に合わない場合、 可能な限りデバイスプラグイン側でDeviceConnectに合わせた正規化を行うこと。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。<br>取得対象スマートデバイス</td></tr>
        <tr><td>unit</td><td>string</td><td>No</td><td>瞬時電流量単位。瞬時電流量の単位を指定。<br> 例：<br> 'mA'<br> 'A'<br> 省略時は'A'</td></tr>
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
        <tr><td colspan="2">瞬時電流量</td><td>instantaneouscurrent</td><td>object</td><td>Yes</td><td>瞬時電流量を表す実数。単位はパラメータによる。</td></tr>
        <tr><td></td><td colspan="1">R相瞬時電流量</td><td>rphase</td><td>double</td><td>Yes</td><td>R相の瞬時電流量を表す実数。</td></tr>
        <tr><td></td><td colspan="1">T相瞬時電流量</td><td>tphase</td><td>double</td><td>No</td><td>T相の瞬時電流量を表す実数。単相の場合は省略。</td></tr>
        <tr><td></td><td colspan="1">瞬時電流量単位</td><td>unit</td><td>string</td><td>Yes</td><td>瞬時電流量の単位を表す。<br> 例：'mA' 'A'</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "instantaneouscurrent" : {
    "rphase" : 1234.5,
    "tphase" : -2345.6,
    "unit" : "mA"
  }
}</pre>

## <a id="get-gotapipowermeterinstantaneouspower">GET /gotapi/powerMeter/instantaneousPower</a>

### 種別
one-shot

### 概要
スマートデバイスが計測した瞬時電力量を取得する。

スマートデバイス側の計測値が仕様に合わない場合、 可能な限りデバイスプラグイン側でDeviceConnectに合わせた正規化を行うこと。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。<br> 取得対象スマートデバイス</td></tr>
        <tr><td>unit</td><td>string</td><td>No</td><td>瞬時電力量単位。瞬時電力量の単位を指定。<br> 例：<br> 'W'<br> 'kW'<br> 省略時は'W'</td></tr>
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
        <tr><td colspan="1">瞬時電力量</td><td>instantaneouspower</td><td>double</td><td>Yes</td><td>瞬時電力量を表す実数。単位はパラメータ設定による。</td></tr>
        <tr><td colspan="1">瞬時電力量単位</td><td>unit</td><td>string</td><td>Yes</td><td>瞬時電力量の単位を表す。<br> 例：'W' 'kW'</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "instantaneouspower" : 38.4,
  "unit" : "W"
}</pre>

## <a id="get-gotapipowermeterintegratedpower">GET /gotapi/powerMeter/integratedPower</a>

### 種別
one-shot

### 概要
スマートデバイスが計測した積算電力量を取得する。

指定した日時から過去24時間分の計測値を24または48分割して返す。<br> （1時間または30分ごとの値を返す。）

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。<br>取得対象スマートデバイス</td></tr>
        <tr><td>date</td><td>dateTime</td><td>No</td><td>取得日付。<br> RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」形式<br> 省略時はAPI実行日時が指定される</td></tr>
        <tr><td>unit</td><td>string</td><td>No</td><td>積算電力量単位。積算電力量の単位を指定。<br> 省略時は'Wh'</td></tr>
        <tr><td>count</td><td>integer</td><td>No</td><td>積算電力量コマ数。24時間分の積算電力量を指定数で返す。<br> 24: 24分割＝１時間単位（デフォルト）<br> 48: 48分割＝30分単位</td></tr>
        <tr><td>powerFlow</td><td>string</td><td>No</td><td>積算電力量方向指定。取得する積算電力量の方向を指定。<br> normal : 正方向<br> reverse : 逆方向<br> 省略時はnormal (正方向)</td></tr>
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
        <tr><td colspan="1">積算電力量</td><td>integratedpower</td><td>array(double)</td><td>Yes</td><td>24時間分の計測値を返す。<br> サイズが24または48のnumberの配列。各値は積算電力量を表す実数。<br> 単位はパラメーター設定による。 時間順に格納されているため、最初の要素は24時間前のもの。<br> <br> 例: リクエストで date=2015-08-24T15:14:00+0900, count=24を指定した場合、 0から23までの各インデックスに対応する時間帯は下記のとおり。<br> 0 : 2015-08-23T15:00 ~ 15:59<br> :<br> 23 :2015-08-24T14:00 ~ 14:59</td></tr>
        <tr><td colspan="1">積算電力量単位</td><td>unit</td><td>string</td><td>Yes</td><td>積算電力量の単位を表す。例：'Wh' 'kWh'</td></tr>
        <tr><td colspan="1">積算電力量コマ数</td><td>count</td><td>integer</td><td>Yes</td><td>積算電力量コマ数（24または48）</td></tr>
        <tr><td colspan="1">積算電力量方向</td><td>powerFlow</td><td>string</td><td>Yes</td><td>積算電力量方向を表す。<br> 'normal'<br> 'reverse'</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "integratedpower" : [ 0, 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 2048, 1024, 512, 256, 128, 64, 32, 16, 8, 4 ],
  "unit" : "Wh",
  "count" : 24,
  "powerFlow" : "normal"
}</pre>
