## 概要
デバイスのECGのイベントを通知するための機能。※ECG:Electrocardiogram(心電図)

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-ecg-onecg">GET /gotapi/ecg/onECG</a></td><td>デバイスのECG計測通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-ecg-onecg">PUT /gotapi/ecg/onECG</a></td><td>デバイスのECG計測値を通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-ecg-onecg">DELETE /gotapi/ecg/onECG</a></td><td>デバイスのECG計測値を通知するイベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-ecg-onecg">GET /gotapi/ecg/onECG</a>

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">ecg</td><td>object</td><td>Yes</td><td><b>ECG</b><br>ECGのオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">value</td><td>integer</td><td>Yes</td><td><b>ECG</b><br>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td colspan="1">mderFloat</td><td>string</td><td>Yes</td><td><b>ECGのMDER Float値</b><br>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td colspan="1">type</td><td>string</td><td>Yes</td><td><b>ECGのタイプ</b><br>この値が「ecg beat」であることを表す文字列を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">typeCode</td><td>string</td><td>Yes</td><td><b>ECGのオブジェクトのタイプのコード</b><br>「663568」という「ecg beat」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">unit</td><td>string</td><td>Yes</td><td><b>ECGの単位</b><br>「mVolt * miliSecond」のように人間がわかるように単位を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">unitCode</td><td>string</td><td>Yes</td><td><b>ECGの単位コード</b><br>「3328」という「mVolt * miliSecond」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>ECGのタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">timeStampString</td><td>string</td><td>Yes</td><td><b>ECGのタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
    "timeStampString" : "20170101123456.789+0900"
  }
}</pre>

## <a name="put--gotapi-ecg-onecg">PUT /gotapi/ecg/onECG</a>

### 種別
event

### 概要
デバイスのECG計測値を通知するイベントを開始する。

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
        <tr><th colspan="2">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">ecg</td><td>object</td><td>Yes</td><td><b>ECG</b><br>ECGのオブジェクト。</td></tr>
        <tr><td></td><td colspan="1">value</td><td>integer</td><td>Yes</td><td><b>ECG</b><br>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td colspan="1">mderFloat</td><td>string</td><td>Yes</td><td><b>ECGのMDER Float値</b><br>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td colspan="1">type</td><td>string</td><td>Yes</td><td><b>ECGのタイプ</b><br>この値が「ecg beat」であることを表す文字列を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">typeCode</td><td>string</td><td>Yes</td><td><b>ECGのオブジェクトのタイプのコード</b><br>「663568」という「ecg beat」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">unit</td><td>string</td><td>Yes</td><td><b>ECGの単位</b><br>「mVolt * miliSecond」のように人間がわかるように単位を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">unitCode</td><td>string</td><td>Yes</td><td><b>ECGの単位コード</b><br>「3328」という「mVolt * miliSecond」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>ECGのタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">timeStampString</td><td>string</td><td>Yes</td><td><b>ECGのタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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
    "timeStampString" : "20170101123456.789+0900"
  }
}</pre>

## <a name="delete--gotapi-ecg-onecg">DELETE /gotapi/ecg/onECG</a>

### 種別
event

### 概要
デバイスのECG計測値を通知するイベントを停止する。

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
