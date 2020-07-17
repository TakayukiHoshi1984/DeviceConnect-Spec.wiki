## 概要
歩行状態を通知する機能を提供するプロファイル。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiwalkstateonwalkstate">GET /gotapi/walkState/onWalkState</a></td><td>スマートデバイスの歩行状態計測情報を取得する。</td></tr>
        <tr><td><a href="#put-gotapiwalkstateonwalkstate">PUT /gotapi/walkState/onWalkState</a></td><td>スマートデバイスの歩行状態計測イベントを通知する。</td></tr>
        <tr><td><a href="#delete-gotapiwalkstateonwalkstate">DELETE /gotapi/walkState/onWalkState</a></td><td>スマートデバイスの歩行状態計測イベントを停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiwalkstateonwalkstate">GET /gotapi/walkState/onWalkState</a>

### 種別
one-shot

### 概要
スマートデバイスの歩行状態計測情報を取得する。

プラグイン側でキャッシュしている最新のイベントメッセージを1つ取得する。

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
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">歩行情報</td><td>walk</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">歩数</td><td>step</td><td>double</td><td>Yes</td><td>歩数。単位は歩。</td></tr>
        <tr><td></td><td colspan="1">歩行状態</td><td>state</td><td>string</td><td>Yes</td><td><ul> <li>Stop:停止</li> <li>Walking:歩行</li> <li>Running:走行</li> </ul></td></tr>
        <tr><td></td><td colspan="1">速度</td><td>speed</td><td>double</td><td>Yes</td><td>速度。単位はkm/h。</td></tr>
        <tr><td></td><td colspan="1">距離</td><td>distance</td><td>double</td><td>No</td><td>距離。単位はkm。</td></tr>
        <tr><td></td><td colspan="1">左右バランス</td><td>balance</td><td>double</td><td>Yes</td><td>左右のバランス。1に近いほど左右のバランスが良い。<br> -1.0〜1.0</td></tr>
        <tr><td></td><td colspan="1">タイムスタンプ (Unix時刻)</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">タイムスタンプ (日付)</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプをRFC3339 「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "walk" : {
    "step" : 123456,
    "state" : "Walking",
    "speed" : 5.799,
    "distance" : 12.3456,
    "balance" : 0.16,
    "timeStamp" : 1483241696789,
    "timeStampString" : "2015-05-17T10:02:20+09:00"
  }
}</pre>

## <a id="put-gotapiwalkstateonwalkstate">PUT /gotapi/walkState/onWalkState</a>

### 種別
event

### 概要
スマートデバイスの歩行状態計測イベントを通知する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
        <tr><td colspan="2">歩行情報</td><td>walk</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">歩数</td><td>step</td><td>double</td><td>Yes</td><td>歩数。単位は歩。</td></tr>
        <tr><td></td><td colspan="1">歩行状態</td><td>state</td><td>string</td><td>Yes</td><td><ul> <li>Stop:停止</li> <li>Walking:歩行</li> <li>Running:走行</li> </ul></td></tr>
        <tr><td></td><td colspan="1">速度</td><td>speed</td><td>double</td><td>Yes</td><td>速度。単位はkm/h。</td></tr>
        <tr><td></td><td colspan="1">距離</td><td>distance</td><td>double</td><td>No</td><td>距離。単位はkm。</td></tr>
        <tr><td></td><td colspan="1">左右バランス</td><td>balance</td><td>double</td><td>Yes</td><td>左右のバランス。1に近いほど左右のバランスが良い。<br> -1.0〜1.0</td></tr>
        <tr><td></td><td colspan="1">タイムスタンプ (Unix時刻)</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">タイムスタンプ (日付)</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプをRFC3339 「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "walkstate",
  "attribute" : "onwalkstate",
  "walk" : {
    "step" : 123456,
    "state" : "Walking",
    "speed" : 5.799,
    "distance" : 12.3456,
    "balance" : 0.16,
    "timeStamp" : 1483241696789,
    "timeStampString" : "2015-05-17T10:02:20+09:00"
  }
}</pre>

## <a id="delete-gotapiwalkstateonwalkstate">DELETE /gotapi/walkState/onWalkState</a>

### 種別
event

### 概要
スマートデバイスの歩行状態計測イベントを停止する。

スマートデバイスでサポートしていないパラメータがある場合には、 そのパラメータを省略する。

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
