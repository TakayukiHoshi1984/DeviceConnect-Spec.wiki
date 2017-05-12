## 概要
デバイスの姿勢推定のイベントを通知するための機能。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get--gotapi-poseestimation-onposeestimation">GET /gotapi/poseEstimation/onPoseEstimation</a></td><td>デバイスの姿勢推定計測イベントを取得する。</td></tr>
        <tr><td><a href="#put--gotapi-poseestimation-onposeestimation">PUT /gotapi/poseEstimation/onPoseEstimation</a></td><td>デバイスの姿勢推定計測イベントを開始する。</td></tr>
        <tr><td><a href="#delete--gotapi-poseestimation-onposeestimation">DELETE /gotapi/poseEstimation/onPoseEstimation</a></td><td>デバイスの姿勢推定計測イベントを停止する。</td></tr>
    </tbody>
</table>


## <a name="get--gotapi-poseestimation-onposeestimation">GET /gotapi/poseEstimation/onPoseEstimation</a>

### 種別
one-shot

### 概要
デバイスの姿勢推定計測イベントを取得する。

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
        <tr><td colspan="2">product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">pose</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">state</td><td>string</td><td>Yes</td><td><b>姿勢状態</b><br>ターゲットデバイスによって測定された姿勢状態を返す。<br><ul><li>Forward:前屈</li><li>Backward:後屈</li><li>Rightside:右傾き</li><li>Leftside:左傾き</li><li>FaceUp:仰向け</li><li>FaceLeft:左向き</li><li>FaceDown:うつ伏せ</li><li>FaceRight:右向き</li><li>Standing:直立</li></ul></td></tr>
        <tr><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>姿勢推定のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">timeStampString</td><td>long</td><td>Yes</td><td><b>姿勢推定のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td colspan="2">hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "pose" : {
    "state" : "FaceUp",
    "timeStamp" : 1483241696789,
    "timeStampString" : "20170101123456.789+0900"
  }
}</pre>

## <a name="put--gotapi-poseestimation-onposeestimation">PUT /gotapi/poseEstimation/onPoseEstimation</a>

### 種別
event

### 概要
デバイスの姿勢推定計測イベントを開始する。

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
        <tr><td colspan="2">attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">serviceId</td><td>string</td><td>Yes</td><td>0:正常応答<br>0以外:異常応答</td></tr>
        <tr><td colspan="2">interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">pose</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">state</td><td>string</td><td>Yes</td><td><b>姿勢状態</b><br>ターゲットデバイスによって測定された姿勢状態を返す。<br><ul><li>Forward:前屈</li><li>Backward:後屈</li><li>Rightside:右傾き</li><li>Leftside:左傾き</li><li>FaceUp:仰向け</li><li>FaceLeft:左向き</li><li>FaceDown:うつ伏せ</li><li>FaceRight:右向き</li><li>Standing:直立</li></ul></td></tr>
        <tr><td></td><td colspan="1">timeStamp</td><td>long</td><td>Yes</td><td><b>姿勢推定のタイムスタンプ</b><br>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">timeStampString</td><td>long</td><td>Yes</td><td><b>姿勢推定のタイムスタンプ文字列</b><br>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td></tr>
        <tr><td colspan="2">profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "poseestimation",
  "attribute" : "onposeestimation",
  "pose" : {
    "state" : "FaceUp",
    "timeStamp" : 1483241696789,
    "timeStampString" : "20170101123456.789+0900"
  }
}</pre>

## <a name="delete--gotapi-poseestimation-onposeestimation">DELETE /gotapi/poseEstimation/onPoseEstimation</a>

### 種別
event

### 概要
デバイスの姿勢推定計測イベントを停止する。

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
