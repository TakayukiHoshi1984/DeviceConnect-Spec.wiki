## 概要
Local OAuthのクライアントを操作する機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapiauthorizationaccesstoken">GET /gotapi/authorization/accessToken</a></td><td>DeviceConnectManagerにLocal OAuthを行うためのアクセストークンの作成要求を行う。</td></tr>
        <tr><td><a href="#get-gotapiauthorizationgrant">GET /gotapi/authorization/grant</a></td><td>Device Connect ManagerにLocal OAuthを行うためのクライアントの作成要求を行う。</td></tr>
    </tbody>
</table>


## <a id="get-gotapiauthorizationaccesstoken">GET /gotapi/authorization/accessToken</a>

### 種別
one-shot

### 概要
DeviceConnectManagerにLocal OAuthを行うためのアクセストークンの作成要求を行う。

各プロファイルにアクセスするためには、このAPIで作成したアクセストークンが必要になる。<br> また、アクセストークンには有効期限が存在するので、 有効期限が切れた場合には再度アクセストークンを作成し直す必要がある。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>clientId</td><td>string</td><td>Yes</td><td>クライアントID。 Authorization Create Client APIで取得したclientIdを使用する。</td></tr>
        <tr><td>applicationName</td><td>string</td><td>Yes</td><td>アプリケーション名。承認確認画面に表示するアプリケーション名を指定する。<br> 例:「Twitterイベントプラグイン」と指定した場合は、 「TwitterイベントプラグインがdConnectにアクセスする許可をしますか？」と 確認メッセージが表示される。</td></tr>
        <tr><td>scope</td><td>array(string)</td><td>Yes</td><td>スコープ。使用するプロファイルの一覧をカンマ区切りで定義する。<br> 例)file,notification,vibration'</td></tr>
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
        <tr><td colspan="2">アクセストークン</td><td>accessToken</td><td>string</td><td>Yes</td><td>各プロファイルにアクセスする場合に必要になる。</td></tr>
        <tr><td colspan="2">失効日時</td><td>expire</td><td>float</td><td>Yes</td><td>スコープ毎のアクセストークンの失効時刻のうち、直近の時刻(UNIX時間)。</td></tr>
        <tr><td colspan="2">スコープ配列</td><td>scopes</td><td>array(object)</td><td>Yes</td><td>スコープの有効期限一覧を格納する配列。</td></tr>
        <tr><td></td><td colspan="1">スコープ</td><td>scope</td><td>string</td><td>Yes</td><td>スコープのプロファイル名。</td></tr>
        <tr><td></td><td colspan="1">スコープの有効期限</td><td>expirePeriod</td><td>float</td><td>Yes</td><td>アクセストークンの有効期限。スコープ毎に設定されている。<br> アクセストークンが作成されてから使用できる間の時間(秒)を返す。<br> この時間を過ぎるとアクセストークンが使用できなくなる。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "accessToken" : "0a93ac0aade4e046ed63eb24d1172f5f35c88ca60daa901547c28d5827cb418a5de1d7c5f9e62405",
  "scopes" : [ {
    "scope" : "file",
    "expirePeriod" : 15552000
  }, {
    "scope" : "creditcard",
    "expirePeriod" : 0
  } ],
  "expire" : 1431856940275
}</pre>

## <a id="get-gotapiauthorizationgrant">GET /gotapi/authorization/grant</a>

### 種別
one-shot

### 概要
Device Connect ManagerにLocal OAuthを行うためのクライアントの作成要求を行う。

同じオリジンから送信された場合には、以前のクライアントを削除して新たにクライアントを作成する。<br> それに伴い、クライアントに紐づいていたアクセストークンもすべて破棄される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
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
        <tr><td colspan="1">クライアントID</td><td>clientId</td><td>string</td><td>Yes</td><td>クライアントを識別するためのID。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "clientId" : "d94da8f1-3826-4ed5-a729-2d9499e842c9"
}</pre>
