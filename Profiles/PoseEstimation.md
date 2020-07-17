## 概要
デバイスの姿勢推定のイベントを通知するための機能。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiposeestimationonposeestimation">GET /gotapi/poseEstimation/onPoseEstimation</a></td><td>デバイスの姿勢推定計測イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapiposeestimationonposeestimation">PUT /gotapi/poseEstimation/onPoseEstimation</a></td><td>デバイスの姿勢推定計測イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapiposeestimationonposeestimation">DELETE /gotapi/poseEstimation/onPoseEstimation</a></td><td>デバイスの姿勢推定計測イベントを停止する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiposeestimationonposeestimation">GET /gotapi/poseEstimation/onPoseEstimation</a>

### 種別
one-shot

### 概要
デバイスの姿勢推定計測イベントを取得する。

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
        <tr><td colspan="2">姿勢情報</td><td>pose</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">姿勢状態</td><td>state</td><td>string</td><td>Yes</td><td>ターゲットデバイスによって測定された姿勢状態を返す。<br> <ul> <li>Forward:前屈</li> <li>Backward:後屈</li> <li>Rightside:右傾き</li> <li>Leftside:左傾き</li> <li>FaceUp:仰向け</li> <li>FaceLeft:左向き</li> <li>FaceDown:うつ伏せ</li> <li>FaceRight:右向き</li> <li>Standing:直立</li></ul></td></tr>
        <tr><td></td><td colspan="1">姿勢推定のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">姿勢推定のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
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
    "timeStampString" : "2015-05-17T10:02:20+09:00"
  }
}</pre>

## <a id="put-gotapiposeestimationonposeestimation">PUT /gotapi/poseEstimation/onPoseEstimation</a>

### 種別
event

### 概要
デバイスの姿勢推定計測イベントを開始する。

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
        <tr><td colspan="2">姿勢情報</td><td>pose</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">姿勢状態</td><td>state</td><td>string</td><td>Yes</td><td>ターゲットデバイスによって測定された姿勢状態を返す。<br> <ul> <li>Forward:前屈</li> <li>Backward:後屈</li> <li>Rightside:右傾き</li> <li>Leftside:左傾き</li> <li>FaceUp:仰向け</li> <li>FaceLeft:左向き</li> <li>FaceDown:うつ伏せ</li> <li>FaceRight:右向き</li> <li>Standing:直立</li></ul></td></tr>
        <tr><td></td><td colspan="1">姿勢推定のタイムスタンプ</td><td>timeStamp</td><td>long</td><td>Yes</td><td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td></tr>
        <tr><td></td><td colspan="1">姿勢推定のタイムスタンプ文字列</td><td>timeStampString</td><td>dateTime</td><td>Yes</td><td>タイムスタンプと同じタイムスタンプを RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "poseestimation",
  "attribute" : "onposeestimation",
  "pose" : {
    "state" : "FaceUp",
    "timeStamp" : 1483241696789,
    "timeStampString" : "2015-05-17T10:02:20+09:00"
  }
}</pre>

## <a id="delete-gotapiposeestimationonposeestimation">DELETE /gotapi/poseEstimation/onPoseEstimation</a>

### 種別
event

### 概要
デバイスの姿勢推定計測イベントを停止する。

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
