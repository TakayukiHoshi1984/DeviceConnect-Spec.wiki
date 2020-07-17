## 概要
周辺機器からスマートフォンの通話機能もしくは通話操作機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#post-gotapiphoneacceptcall">POST /gotapi/phone/acceptCall</a></td><td>スマートフォンに対して着信応答をリクエストする。</td></tr>
        <tr><td><a href="#post-gotapiphonecall">POST /gotapi/phone/call</a></td><td>スマートフォンに対して電話発信をリクエストする。</td></tr>
        <tr><td><a href="#get-gotapiphonecallstate">GET /gotapi/phone/callState</a></td><td>現在の通話状態を取得する。</td></tr>
        <tr><td><a href="#post-gotapiphoneendcall">POST /gotapi/phone/endCall</a></td><td>スマートフォンに対して通話終了をリクエストする。</td></tr>
        <tr><td><a href="#get-gotapiphoneoncallstatechange">GET /gotapi/phone/onCallStateChange</a></td><td>通話状態の変更通知イベントのキャッシュを取得する。</td></tr>
        <tr><td><a href="#put-gotapiphoneoncallstatechange">PUT /gotapi/phone/onCallStateChange</a></td><td>通話状態の変更通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapiphoneoncallstatechange">DELETE /gotapi/phone/onCallStateChange</a></td><td>通話状態の変更通知イベントを停止する。</td></tr>
        <tr><td><a href="#get-gotapiphoneonconnect">GET /gotapi/phone/onConnect</a></td><td>スマートフォンに対して行った電話発信リクエストによるスマートフォン上での通話の開始、 通話の失敗、通話の終了状態を、周辺機器に通知するイベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapiphoneonconnect">PUT /gotapi/phone/onConnect</a></td><td>スマートフォンに対して行った電話発信リクエストによるスマートフォン上での通話の開始、 通話の失敗、通話の終了状態を、周辺機器に通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapiphoneonconnect">DELETE /gotapi/phone/onConnect</a></td><td>スマートフォンに対して行った電話発信要求によるスマートフォン上での通話の開始、 通話の失敗、通話の終了状態を、周辺機器に通知するイベントを停止する。</td></tr>
        <tr><td><a href="#post-gotapiphonerejectcall">POST /gotapi/phone/rejectCall</a></td><td>スマートフォンに対して着信拒否をリクエストする。</td></tr>
        <tr><td><a href="#put-gotapiphoneset">PUT /gotapi/phone/set</a></td><td>スマートフォンに対して電話に関する設定項目(サイレント・マナー・音あり) の設定をリクエストする。</td></tr>
    </tbody>
</table>


## <a id="post-gotapiphoneacceptcall">POST /gotapi/phone/acceptCall</a>

### 種別
one-shot

### 概要
スマートフォンに対して着信応答をリクエストする。

国際電話の対応、SIMカードによる制限などについては、 デバイスプラグイン側の仕様に任せるものとする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>phoneNumber</td><td>string</td><td>No</td><td>発信元の電話番号。<br> onCallStateChange イベントで受信した電話番号をそのまま指定すること。</td></tr>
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

## <a id="post-gotapiphonecall">POST /gotapi/phone/call</a>

### 種別
one-shot

### 概要
スマートフォンに対して電話発信をリクエストする。

国際電話の対応、SIMカードによる制限などについては、 デバイスプラグイン側の仕様に任せるものとする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>phoneNumber</td><td>string</td><td>Yes</td><td>電話番号。電話番号を示す文字列。文字には数字の0〜9のみを使用可能。<br> 長さは11桁または13桁のいずれかとする。11桁は国内電話、13桁は国際電話として扱う。</td></tr>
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

## <a id="get-gotapiphonecallstate">GET /gotapi/phone/callState</a>

### 種別
one-shot

### 概要
現在の通話状態を取得する。

現在の通話状態に変化がない場合は、 プラグイン側でキャッシュしている最新の通話状態を1つ取得する。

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
        <tr><td colspan="1">通話状態</td><td>state</td><td>string</td><td>Yes</td><td>相手先との通話の状態を示す。 <table>
 <tr><th>ringing</th><td>着信中</td></tr>
 <tr><th>dialing</th><td>発信中</td></tr>
 <tr><th>active</th><td>通話中</td></tr>
 <tr><th>on-hold</th><td>保留中</td></tr>
 <tr><th>standby</th><td>待受中</td></tr>
 </table></td></tr>
        <tr><td colspan="1">電話番号</td><td>phoneNumber</td><td>string</td><td>Yes</td><td>相手先の電話番号。数字以外の記号は含めない。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "state" : "ringing",
  "phoneNumber" : "090XXXXXXXX"
}</pre>

## <a id="post-gotapiphoneendcall">POST /gotapi/phone/endCall</a>

### 種別
one-shot

### 概要
スマートフォンに対して通話終了をリクエストする。

国際電話の対応、SIMカードによる制限などについては、 デバイスプラグイン側の仕様に任せるものとする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>phoneNumber</td><td>string</td><td>No</td><td>発信元の電話番号。<br> onCallStateChange イベントで受信した電話番号をそのまま指定すること。</td></tr>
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

## <a id="get-gotapiphoneoncallstatechange">GET /gotapi/phone/onCallStateChange</a>

### 種別
one-shot

### 概要
通話状態の変更通知イベントのキャッシュを取得する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">通話状態</td><td>state</td><td>string</td><td>Yes</td><td>相手先との通話の状態を示す。 <table>
 <tr><th>ringing</th><td>着信中</td></tr>
 <tr><th>dialing</th><td>発信中</td></tr>
 <tr><th>active</th><td>通話中</td></tr>
 <tr><th>on-hold</th><td>保留中</td></tr>
 <tr><th>standby</th><td>待受中</td></tr>
 </table></td></tr>
        <tr><td colspan="1">電話番号</td><td>phoneNumber</td><td>string</td><td>Yes</td><td>相手先の電話番号。数字以外の記号は含めない。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "state" : "ringing",
  "phoneNumber" : "090XXXXXXXX"
}</pre>

## <a id="put-gotapiphoneoncallstatechange">PUT /gotapi/phone/onCallStateChange</a>

### 種別
event

### 概要
通話状態の変更通知イベントを開始する。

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

### イベント
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="1">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="1">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="1">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="1">通話状態</td><td>state</td><td>string</td><td>Yes</td><td>相手先との通話の状態を示す。 <table>
 <tr><th>ringing</th><td>着信中</td></tr>
 <tr><th>dialing</th><td>発信中</td></tr>
 <tr><th>active</th><td>通話中</td></tr>
 <tr><th>on-hold</th><td>保留中</td></tr>
 <tr><th>standby</th><td>待受中</td></tr>
 </table></td></tr>
        <tr><td colspan="1">電話番号</td><td>phoneNumber</td><td>string</td><td>Yes</td><td>相手先の電話番号。数字以外の記号は含めない。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "phone",
  "attribute" : "onconnect",
  "state" : "ringing",
  "phoneNumber" : "090XXXXXXXX"
}</pre>

## <a id="delete-gotapiphoneoncallstatechange">DELETE /gotapi/phone/onCallStateChange</a>

### 種別
event

### 概要
通話状態の変更通知イベントを停止する。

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

## <a id="get-gotapiphoneonconnect">GET /gotapi/phone/onConnect</a>

### 種別
one-shot

### 概要
スマートフォンに対して行った電話発信リクエストによるスマートフォン上での通話の開始、 通話の失敗、通話の終了状態を、周辺機器に通知するイベントを取得する。

現在の通話状態に変化がない場合は、 プラグイン側でキャッシュしている最新の通話状態を1つ取得する。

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
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。 アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">電話機能の状態</td><td>phoneStatus</td><td>object</td><td>Yes</td><td>電話機能の状態を保持するオブジェクト。 特定の相手先との通話状態の変化を通知する。</td></tr>
        <tr><td></td><td colspan="1">電話番号</td><td>phoneNumber</td><td>string</td><td>Yes</td><td>相手先の電話番号を示す文字列。文字には数字の0〜9のみを使用可能。 長さは11桁または13桁のいずれかとする。 11桁は国内電話、13桁は国際電話として扱う。</td></tr>
        <tr><td></td><td colspan="1">通話状態</td><td>state</td><td>float</td><td>Yes</td><td>通話状態を示す定数。<br> 0: 通話開始<br> 1: 通話失敗<br> 2: 通話終了</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "phoneStatus" : {
    "phoneNumber" : 2739128,
    "state" : 2
  }
}</pre>

## <a id="put-gotapiphoneonconnect">PUT /gotapi/phone/onConnect</a>

### 種別
event

### 概要
スマートフォンに対して行った電話発信リクエストによるスマートフォン上での通話の開始、 通話の失敗、通話の終了状態を、周辺機器に通知するイベントを開始する。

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

### イベント
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="2">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="2">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="2">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
        <tr><td colspan="2">電話機能の状態</td><td>phoneStatus</td><td>object</td><td>Yes</td><td>電話機能の状態を保持するオブジェクト。 特定の相手先との通話状態の変化を通知する。</td></tr>
        <tr><td></td><td colspan="1">電話番号</td><td>phoneNumber</td><td>string</td><td>Yes</td><td>相手先の電話番号を示す文字列。文字には数字の0〜9のみを使用可能。 長さは11桁または13桁のいずれかとする。 11桁は国内電話、13桁は国際電話として扱う。</td></tr>
        <tr><td></td><td colspan="1">通話状態</td><td>state</td><td>float</td><td>Yes</td><td>通話状態を示す定数。<br> 0: 通話開始<br> 1: 通話失敗<br> 2: 通話終了</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "phone",
  "attribute" : "onconnect",
  "phoneStatus" : {
    "phoneNumber" : 2739128,
    "state" : 2
  }
}</pre>

## <a id="delete-gotapiphoneonconnect">DELETE /gotapi/phone/onConnect</a>

### 種別
event

### 概要
スマートフォンに対して行った電話発信要求によるスマートフォン上での通話の開始、 通話の失敗、通話の終了状態を、周辺機器に通知するイベントを停止する。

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

## <a id="post-gotapiphonerejectcall">POST /gotapi/phone/rejectCall</a>

### 種別
one-shot

### 概要
スマートフォンに対して着信拒否をリクエストする。

国際電話の対応、SIMカードによる制限などについては、 デバイスプラグイン側の仕様に任せるものとする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>phoneNumber</td><td>string</td><td>No</td><td>発信元の電話番号。<br> onCallStateChange イベントで受信した電話番号をそのまま指定すること。</td></tr>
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

## <a id="put-gotapiphoneset">PUT /gotapi/phone/set</a>

### 種別
one-shot

### 概要
スマートフォンに対して電話に関する設定項目(サイレント・マナー・音あり) の設定をリクエストする。

スマートフォンのOSバージョンによっては、設定項目の挙動に違いがでる場合がある。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>mode</td><td>integer</td><td>Yes</td><td>電話のモード。電話のモードを指定<br> 0:サイレント<br> 1:マナー<br> 2:音あり</td></tr>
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
