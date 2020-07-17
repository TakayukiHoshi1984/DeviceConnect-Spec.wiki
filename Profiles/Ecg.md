## 概要
デバイスのECGのイベントを通知するための機能。 ※ECG:Electrocardiogram(心電図)

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiecgonecg">GET /gotapi/ecg/onECG</a></td><td>デバイスのECG計測通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapiecgonecg">PUT /gotapi/ecg/onECG</a></td><td>デバイスのECG計測値を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapiecgonecg">DELETE /gotapi/ecg/onECG</a></td><td>デバイスのECG計測値を通知するイベントを停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiecgonecg">GET /gotapi/ecg/onECG</a>

### 種別
one-shot

### 概要
デバイスのECG計測通知イベントを取得する。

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
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">ECG</td><td>ecg</td><td>object</td><td>Yes</td><td>ECGのオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">ECG</td><td>value</td><td>integer</td><td>Yes</td><td>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのMDER Float値</td><td>mderFloat</td><td>string</td><td>Yes</td><td>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのタイプ</td><td>type</td><td>string</td><td>Yes</td><td>この値が「ecg beat」であることを表す文字列を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>Yes</td><td>「663568」という「ecg beat」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGの単位</td><td>unit</td><td>string</td><td>Yes</td><td>「mVolt * miliSecond」のように人間がわかるように単位を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGの単位コード</td><td>unitCode</td><td>string</td><td>Yes</td><td>「3328」という「mVolt * miliSecond」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのタイムスタンプ</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプをRFC3339「yyyy-MM-dd'T'HH:mm:ssZZZZZ」の形式で返す。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "ecg" : {
    "value" : -172.40676879882812,
    "mderFloat" : "F68ED1CC",
    "type" : "ecg beat",
    "typeCode" : 663568,
    "unit" : "mVolt * milliSecond",
    "unitCode" : 3328,
    "timeStamp" : 1483241696789,
    "timeStampString" : "2015-05-17T10:02:20+09:00"
  }
}</pre>

## <a id="put-gotapiecgonecg">PUT /gotapi/ecg/onECG</a>

### 種別
event

### 概要
デバイスのECG計測値を通知するイベントを開始する。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">ECG</td><td>ecg</td><td>object</td><td>Yes</td><td>ECGのオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">ECG</td><td>value</td><td>integer</td><td>Yes</td><td>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのMDER Float値</td><td>mderFloat</td><td>string</td><td>Yes</td><td>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのタイプ</td><td>type</td><td>string</td><td>Yes</td><td>この値が「ecg beat」であることを表す文字列を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>Yes</td><td>「663568」という「ecg beat」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGの単位</td><td>unit</td><td>string</td><td>Yes</td><td>「mVolt * miliSecond」のように人間がわかるように単位を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGの単位コード</td><td>unitCode</td><td>string</td><td>Yes</td><td>「3328」という「mVolt * miliSecond」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのタイムスタンプ</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">ECGのタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプをRFC3339「yyyy-MM-dd'T'HH:mm:ssZZZZZ」の形式で返す。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "ecg",
  "attribute" : "onecg",
  "ecg" : {
    "value" : -172.40676879882812,
    "mderFloat" : "F68ED1CC",
    "type" : "ecg beat",
    "typeCode" : 663568,
    "unit" : "mVolt * milliSecond",
    "unitCode" : 3328,
    "timeStamp" : 1483241696789,
    "timeStampString" : "2015-05-17T10:02:20+09:00"
  }
}</pre>

## <a id="delete-gotapiecgonecg">DELETE /gotapi/ecg/onECG</a>

### 種別
event

### 概要
デバイスのECG計測値を通知するイベントを停止する。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
