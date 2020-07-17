## 概要
ヘルスケア関連のデバイスから通知されるイベントを受信するAPI.

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapihealthheart">GET /gotapi/health/heart</a></td><td>デバイスの心拍数計測通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapihealthheart">PUT /gotapi/health/heart</a></td><td>デバイスの心拍数計測通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapihealthheart">DELETE /gotapi/health/heart</a></td><td>デバイスの心拍数計測通知イベントを停止する。</td></tr>
        <tr><td><a href="#get-gotapihealthheartrate">GET /gotapi/health/heartRate</a></td><td>デバイスの心拍数計測通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapihealthheartrate">PUT /gotapi/health/heartRate</a></td><td>デバイスの心拍数計測通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapihealthheartrate">DELETE /gotapi/health/heartRate</a></td><td>デバイスの心拍数計測通知イベントを停止する。</td></tr>
        <tr><td><a href="#get-gotapihealthonheart">GET /gotapi/health/onheart</a></td><td>デバイスの心拍数計測通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapihealthonheart">PUT /gotapi/health/onheart</a></td><td>デバイスの心拍数計測通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapihealthonheart">DELETE /gotapi/health/onheart</a></td><td>デバイスの心拍数計測通知イベントを停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapihealthheart">GET /gotapi/health/heart</a>

### 種別
one-shot

### 概要
デバイスの心拍数計測通知イベントを取得する。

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
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">心拍数計測結果</td><td>heart</td><td>object</td><td>Yes</td><td>検出値、検出したデバイスの情報を取得する。</td></tr>
        <tr><td></td><td colspan="2">心拍数オブジェクト</td><td>rate</td><td>object</td><td>Yes</td><td>心拍数の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数</td><td>value</td><td>integer</td><td>Yes</td><td>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のMDER Float値</td><td>mderFloat</td><td>string</td><td>Yes</td><td>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイプ</td><td>type</td><td>string</td><td>Yes</td><td>この値が「heart rate」であることを表す文字列を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>Yes</td><td>「147842」という「heart rate」を意味するコードを返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数の単位</td><td>unit</td><td>string</td><td>Yes</td><td>「beat per min」のように人間がわかるように単位を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数の単位コード</td><td>unitCode</td><td>string</td><td>Yes</td><td>「264864」という「beat per min」を意味するコードを返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">RR間隔オブジェクト</td><td>rr</td><td>object</td><td>No</td><td>RR間隔値の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔値</td><td>value</td><td>integer</td><td>No</td><td>ターゲットデバイスで測定したRR間隔を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のMDER Float値</td><td>mderFloat</td><td>string</td><td>No</td><td>RR間隔値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイプ</td><td>type</td><td>string</td><td>No</td><td>RR間隔を表す「RR interval」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>No</td><td>RR間隔を表す「147240」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔の単位</td><td>unit</td><td>string</td><td>No</td><td>RR間隔の単位を表す「ms」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔の単位コード</td><td>unitCode</td><td>string</td><td>No</td><td>RR間隔の単位であるmsを表す「264338」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">消費エネルギーオブジェクト</td><td>energy</td><td>object</td><td>No</td><td>消費エネルギーの情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギー</td><td>value</td><td>integer</td><td>No</td><td>ターゲットデバイスで測定した消費エネルギー値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのMDER Float値</td><td>mderFloat</td><td>string</td><td>No</td><td>消費エネルギー値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイプ</td><td>type</td><td>string</td><td>No</td><td>消費エネルギー値を表す「energy expended」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイプコード</td><td>typeCode</td><td>string</td><td>No</td><td>消費エネルギー値を表す「119」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーの単位</td><td>unit</td><td>string</td><td>No</td><td>消費エネルギー値の単位を表す「Calories」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーの単位コード</td><td>unitCode</td><td>string</td><td>No</td><td>消費エネルギー値の単位であるCaloriesを表す「6784」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">デバイスオブジェクト</td><td>device</td><td>object</td><td>Yes</td><td>健康機器の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">プロダクト名</td><td>productName</td><td>string</td><td>Yes</td><td>ターゲットデバイスの製品名。 取得できない時は任意のアルゴリズムでデバイス名を生成。</td></tr>
        <tr><td></td><td></td><td colspan="1">メーカ名</td><td>manufacturerName</td><td>string</td><td>Yes</td><td>ターゲットデバイスのメーカ名。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">モデルの番号</td><td>modelNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのモデル番号。 取得できない場合は空文字を指定</td></tr>
        <tr><td></td><td></td><td colspan="1">ファームウェアリビジョン</td><td>firmwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのファームウェアリビジョン。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">シリアルナンバー</td><td>serialNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのシリアル番号。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">ソフトウェアリビジョン</td><td>softwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのソフトウェアリビジョン。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">ハードウェアリビジョン</td><td>hardwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのハードウェアリビジョン。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">パートナンバー</td><td>partNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのパート番号。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">プロトコルリビジョン</td><td>protocolRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのプロトコルリビジョン。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">システムID</td><td>systemId</td><td>string</td><td>Yes</td><td>ターゲットデバイスのシステムID。 16進数。取得できない場合は「0x0」。</td></tr>
        <tr><td></td><td></td><td colspan="1">バッテリーレベル</td><td>batteryLevel</td><td>float</td><td>Yes</td><td>ターゲットデバイスのバッテリーレベル。 取得できない場合は-1.0を返す。<br> 範囲: 0.0〜1.0</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "heart" : {
    "rate" : {
      "value" : 60,
      "mderFloat" : "00000042",
      "type" : "heart rate",
      "typeCode" : 147842,
      "unit" : "beat per min",
      "unitCode" : 264864,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "rr" : {
      "value" : 909.1796875,
      "mderFloat" : "F9E9CF8B",
      "type" : "RR interval",
      "typeCode" : 147240,
      "unit" : "ms",
      "unitCode" : 264338,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "energy" : {
      "value" : 0,
      "mderFloat" : "01000000",
      "type" : "energy expended",
      "typeCode" : 119,
      "unit" : "Calories",
      "unitCode" : 6784,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "device" : {
      "productName" : "EXAMPLE DEVICE",
      "manufacturerName" : "EXAMPLE MANUFACTURE NAME",
      "modelNumber" : "EXAMPLE MODEL NUMBER",
      "firmwareRevision" : "EXAMPLE FIRMWARE REVISION",
      "serialNumber" : "EXAMPLE SERIAL NUMBER",
      "softwareRevision" : "EXAMPLE SOFTWARE REVISION",
      "hardwareRevision" : "EXAMPLE HARDWARE REVISION",
      "partNumber" : "EXAMPLE PART NUMBER",
      "protocolRevision" : "EXAMPLE PROTOCOL REVISION",
      "systemId" : "0x0",
      "batteryLevel" : -1
    }
  }
}</pre>

## <a id="put-gotapihealthheart">PUT /gotapi/health/heart</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを開始する。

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
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">心拍数計測結果</td><td>heart</td><td>object</td><td>Yes</td><td>検出値、検出したデバイスの情報を取得する。</td></tr>
        <tr><td></td><td colspan="2">心拍数オブジェクト</td><td>rate</td><td>object</td><td>Yes</td><td>心拍数の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数</td><td>value</td><td>integer</td><td>Yes</td><td>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のMDER Float値</td><td>mderFloat</td><td>string</td><td>Yes</td><td>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイプ</td><td>type</td><td>string</td><td>Yes</td><td>この値が「heart rate」であることを表す文字列を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>Yes</td><td>「147842」という「heart rate」を意味するコードを返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数の単位</td><td>unit</td><td>string</td><td>Yes</td><td>「beat per min」のように人間がわかるように単位を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数の単位コード</td><td>unitCode</td><td>string</td><td>Yes</td><td>「264864」という「beat per min」を意味するコードを返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">RR間隔オブジェクト</td><td>rr</td><td>object</td><td>No</td><td>RR間隔値の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔値</td><td>value</td><td>integer</td><td>No</td><td>ターゲットデバイスで測定したRR間隔を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のMDER Float値</td><td>mderFloat</td><td>string</td><td>No</td><td>RR間隔値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイプ</td><td>type</td><td>string</td><td>No</td><td>RR間隔を表す「RR interval」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>No</td><td>RR間隔を表す「147240」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔の単位</td><td>unit</td><td>string</td><td>No</td><td>RR間隔の単位を表す「ms」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔の単位コード</td><td>unitCode</td><td>string</td><td>No</td><td>RR間隔の単位であるmsを表す「264338」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">消費エネルギーオブジェクト</td><td>energy</td><td>object</td><td>No</td><td>消費エネルギーの情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギー</td><td>value</td><td>integer</td><td>No</td><td>ターゲットデバイスで測定した消費エネルギー値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのMDER Float値</td><td>mderFloat</td><td>string</td><td>No</td><td>消費エネルギー値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイプ</td><td>type</td><td>string</td><td>No</td><td>消費エネルギー値を表す「energy expended」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイプコード</td><td>typeCode</td><td>string</td><td>No</td><td>消費エネルギー値を表す「119」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーの単位</td><td>unit</td><td>string</td><td>No</td><td>消費エネルギー値の単位を表す「Calories」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーの単位コード</td><td>unitCode</td><td>string</td><td>No</td><td>消費エネルギー値の単位であるCaloriesを表す「6784」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">デバイスオブジェクト</td><td>device</td><td>object</td><td>Yes</td><td>健康機器の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">プロダクト名</td><td>productName</td><td>string</td><td>Yes</td><td>ターゲットデバイスの製品名。 取得できない時は任意のアルゴリズムでデバイス名を生成。</td></tr>
        <tr><td></td><td></td><td colspan="1">メーカ名</td><td>manufacturerName</td><td>string</td><td>Yes</td><td>ターゲットデバイスのメーカ名。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">モデルの番号</td><td>modelNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのモデル番号。 取得できない場合は空文字を指定</td></tr>
        <tr><td></td><td></td><td colspan="1">ファームウェアリビジョン</td><td>firmwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのファームウェアリビジョン。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">シリアルナンバー</td><td>serialNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのシリアル番号。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">ソフトウェアリビジョン</td><td>softwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのソフトウェアリビジョン。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">ハードウェアリビジョン</td><td>hardwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのハードウェアリビジョン。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">パートナンバー</td><td>partNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのパート番号。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">プロトコルリビジョン</td><td>protocolRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのプロトコルリビジョン。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">システムID</td><td>systemId</td><td>string</td><td>Yes</td><td>ターゲットデバイスのシステムID。 16進数。取得できない場合は「0x0」。</td></tr>
        <tr><td></td><td></td><td colspan="1">バッテリーレベル</td><td>batteryLevel</td><td>float</td><td>Yes</td><td>ターゲットデバイスのバッテリーレベル。 取得できない場合は-1.0を返す。<br> 範囲: 0.0〜1.0</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "health",
  "attribute" : "heart",
  "heart" : {
    "rate" : {
      "value" : 60,
      "mderFloat" : "00000042",
      "type" : "heart rate",
      "typeCode" : 147842,
      "unit" : "beat per min",
      "unitCode" : 264864,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "rr" : {
      "value" : 909.1796875,
      "mderFloat" : "F9E9CF8B",
      "type" : "RR interval",
      "typeCode" : 147240,
      "unit" : "ms",
      "unitCode" : 264338,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "energy" : {
      "value" : 0,
      "mderFloat" : "01000000",
      "type" : "energy expended",
      "typeCode" : 119,
      "unit" : "Calories",
      "unitCode" : 6784,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "device" : {
      "productName" : "EXAMPLE DEVICE",
      "manufacturerName" : "EXAMPLE MANUFACTURE NAME",
      "modelNumber" : "EXAMPLE MODEL NUMBER",
      "firmwareRevision" : "EXAMPLE FIRMWARE REVISION",
      "serialNumber" : "EXAMPLE SERIAL NUMBER",
      "softwareRevision" : "EXAMPLE SOFTWARE REVISION",
      "hardwareRevision" : "EXAMPLE HARDWARE REVISION",
      "partNumber" : "EXAMPLE PART NUMBER",
      "protocolRevision" : "EXAMPLE PROTOCOL REVISION",
      "systemId" : "0x0",
      "batteryLevel" : -1
    }
  }
}</pre>

## <a id="delete-gotapihealthheart">DELETE /gotapi/health/heart</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを停止する。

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

## <a id="get-gotapihealthheartrate">GET /gotapi/health/heartRate</a>

### 種別
one-shot

### 概要
デバイスの心拍数計測通知イベントを取得する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">心拍数</td><td>heartRate</td><td>integer</td><td>Yes</td><td>ターゲットデバイスで測定した心拍数を返す。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="put-gotapihealthheartrate">PUT /gotapi/health/heartRate</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを開始する。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="1">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="1">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="1">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="1">心拍数</td><td>heartRate</td><td>integer</td><td>Yes</td><td>ターゲットデバイスで測定した心拍数を返す。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "health",
  "attribute" : "heartrate",
  "heartRate" : 80
}</pre>

## <a id="delete-gotapihealthheartrate">DELETE /gotapi/health/heartRate</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを停止する。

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

## <a id="get-gotapihealthonheart">GET /gotapi/health/onheart</a>

### 種別
one-shot

### 概要
デバイスの心拍数計測通知イベントを取得する。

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
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0:正常応答<br> 0以外:異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">心拍数計測結果</td><td>heart</td><td>object</td><td>Yes</td><td>検出値、検出したデバイスの情報を取得する。</td></tr>
        <tr><td></td><td colspan="2">心拍数オブジェクト</td><td>rate</td><td>object</td><td>Yes</td><td>心拍数の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数</td><td>value</td><td>integer</td><td>Yes</td><td>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のMDER Float値</td><td>mderFloat</td><td>string</td><td>Yes</td><td>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイプ</td><td>type</td><td>string</td><td>Yes</td><td>この値が「heart rate」であることを表す文字列を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>Yes</td><td>「147842」という「heart rate」を意味するコードを返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数の単位</td><td>unit</td><td>string</td><td>Yes</td><td>「beat per min」のように人間がわかるように単位を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数の単位コード</td><td>unitCode</td><td>string</td><td>Yes</td><td>「264864」という「beat per min」を意味するコードを返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">RR間隔オブジェクト</td><td>rr</td><td>object</td><td>No</td><td>RR間隔値の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔値</td><td>value</td><td>integer</td><td>No</td><td>ターゲットデバイスで測定したRR間隔を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のMDER Float値</td><td>mderFloat</td><td>string</td><td>No</td><td>RR間隔値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイプ</td><td>type</td><td>string</td><td>No</td><td>RR間隔を表す「RR interval」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>No</td><td>RR間隔を表す「147240」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔の単位</td><td>unit</td><td>string</td><td>No</td><td>RR間隔の単位を表す「ms」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔の単位コード</td><td>unitCode</td><td>string</td><td>No</td><td>RR間隔の単位であるmsを表す「264338」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">消費エネルギーオブジェクト</td><td>energy</td><td>object</td><td>No</td><td>消費エネルギーの情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギー</td><td>value</td><td>integer</td><td>No</td><td>ターゲットデバイスで測定した消費エネルギー値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのMDER Float値</td><td>mderFloat</td><td>string</td><td>No</td><td>消費エネルギー値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイプ</td><td>type</td><td>string</td><td>No</td><td>消費エネルギー値を表す「energy expended」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイプコード</td><td>typeCode</td><td>string</td><td>No</td><td>消費エネルギー値を表す「119」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーの単位</td><td>unit</td><td>string</td><td>No</td><td>消費エネルギー値の単位を表す「Calories」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーの単位コード</td><td>unitCode</td><td>string</td><td>No</td><td>消費エネルギー値の単位であるCaloriesを表す「6784」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">デバイスオブジェクト</td><td>device</td><td>object</td><td>Yes</td><td>健康機器の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">プロダクト名</td><td>productName</td><td>string</td><td>Yes</td><td>ターゲットデバイスの製品名。 取得できない時は任意のアルゴリズムでデバイス名を生成。</td></tr>
        <tr><td></td><td></td><td colspan="1">メーカ名</td><td>manufacturerName</td><td>string</td><td>Yes</td><td>ターゲットデバイスのメーカ名。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">モデルの番号</td><td>modelNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのモデル番号。 取得できない場合は空文字を指定</td></tr>
        <tr><td></td><td></td><td colspan="1">ファームウェアリビジョン</td><td>firmwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのファームウェアリビジョン。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">シリアルナンバー</td><td>serialNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのシリアル番号。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">ソフトウェアリビジョン</td><td>softwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのソフトウェアリビジョン。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">ハードウェアリビジョン</td><td>hardwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのハードウェアリビジョン。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">パートナンバー</td><td>partNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのパート番号。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">プロトコルリビジョン</td><td>protocolRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのプロトコルリビジョン。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">システムID</td><td>systemId</td><td>string</td><td>Yes</td><td>ターゲットデバイスのシステムID。 16進数。取得できない場合は「0x0」。</td></tr>
        <tr><td></td><td></td><td colspan="1">バッテリーレベル</td><td>batteryLevel</td><td>float</td><td>Yes</td><td>ターゲットデバイスのバッテリーレベル。 取得できない場合は-1.0を返す。<br> 範囲: 0.0〜1.0</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "heart" : {
    "rate" : {
      "value" : 60,
      "mderFloat" : "00000042",
      "type" : "heart rate",
      "typeCode" : 147842,
      "unit" : "beat per min",
      "unitCode" : 264864,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "rr" : {
      "value" : 909.1796875,
      "mderFloat" : "F9E9CF8B",
      "type" : "RR interval",
      "typeCode" : 147240,
      "unit" : "ms",
      "unitCode" : 264338,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "energy" : {
      "value" : 0,
      "mderFloat" : "01000000",
      "type" : "energy expended",
      "typeCode" : 119,
      "unit" : "Calories",
      "unitCode" : 6784,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "device" : {
      "productName" : "EXAMPLE DEVICE",
      "manufacturerName" : "EXAMPLE MANUFACTURE NAME",
      "modelNumber" : "EXAMPLE MODEL NUMBER",
      "firmwareRevision" : "EXAMPLE FIRMWARE REVISION",
      "serialNumber" : "EXAMPLE SERIAL NUMBER",
      "softwareRevision" : "EXAMPLE SOFTWARE REVISION",
      "hardwareRevision" : "EXAMPLE HARDWARE REVISION",
      "partNumber" : "EXAMPLE PART NUMBER",
      "protocolRevision" : "EXAMPLE PROTOCOL REVISION",
      "systemId" : "0x0",
      "batteryLevel" : -1
    }
  }
}</pre>

## <a id="put-gotapihealthonheart">PUT /gotapi/health/onheart</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを開始する。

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
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="3">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="3">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">心拍数計測結果</td><td>heart</td><td>object</td><td>Yes</td><td>検出値、検出したデバイスの情報を取得する。</td></tr>
        <tr><td></td><td colspan="2">心拍数オブジェクト</td><td>rate</td><td>object</td><td>Yes</td><td>心拍数の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数</td><td>value</td><td>integer</td><td>Yes</td><td>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のMDER Float値</td><td>mderFloat</td><td>string</td><td>Yes</td><td>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイプ</td><td>type</td><td>string</td><td>Yes</td><td>この値が「heart rate」であることを表す文字列を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>Yes</td><td>「147842」という「heart rate」を意味するコードを返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数の単位</td><td>unit</td><td>string</td><td>Yes</td><td>「beat per min」のように人間がわかるように単位を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数の単位コード</td><td>unitCode</td><td>string</td><td>Yes</td><td>「264864」という「beat per min」を意味するコードを返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">心拍数のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">RR間隔オブジェクト</td><td>rr</td><td>object</td><td>No</td><td>RR間隔値の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔値</td><td>value</td><td>integer</td><td>No</td><td>ターゲットデバイスで測定したRR間隔を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のMDER Float値</td><td>mderFloat</td><td>string</td><td>No</td><td>RR間隔値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイプ</td><td>type</td><td>string</td><td>No</td><td>RR間隔を表す「RR interval」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のオブジェクトのタイプのコード</td><td>typeCode</td><td>string</td><td>No</td><td>RR間隔を表す「147240」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔の単位</td><td>unit</td><td>string</td><td>No</td><td>RR間隔の単位を表す「ms」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔の単位コード</td><td>unitCode</td><td>string</td><td>No</td><td>RR間隔の単位であるmsを表す「264338」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">RR間隔のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">消費エネルギーオブジェクト</td><td>energy</td><td>object</td><td>No</td><td>消費エネルギーの情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギー</td><td>value</td><td>integer</td><td>No</td><td>ターゲットデバイスで測定した消費エネルギー値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのMDER Float値</td><td>mderFloat</td><td>string</td><td>No</td><td>消費エネルギー値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイプ</td><td>type</td><td>string</td><td>No</td><td>消費エネルギー値を表す「energy expended」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイプコード</td><td>typeCode</td><td>string</td><td>No</td><td>消費エネルギー値を表す「119」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーの単位</td><td>unit</td><td>string</td><td>No</td><td>消費エネルギー値の単位を表す「Calories」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーの単位コード</td><td>unitCode</td><td>string</td><td>No</td><td>消費エネルギー値の単位であるCaloriesを表す「6784」を返す。 取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイムスタンプ</td><td>timeStamp</td><td>long</td><td>No</td><td>測定が行われた測定時間。 ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">消費エネルギーのタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>No</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">デバイスオブジェクト</td><td>device</td><td>object</td><td>Yes</td><td>健康機器の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">プロダクト名</td><td>productName</td><td>string</td><td>Yes</td><td>ターゲットデバイスの製品名。 取得できない時は任意のアルゴリズムでデバイス名を生成。</td></tr>
        <tr><td></td><td></td><td colspan="1">メーカ名</td><td>manufacturerName</td><td>string</td><td>Yes</td><td>ターゲットデバイスのメーカ名。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">モデルの番号</td><td>modelNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのモデル番号。 取得できない場合は空文字を指定</td></tr>
        <tr><td></td><td></td><td colspan="1">ファームウェアリビジョン</td><td>firmwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのファームウェアリビジョン。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">シリアルナンバー</td><td>serialNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのシリアル番号。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">ソフトウェアリビジョン</td><td>softwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのソフトウェアリビジョン。 取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">ハードウェアリビジョン</td><td>hardwareRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのハードウェアリビジョン。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">パートナンバー</td><td>partNumber</td><td>string</td><td>Yes</td><td>ターゲットデバイスのパート番号。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">プロトコルリビジョン</td><td>protocolRevision</td><td>string</td><td>Yes</td><td>ターゲットデバイスのプロトコルリビジョン。 取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">システムID</td><td>systemId</td><td>string</td><td>Yes</td><td>ターゲットデバイスのシステムID。 16進数。取得できない場合は「0x0」。</td></tr>
        <tr><td></td><td></td><td colspan="1">バッテリーレベル</td><td>batteryLevel</td><td>float</td><td>Yes</td><td>ターゲットデバイスのバッテリーレベル。 取得できない場合は-1.0を返す。<br> 範囲: 0.0〜1.0</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "health",
  "attribute" : "heart",
  "heart" : {
    "rate" : {
      "value" : 60,
      "mderFloat" : "00000042",
      "type" : "heart rate",
      "typeCode" : 147842,
      "unit" : "beat per min",
      "unitCode" : 264864,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "rr" : {
      "value" : 909.1796875,
      "mderFloat" : "F9E9CF8B",
      "type" : "RR interval",
      "typeCode" : 147240,
      "unit" : "ms",
      "unitCode" : 264338,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "energy" : {
      "value" : 0,
      "mderFloat" : "01000000",
      "type" : "energy expended",
      "typeCode" : 119,
      "unit" : "Calories",
      "unitCode" : 6784,
      "timeStamp" : 1483241696789,
      "timeStampString" : "2015-05-17T10:02:20+09:00"
    },
    "device" : {
      "productName" : "EXAMPLE DEVICE",
      "manufacturerName" : "EXAMPLE MANUFACTURE NAME",
      "modelNumber" : "EXAMPLE MODEL NUMBER",
      "firmwareRevision" : "EXAMPLE FIRMWARE REVISION",
      "serialNumber" : "EXAMPLE SERIAL NUMBER",
      "softwareRevision" : "EXAMPLE SOFTWARE REVISION",
      "hardwareRevision" : "EXAMPLE HARDWARE REVISION",
      "partNumber" : "EXAMPLE PART NUMBER",
      "protocolRevision" : "EXAMPLE PROTOCOL REVISION",
      "systemId" : "0x0",
      "batteryLevel" : -1
    }
  }
}</pre>

## <a id="delete-gotapihealthonheart">DELETE /gotapi/health/onheart</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを停止する。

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
