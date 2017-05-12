## 概要
ヘルスケア関連のデバイスから通知されるイベントを受信するAPI.

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-health-heart">GET /gotapi/health/heart</a></td><td>デバイスの心拍数計測通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-health-heart">PUT /gotapi/health/heart</a></td><td>デバイスの心拍数計測通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-health-heart">DELETE /gotapi/health/heart</a></td><td>デバイスの心拍数計測通知イベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-health-heartrate">GET /gotapi/health/heartRate</a></td><td>デバイスの心拍数計測通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-health-heartrate">PUT /gotapi/health/heartRate</a></td><td>デバイスの心拍数計測通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-health-heartrate">DELETE /gotapi/health/heartRate</a></td><td>デバイスの心拍数計測通知イベントを停止する。</td></tr>
        <tr><td><a href="#get--gotapi-health-onheart">GET /gotapi/health/onheart</a></td><td>デバイスの心拍数計測通知イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-health-onheart">PUT /gotapi/health/onheart</a></td><td>デバイスの心拍数計測通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-health-onheart">DELETE /gotapi/health/onheart</a></td><td>デバイスの心拍数計測通知イベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-health-heart">GET /gotapi/health/heart</a>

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">heart</td><td>object</td><td>Yes</td><td><b>心拍数計測結果</b><br>検出値、検出したデバイスの情報を取得する。</td></tr>
        <tr><td></td><td colspan="2">rate</td><td>object</td><td>Yes</td><td><b>心拍数オブジェクト</b><br>心拍数の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>Yes</td><td><b>心拍数</b><br>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>Yes</td><td><b>心拍数のMDER Float値</b><br>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>Yes</td><td><b>心拍数のタイプ</b><br>この値が「heart rate」であることを表す文字列を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>Yes</td><td><b>心拍数のオブジェクトのタイプのコード</b><br>「147842」という「heart rate」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>Yes</td><td><b>心拍数の単位</b><br>「beat per min」のように人間がわかるように単位を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>Yes</td><td><b>心拍数の単位コード</b><br>「264864」という「beat per min」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>心拍数のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>Yes</td><td><b>心拍数のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">rr</td><td>object</td><td>No</td><td><b>RR間隔オブジェクト</b><br>RR間隔値の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>RR間隔値</b><br>ターゲットデバイスで測定したRR間隔を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>No</td><td><b>RR間隔のMDER Float値</b><br>RR間隔値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>RR間隔のタイプ</b><br>RR間隔を表す「RR interval」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>No</td><td><b>RR間隔のオブジェクトのタイプのコード</b><br>RR間隔を表す「147240」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>No</td><td><b>RR間隔の単位</b><br>RR間隔の単位を表す「ms」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>No</td><td><b>RR間隔の単位コード</b><br>RR間隔の単位であるmsを表す「264338」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>No</td><td><b>RR間隔のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>No</td><td><b>RR間隔のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">energy</td><td>object</td><td>No</td><td><b>消費エネルギーオブジェクト</b><br>消費エネルギーの情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>消費エネルギー</b><br>ターゲットデバイスで測定した消費エネルギー値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>No</td><td><b>消費エネルギーのMDER Float値</b><br>消費エネルギー値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>消費エネルギーのタイプ</b><br>消費エネルギー値を表す「energy expended」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>No</td><td><b>消費エネルギーのタイプコード</b><br>消費エネルギー値を表す「119」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>No</td><td><b>消費エネルギーの単位</b><br>消費エネルギー値の単位を表す「Calories」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>No</td><td><b>消費エネルギーの単位コード</b><br>消費エネルギー値の単位であるCaloriesを表す「6784」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>No</td><td><b>消費エネルギーのタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>No</td><td><b>消費エネルギーのタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">device</td><td>object</td><td>Yes</td><td><b>デバイスオブジェクト</b><br>健康機器の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">productName</td><td>string</td><td>Yes</td><td><b>プロダクト名</b><br>ターゲットデバイスの製品名。取得できない時は任意のアルゴリズムでデバイス名を生成。</td></tr>
        <tr><td></td><td></td><td colspan="1">manufacturerName</td><td>string</td><td>Yes</td><td><b>メーカ名</b><br>ターゲットデバイスのメーカ名。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">modelNumber</td><td>string</td><td>Yes</td><td><b>モデルの番号</b><br>ターゲットデバイスのモデル番号。取得できない場合は空文字を指定</td></tr>
        <tr><td></td><td></td><td colspan="1">firmwareRevision</td><td>string</td><td>Yes</td><td><b>ファームウェアリビジョン</b><br>ターゲットデバイスのファームウェアリビジョン。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">serialNumber</td><td>string</td><td>Yes</td><td><b>シリアルナンバー</b><br>ターゲットデバイスのシリアル番号。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">softwareRevision</td><td>string</td><td>Yes</td><td><b>ソフトウェアリビジョン</b><br>ターゲットデバイスのソフトウェアリビジョン。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">hardwareRevision</td><td>string</td><td>Yes</td><td><b>ハードウェアリビジョン</b><br>ターゲットデバイスのハードウェアリビジョン。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">partNumber</td><td>string</td><td>Yes</td><td><b>パートナンバー</b><br>ターゲットデバイスのパート番号。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">protocolRevision</td><td>string</td><td>Yes</td><td><b>プロトコルリビジョン</b><br>ターゲットデバイスのプロトコルリビジョン。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">systemId</td><td>string</td><td>Yes</td><td><b>システムID</b><br>ターゲットデバイスのシステムID。16進数。取得できない場合は「0x0」。</td></tr>
        <tr><td></td><td></td><td colspan="1">batteryLevel</td><td>float</td><td>Yes</td><td><b>バッテリーレベル</b><br>ターゲットデバイスのバッテリーレベル。取得できない場合は-1.0を返す。<br>範囲: 0.0〜1.0</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
      "timeStampString" : "20170101123456.789+0900"
    },
    "rr" : {
      "value" : 909.1796875,
      "mderFloat" : "F9E9CF8B",
      "type" : "RR interval",
      "typeCode" : 147240,
      "unit" : "ms",
      "unitCode" : 264338,
      "timeStamp" : 1483241696789,
      "timeStampString" : "20170101123456.789+0900"
    },
    "energy" : {
      "value" : 0,
      "mderFloat" : "01000000",
      "type" : "energy expended",
      "typeCode" : 119,
      "unit" : "Calories",
      "unitCode" : 6784,
      "timeStamp" : 1483241696789,
      "timeStampString" : "20170101123456.789+0900"
    },
    "device" : {
      "productName" : "DUMMY DEVICE",
      "manufacturerName" : "",
      "modelNumber" : "",
      "firmwareRevision" : "",
      "serialNumber" : "",
      "softwareRevision" : "",
      "hardwareRevision" : "",
      "partNumber" : "",
      "protocolRevision" : "",
      "systemId" : "0x0",
      "batteryLevel" : -1
    }
  }
}</pre>

## <a name="put--gotapi-health-heart">PUT /gotapi/health/heart</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを開始する。

当該イベントの通知を開始する。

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">heart</td><td>object</td><td>Yes</td><td><b>心拍数計測結果</b><br>検出値、検出したデバイスの情報を取得する。</td></tr>
        <tr><td></td><td colspan="2">rate</td><td>object</td><td>Yes</td><td><b>心拍数オブジェクト</b><br>心拍数の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>Yes</td><td><b>心拍数</b><br>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>Yes</td><td><b>心拍数のMDER Float値</b><br>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>Yes</td><td><b>心拍数のタイプ</b><br>この値が「heart rate」であることを表す文字列を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>Yes</td><td><b>心拍数のオブジェクトのタイプのコード</b><br>「147842」という「heart rate」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>Yes</td><td><b>心拍数の単位</b><br>「beat per min」のように人間がわかるように単位を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>Yes</td><td><b>心拍数の単位コード</b><br>「264864」という「beat per min」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>心拍数のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>Yes</td><td><b>心拍数のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">rr</td><td>object</td><td>No</td><td><b>RR間隔オブジェクト</b><br>RR間隔値の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>RR間隔値</b><br>ターゲットデバイスで測定したRR間隔を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>No</td><td><b>RR間隔のMDER Float値</b><br>RR間隔値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>RR間隔のタイプ</b><br>RR間隔を表す「RR interval」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>No</td><td><b>RR間隔のオブジェクトのタイプのコード</b><br>RR間隔を表す「147240」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>No</td><td><b>RR間隔の単位</b><br>RR間隔の単位を表す「ms」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>No</td><td><b>RR間隔の単位コード</b><br>RR間隔の単位であるmsを表す「264338」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>No</td><td><b>RR間隔のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>No</td><td><b>RR間隔のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">energy</td><td>object</td><td>No</td><td><b>消費エネルギーオブジェクト</b><br>消費エネルギーの情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>消費エネルギー</b><br>ターゲットデバイスで測定した消費エネルギー値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>No</td><td><b>消費エネルギーのMDER Float値</b><br>消費エネルギー値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>消費エネルギーのタイプ</b><br>消費エネルギー値を表す「energy expended」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>No</td><td><b>消費エネルギーのタイプコード</b><br>消費エネルギー値を表す「119」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>No</td><td><b>消費エネルギーの単位</b><br>消費エネルギー値の単位を表す「Calories」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>No</td><td><b>消費エネルギーの単位コード</b><br>消費エネルギー値の単位であるCaloriesを表す「6784」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>No</td><td><b>消費エネルギーのタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>No</td><td><b>消費エネルギーのタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">device</td><td>object</td><td>Yes</td><td><b>デバイスオブジェクト</b><br>健康機器の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">productName</td><td>string</td><td>Yes</td><td><b>プロダクト名</b><br>ターゲットデバイスの製品名。取得できない時は任意のアルゴリズムでデバイス名を生成。</td></tr>
        <tr><td></td><td></td><td colspan="1">manufacturerName</td><td>string</td><td>Yes</td><td><b>メーカ名</b><br>ターゲットデバイスのメーカ名。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">modelNumber</td><td>string</td><td>Yes</td><td><b>モデルの番号</b><br>ターゲットデバイスのモデル番号。取得できない場合は空文字を指定</td></tr>
        <tr><td></td><td></td><td colspan="1">firmwareRevision</td><td>string</td><td>Yes</td><td><b>ファームウェアリビジョン</b><br>ターゲットデバイスのファームウェアリビジョン。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">serialNumber</td><td>string</td><td>Yes</td><td><b>シリアルナンバー</b><br>ターゲットデバイスのシリアル番号。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">softwareRevision</td><td>string</td><td>Yes</td><td><b>ソフトウェアリビジョン</b><br>ターゲットデバイスのソフトウェアリビジョン。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">hardwareRevision</td><td>string</td><td>Yes</td><td><b>ハードウェアリビジョン</b><br>ターゲットデバイスのハードウェアリビジョン。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">partNumber</td><td>string</td><td>Yes</td><td><b>パートナンバー</b><br>ターゲットデバイスのパート番号。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">protocolRevision</td><td>string</td><td>Yes</td><td><b>プロトコルリビジョン</b><br>ターゲットデバイスのプロトコルリビジョン。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">systemId</td><td>string</td><td>Yes</td><td><b>システムID</b><br>ターゲットデバイスのシステムID。16進数。取得できない場合は「0x0」。</td></tr>
        <tr><td></td><td></td><td colspan="1">batteryLevel</td><td>float</td><td>Yes</td><td><b>バッテリーレベル</b><br>ターゲットデバイスのバッテリーレベル。取得できない場合は-1.0を返す。<br>範囲: 0.0〜1.0</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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
      "timeStampString" : "20170101123456.789+0900"
    },
    "rr" : {
      "value" : 909.1796875,
      "mderFloat" : "F9E9CF8B",
      "type" : "RR interval",
      "typeCode" : 147240,
      "unit" : "ms",
      "unitCode" : 264338,
      "timeStamp" : 1483241696789,
      "timeStampString" : "20170101123456.789+0900"
    },
    "energy" : {
      "value" : 0,
      "mderFloat" : "01000000",
      "type" : "energy expended",
      "typeCode" : 119,
      "unit" : "Calories",
      "unitCode" : 6784,
      "timeStamp" : 1483241696789,
      "timeStampString" : "20170101123456.789+0900"
    },
    "device" : {
      "productName" : "DUMMY DEVICE",
      "manufacturerName" : "",
      "modelNumber" : "",
      "firmwareRevision" : "",
      "serialNumber" : "",
      "softwareRevision" : "",
      "hardwareRevision" : "",
      "partNumber" : "",
      "protocolRevision" : "",
      "systemId" : "0x0",
      "batteryLevel" : -1
    }
  }
}</pre>

## <a name="delete--gotapi-health-heart">DELETE /gotapi/health/heart</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを停止する。

当該イベントの通知を停止する。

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

## <a name="get--gotapi-health-heartrate">GET /gotapi/health/heartRate</a>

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">heartRate</td><td>integer</td><td>Yes</td><td><b>心拍数</b><br>ターゲットデバイスで測定した心拍数を返す。</td></tr>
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

## <a name="put--gotapi-health-heartrate">PUT /gotapi/health/heartRate</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを開始する。

当該イベントの通知を開始する。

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
        <tr><th colspan="1">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="1">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="1">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="1">heartRate</td><td>integer</td><td>Yes</td><td><b>心拍数</b><br>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td colspan="1">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "health",
  "attribute" : "heartrate",
  "heartRate" : 80
}</pre>

## <a name="delete--gotapi-health-heartrate">DELETE /gotapi/health/heartRate</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを停止する。

当該イベントの通知を停止する。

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

## <a name="get--gotapi-health-onheart">GET /gotapi/health/onheart</a>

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">result</td><td>integer</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">heart</td><td>object</td><td>Yes</td><td><b>心拍数計測結果</b><br>検出値、検出したデバイスの情報を取得する。</td></tr>
        <tr><td></td><td colspan="2">rate</td><td>object</td><td>Yes</td><td><b>心拍数オブジェクト</b><br>心拍数の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>Yes</td><td><b>心拍数</b><br>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>Yes</td><td><b>心拍数のMDER Float値</b><br>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>Yes</td><td><b>心拍数のタイプ</b><br>この値が「heart rate」であることを表す文字列を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>Yes</td><td><b>心拍数のオブジェクトのタイプのコード</b><br>「147842」という「heart rate」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>Yes</td><td><b>心拍数の単位</b><br>「beat per min」のように人間がわかるように単位を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>Yes</td><td><b>心拍数の単位コード</b><br>「264864」という「beat per min」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>心拍数のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>Yes</td><td><b>心拍数のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">rr</td><td>object</td><td>No</td><td><b>RR間隔オブジェクト</b><br>RR間隔値の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>RR間隔値</b><br>ターゲットデバイスで測定したRR間隔を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>No</td><td><b>RR間隔のMDER Float値</b><br>RR間隔値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>RR間隔のタイプ</b><br>RR間隔を表す「RR interval」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>No</td><td><b>RR間隔のオブジェクトのタイプのコード</b><br>RR間隔を表す「147240」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>No</td><td><b>RR間隔の単位</b><br>RR間隔の単位を表す「ms」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>No</td><td><b>RR間隔の単位コード</b><br>RR間隔の単位であるmsを表す「264338」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>No</td><td><b>RR間隔のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>No</td><td><b>RR間隔のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">energy</td><td>object</td><td>No</td><td><b>消費エネルギーオブジェクト</b><br>消費エネルギーの情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>消費エネルギー</b><br>ターゲットデバイスで測定した消費エネルギー値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>No</td><td><b>消費エネルギーのMDER Float値</b><br>消費エネルギー値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>消費エネルギーのタイプ</b><br>消費エネルギー値を表す「energy expended」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>No</td><td><b>消費エネルギーのタイプコード</b><br>消費エネルギー値を表す「119」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>No</td><td><b>消費エネルギーの単位</b><br>消費エネルギー値の単位を表す「Calories」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>No</td><td><b>消費エネルギーの単位コード</b><br>消費エネルギー値の単位であるCaloriesを表す「6784」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>No</td><td><b>消費エネルギーのタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>No</td><td><b>消費エネルギーのタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">device</td><td>object</td><td>Yes</td><td><b>デバイスオブジェクト</b><br>健康機器の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">productName</td><td>string</td><td>Yes</td><td><b>プロダクト名</b><br>ターゲットデバイスの製品名。取得できない時は任意のアルゴリズムでデバイス名を生成。</td></tr>
        <tr><td></td><td></td><td colspan="1">manufacturerName</td><td>string</td><td>Yes</td><td><b>メーカ名</b><br>ターゲットデバイスのメーカ名。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">modelNumber</td><td>string</td><td>Yes</td><td><b>モデルの番号</b><br>ターゲットデバイスのモデル番号。取得できない場合は空文字を指定</td></tr>
        <tr><td></td><td></td><td colspan="1">firmwareRevision</td><td>string</td><td>Yes</td><td><b>ファームウェアリビジョン</b><br>ターゲットデバイスのファームウェアリビジョン。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">serialNumber</td><td>string</td><td>Yes</td><td><b>シリアルナンバー</b><br>ターゲットデバイスのシリアル番号。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">softwareRevision</td><td>string</td><td>Yes</td><td><b>ソフトウェアリビジョン</b><br>ターゲットデバイスのソフトウェアリビジョン。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">hardwareRevision</td><td>string</td><td>Yes</td><td><b>ハードウェアリビジョン</b><br>ターゲットデバイスのハードウェアリビジョン。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">partNumber</td><td>string</td><td>Yes</td><td><b>パートナンバー</b><br>ターゲットデバイスのパート番号。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">protocolRevision</td><td>string</td><td>Yes</td><td><b>プロトコルリビジョン</b><br>ターゲットデバイスのプロトコルリビジョン。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">systemId</td><td>string</td><td>Yes</td><td><b>システムID</b><br>ターゲットデバイスのシステムID。16進数。取得できない場合は「0x0」。</td></tr>
        <tr><td></td><td></td><td colspan="1">batteryLevel</td><td>float</td><td>Yes</td><td><b>バッテリーレベル</b><br>ターゲットデバイスのバッテリーレベル。取得できない場合は-1.0を返す。<br>範囲: 0.0〜1.0</td></tr>
        <tr><td colspan="3">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
      "timeStampString" : "20170101123456.789+0900"
    },
    "rr" : {
      "value" : 909.1796875,
      "mderFloat" : "F9E9CF8B",
      "type" : "RR interval",
      "typeCode" : 147240,
      "unit" : "ms",
      "unitCode" : 264338,
      "timeStamp" : 1483241696789,
      "timeStampString" : "20170101123456.789+0900"
    },
    "energy" : {
      "value" : 0,
      "mderFloat" : "01000000",
      "type" : "energy expended",
      "typeCode" : 119,
      "unit" : "Calories",
      "unitCode" : 6784,
      "timeStamp" : 1483241696789,
      "timeStampString" : "20170101123456.789+0900"
    },
    "device" : {
      "productName" : "DUMMY DEVICE",
      "manufacturerName" : "",
      "modelNumber" : "",
      "firmwareRevision" : "",
      "serialNumber" : "",
      "softwareRevision" : "",
      "hardwareRevision" : "",
      "partNumber" : "",
      "protocolRevision" : "",
      "systemId" : "0x0",
      "batteryLevel" : -1
    }
  }
}</pre>

## <a name="put--gotapi-health-onheart">PUT /gotapi/health/onheart</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを開始する。

当該イベントの通知を開始する。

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
        <tr><th colspan="3">物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="3">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="3">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="3">heart</td><td>object</td><td>Yes</td><td><b>心拍数計測結果</b><br>検出値、検出したデバイスの情報を取得する。</td></tr>
        <tr><td></td><td colspan="2">rate</td><td>object</td><td>Yes</td><td><b>心拍数オブジェクト</b><br>心拍数の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>Yes</td><td><b>心拍数</b><br>ターゲットデバイスで測定した心拍数を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>Yes</td><td><b>心拍数のMDER Float値</b><br>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>Yes</td><td><b>心拍数のタイプ</b><br>この値が「heart rate」であることを表す文字列を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>Yes</td><td><b>心拍数のオブジェクトのタイプのコード</b><br>「147842」という「heart rate」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>Yes</td><td><b>心拍数の単位</b><br>「beat per min」のように人間がわかるように単位を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>Yes</td><td><b>心拍数の単位コード</b><br>「264864」という「beat per min」を意味するコードを返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>心拍数のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>Yes</td><td><b>心拍数のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">rr</td><td>object</td><td>No</td><td><b>RR間隔オブジェクト</b><br>RR間隔値の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>RR間隔値</b><br>ターゲットデバイスで測定したRR間隔を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>No</td><td><b>RR間隔のMDER Float値</b><br>RR間隔値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>RR間隔のタイプ</b><br>RR間隔を表す「RR interval」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>No</td><td><b>RR間隔のオブジェクトのタイプのコード</b><br>RR間隔を表す「147240」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>No</td><td><b>RR間隔の単位</b><br>RR間隔の単位を表す「ms」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>No</td><td><b>RR間隔の単位コード</b><br>RR間隔の単位であるmsを表す「264338」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>No</td><td><b>RR間隔のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>No</td><td><b>RR間隔のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">energy</td><td>object</td><td>No</td><td><b>消費エネルギーオブジェクト</b><br>消費エネルギーの情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">value</td><td>integer</td><td>No</td><td><b>消費エネルギー</b><br>ターゲットデバイスで測定した消費エネルギー値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">mderFloat</td><td>string</td><td>No</td><td><b>消費エネルギーのMDER Float値</b><br>消費エネルギー値のMDERFloat値を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">type</td><td>string</td><td>No</td><td><b>消費エネルギーのタイプ</b><br>消費エネルギー値を表す「energy expended」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">typeCode</td><td>string</td><td>No</td><td><b>消費エネルギーのタイプコード</b><br>消費エネルギー値を表す「119」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unit</td><td>string</td><td>No</td><td><b>消費エネルギーの単位</b><br>消費エネルギー値の単位を表す「Calories」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">unitCode</td><td>string</td><td>No</td><td><b>消費エネルギーの単位コード</b><br>消費エネルギー値の単位であるCaloriesを表す「6784」を返す。取得できない場合は、空文字を返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStamp</td><td>long</td><td>No</td><td><b>消費エネルギーのタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td></td><td colspan="1">timeStampString</td><td>string</td><td>No</td><td><b>消費エネルギーのタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td></td><td colspan="2">device</td><td>object</td><td>Yes</td><td><b>デバイスオブジェクト</b><br>健康機器の情報を持つ。</td></tr>
        <tr><td></td><td></td><td colspan="1">productName</td><td>string</td><td>Yes</td><td><b>プロダクト名</b><br>ターゲットデバイスの製品名。取得できない時は任意のアルゴリズムでデバイス名を生成。</td></tr>
        <tr><td></td><td></td><td colspan="1">manufacturerName</td><td>string</td><td>Yes</td><td><b>メーカ名</b><br>ターゲットデバイスのメーカ名。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">modelNumber</td><td>string</td><td>Yes</td><td><b>モデルの番号</b><br>ターゲットデバイスのモデル番号。取得できない場合は空文字を指定</td></tr>
        <tr><td></td><td></td><td colspan="1">firmwareRevision</td><td>string</td><td>Yes</td><td><b>ファームウェアリビジョン</b><br>ターゲットデバイスのファームウェアリビジョン。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">serialNumber</td><td>string</td><td>Yes</td><td><b>シリアルナンバー</b><br>ターゲットデバイスのシリアル番号。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">softwareRevision</td><td>string</td><td>Yes</td><td><b>ソフトウェアリビジョン</b><br>ターゲットデバイスのソフトウェアリビジョン。取得できない場合は空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">hardwareRevision</td><td>string</td><td>Yes</td><td><b>ハードウェアリビジョン</b><br>ターゲットデバイスのハードウェアリビジョン。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">partNumber</td><td>string</td><td>Yes</td><td><b>パートナンバー</b><br>ターゲットデバイスのパート番号。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">protocolRevision</td><td>string</td><td>Yes</td><td><b>プロトコルリビジョン</b><br>ターゲットデバイスのプロトコルリビジョン。取得できない場合は、空文字を指定。</td></tr>
        <tr><td></td><td></td><td colspan="1">systemId</td><td>string</td><td>Yes</td><td><b>システムID</b><br>ターゲットデバイスのシステムID。16進数。取得できない場合は「0x0」。</td></tr>
        <tr><td></td><td></td><td colspan="1">batteryLevel</td><td>float</td><td>Yes</td><td><b>バッテリーレベル</b><br>ターゲットデバイスのバッテリーレベル。取得できない場合は-1.0を返す。<br>範囲: 0.0〜1.0</td></tr>
        <tr><td colspan="3">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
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
      "timeStampString" : "20170101123456.789+0900"
    },
    "rr" : {
      "value" : 909.1796875,
      "mderFloat" : "F9E9CF8B",
      "type" : "RR interval",
      "typeCode" : 147240,
      "unit" : "ms",
      "unitCode" : 264338,
      "timeStamp" : 1483241696789,
      "timeStampString" : "20170101123456.789+0900"
    },
    "energy" : {
      "value" : 0,
      "mderFloat" : "01000000",
      "type" : "energy expended",
      "typeCode" : 119,
      "unit" : "Calories",
      "unitCode" : 6784,
      "timeStamp" : 1483241696789,
      "timeStampString" : "20170101123456.789+0900"
    },
    "device" : {
      "productName" : "DUMMY DEVICE",
      "manufacturerName" : "",
      "modelNumber" : "",
      "firmwareRevision" : "",
      "serialNumber" : "",
      "softwareRevision" : "",
      "hardwareRevision" : "",
      "partNumber" : "",
      "protocolRevision" : "",
      "systemId" : "0x0",
      "batteryLevel" : -1
    }
  }
}</pre>

## <a name="delete--gotapi-health-onheart">DELETE /gotapi/health/onheart</a>

### 種別
event

### 概要
デバイスの心拍数計測通知イベントを停止する。

当該イベントの通知を停止する。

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
