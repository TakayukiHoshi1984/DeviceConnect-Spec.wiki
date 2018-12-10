## 概要
スマートデバイス上のメディアの再生状態の変更要求を通知するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapimediaplayermedia">GET /gotapi/mediaPlayer/media</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の情報を取得する。</td></tr>
        <tr><td><a href="#put-gotapimediaplayermedia">PUT /gotapi/mediaPlayer/media</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）を変更する。</td></tr>
        <tr><td><a href="#get-gotapimediaplayermedialist">GET /gotapi/mediaPlayer/mediaList</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の一覧を取得する。</td></tr>
        <tr><td><a href="#get-gotapimediaplayermute">GET /gotapi/mediaPlayer/mute</a></td><td>スマートデバイスのメディアプレイヤー再生音量のミュート状態を取得する。</td></tr>
        <tr><td><a href="#put-gotapimediaplayermute">PUT /gotapi/mediaPlayer/mute</a></td><td>スマートデバイスのメディアプレイヤー再生音量のミュートを有効にする。</td></tr>
        <tr><td><a href="#delete-gotapimediaplayermute">DELETE /gotapi/mediaPlayer/mute</a></td><td>スマートデバイスのメディアプレイヤー再生音量のミュートを解除する。</td></tr>
        <tr><td><a href="#get-gotapimediaplayeronstatuschange">GET /gotapi/mediaPlayer/onStatusChange</a></td><td>スマートデバイスのコンテンツ再生状態の変化（音声または映像の再生・一時停止・ミュート、再生コンテンツ変更、音量変更）通知イベントを取得する。</td></tr>
        <tr><td><a href="#put-gotapimediaplayeronstatuschange">PUT /gotapi/mediaPlayer/onStatusChange</a></td><td>スマートデバイスのコンテンツ再生状態の変化（音声または映像の再生・一時停止・ミュート、再生コンテンツ変更、音量変更）通知イベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapimediaplayeronstatuschange">DELETE /gotapi/mediaPlayer/onStatusChange</a></td><td>スマートデバイスのコンテンツ再生状態の変化（音声または映像の再生・一時停止・ミュート、再生コンテンツ変更、音量変更）通知イベントを停止する。</td></tr>
        <tr><td><a href="#put-gotapimediaplayerpause">PUT /gotapi/mediaPlayer/pause</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を一時停止に変更する。</td></tr>
        <tr><td><a href="#put-gotapimediaplayerplay">PUT /gotapi/mediaPlayer/play</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を再生中に変更する。</td></tr>
        <tr><td><a href="#get-gotapimediaplayerplaystatus">GET /gotapi/mediaPlayer/playStatus</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態（音声・映像の再生・一時停止・ミュート）を取得する。</td></tr>
        <tr><td><a href="#put-gotapimediaplayerresume">PUT /gotapi/mediaPlayer/resume</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を再生中に変更する。</td></tr>
        <tr><td><a href="#get-gotapimediaplayerseek">GET /gotapi/mediaPlayer/seek</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生位置を取得する。</td></tr>
        <tr><td><a href="#put-gotapimediaplayerseek">PUT /gotapi/mediaPlayer/seek</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生位置を変更する。</td></tr>
        <tr><td><a href="#put-gotapimediaplayerstop">PUT /gotapi/mediaPlayer/stop</a></td><td>スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を停止に変更する。</td></tr>
        <tr><td><a href="#get-gotapimediaplayervolume">GET /gotapi/mediaPlayer/volume</a></td><td>スマートデバイスのメディアプレイヤーの再生音量を取得する。</td></tr>
        <tr><td><a href="#put-gotapimediaplayervolume">PUT /gotapi/mediaPlayer/volume</a></td><td>スマートデバイスのメディアプレイヤーの再生音量を変更する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapimediaplayermedia">GET /gotapi/mediaPlayer/media</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の情報を取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>mediaId</td><td>string</td><td>Yes</td><td>メディアID。メディアを識別するID。メディアIDは同プロファイルのMediaList APIで取得する。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="2">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">MimeType</td><td>mimeType</td><td>string</td><td>No</td><td>録画・録音する際のエンコードするMimeType。</td></tr>
        <tr><td colspan="2">タイトル名</td><td>title</td><td>string</td><td>No</td><td>楽曲名や動画名等。</td></tr>
        <tr><td colspan="2">タイプ名</td><td>type</td><td>string</td><td>No</td><td>タイトルの種別。「Music」（楽曲名）、「Movie」（動画名）など。</td></tr>
        <tr><td colspan="2">言語</td><td>language</td><td>string</td><td>No</td><td>言語。BCP47で定義されている文字列を設定する。(例)「ja」「en-us」。</td></tr>
        <tr><td colspan="2">説明文</td><td>description</td><td>string</td><td>No</td><td>内容についての説明。</td></tr>
        <tr><td colspan="2">画像URI</td><td>imageUri</td><td>string</td><td>No</td><td>アルバムカバーや動画サムネイルなどの画像へのURI。</td></tr>
        <tr><td colspan="2">曲の長さ</td><td>duration</td><td>float</td><td>Yes</td><td>秒単位。</td></tr>
        <tr><td colspan="2">制作者情報</td><td>creators</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td colspan="1">制作者名</td><td>creator</td><td>string</td><td>Yes</td><td>制作を行った個人や法人の名称（楽曲のアーティスト名、動画の制作監督名、配給会社名など）。</td></tr>
        <tr><td></td><td colspan="1">役割</td><td>role</td><td>float</td><td>Yes</td><td>制作者の役割。「Artist」アーティスト名。「Lyrics」作詞者名。「Composer」作曲者名。「Film distributer」映画配給会社名。※上記以外の文字列を自由に設定してもよい。※W3Cでは明確な定義が無い。</td></tr>
        <tr><td colspan="2">キーワード</td><td>keywords</td><td>array(string)</td><td>No</td><td>内容についての各種キーワードをstring配列で返す。</td></tr>
        <tr><td colspan="2">ジャンル</td><td>genres</td><td>array(string)</td><td>No</td><td>ジャンルをstring配列で返す。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "mediaId" : "1234",
  "mimeType" : "audio/mpeg",
  "title" : "Test Music 1",
  "type" : "Music",
  "language" : "ja",
  "description" : "",
  "imageUri" : "",
  "duration" : 100,
  "creators" : [ {
    "creator" : "Tester 1",
    "role" : "Artist"
  }, {
    "creator" : "Tester 1",
    "role" : "Composer"
  } ],
  "keywords" : [ "Test1", "Sample" ],
  "genres" : [ "J-POP", "Sample" ]
}</pre>

## <a id="put-gotapimediaplayermedia">PUT /gotapi/mediaPlayer/media</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）を変更する。

メディア再生中にmediaIdを再指定した場合は、新たに指定されたメディアの再生が始まる事とする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>mediaId</td><td>string</td><td>Yes</td><td>メディアID。メディアを識別するID。メディアIDは同プロファイルのMediaList APIで取得する。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapimediaplayermedialist">GET /gotapi/mediaPlayer/mediaList</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の一覧を取得する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>mediaId</td><td>string</td><td>No</td><td>メディアID。メディアを識別するID。メディアIDは同プロファイルのMediaList APIで取得する。</td></tr>
        <tr><td>query</td><td>string</td><td>No</td><td>検索する文字列。部分一致検索を行い、一致対象はレスポンスパラメータのタイトル名（title）、制作者名（creators/creator）。</td></tr>
        <tr><td>mimeType</td><td>string</td><td>No</td><td>MimeType。情報を取得するファイルの種別ごとに区切りたい場合は、mimeTypeを指定する 例)video%2F</td></tr>
        <tr><td>order</td><td>array(string)</td><td>No</td><td>検索結果の並び順。検索結果の並び順。辞書順ソートの基準にするレスポンスパラメータの物理名と昇順・降順をカンマ区切りで指定する。物理名を最初に指定し、次に昇順はascを、降順はdescを指定する。省略時は、order=title,ascをしたのと同等となる。例)duration,asc</td></tr>
        <tr><td>offset</td><td>integer</td><td>No</td><td>一覧の開始エントリ位置オフセット。全検索結果エントリの内、取得する一覧の開始エントリの位置を指定する。省略時は全検索結果の先頭エントリからの取得となり、offset=0と同義。レスポンスパラメータの count と併用して、検索結果のページングを実現する。</td></tr>
        <tr><td>limit</td><td>integer</td><td>No</td><td>一覧エントリ数の上限。取得する一覧のエントリ数の上限。省略もしくは0が指定された場合、全検索結果エントリを返却する。レスポンスパラメータの count と併用して、検索結果のページングを実現する。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="3">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="3">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="3">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="3">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="3">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="3">全検索結果の件数</td><td>count</td><td>integer</td><td>Yes</td><td>全検索結果の件数。リクエストパラメータの offset および limit と併用して、検索結果のページングを実現する。</td></tr>
        <tr><td colspan="3">検索にヒットしたメディアの情報</td><td>media</td><td>array(object)</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="2">メディアID</td><td>mediaId</td><td>string</td><td>Yes</td><td>メディアを識別するID。</td></tr>
        <tr><td></td><td colspan="2">MimeType</td><td>mimeType</td><td>string</td><td>No</td><td>録画・録音する際のエンコードするMimeType。</td></tr>
        <tr><td></td><td colspan="2">タイトル名</td><td>title</td><td>string</td><td>No</td><td>楽曲名や動画名等。</td></tr>
        <tr><td></td><td colspan="2">タイプ名</td><td>type</td><td>string</td><td>No</td><td>タイトルの種別。「Music」（楽曲名）、「Movie」（動画名）など。</td></tr>
        <tr><td></td><td colspan="2">言語</td><td>language</td><td>string</td><td>No</td><td>言語。BCP47で定義されている文字列を設定する。(例)「ja」「en-us」。</td></tr>
        <tr><td></td><td colspan="2">説明文</td><td>description</td><td>string</td><td>No</td><td>内容についての説明。</td></tr>
        <tr><td></td><td colspan="2">画像URI</td><td>imageUri</td><td>string</td><td>No</td><td>アルバムカバーや動画サムネイルなどの画像へのURI。</td></tr>
        <tr><td></td><td colspan="2">曲の長さ</td><td>duration</td><td>float</td><td>No</td><td>秒単位。</td></tr>
        <tr><td></td><td colspan="2">制作者情報</td><td>creators</td><td>object</td><td>No</td><td></td></tr>
        <tr><td></td><td></td><td colspan="1">制作者名</td><td>creator</td><td>string</td><td>Yes</td><td>制作を行った個人や法人の名称（楽曲のアーティスト名、動画の制作監督名、配給会社名など）。</td></tr>
        <tr><td></td><td></td><td colspan="1">役割</td><td>role</td><td>float</td><td>Yes</td><td>制作者の役割。「Artist」アーティスト名。「Lyrics」作詞者名。「Composer」作曲者名。「Film distributer」映画配給会社名。※上記以外の文字列を自由に設定してもよい。※W3Cでは明確な定義が無い。</td></tr>
        <tr><td></td><td colspan="2">キーワード</td><td>keywords</td><td>array(string)</td><td>No</td><td>内容についての各種キーワードをstring配列で返す。</td></tr>
        <tr><td></td><td colspan="2">ジャンル</td><td>genres</td><td>array(string)</td><td>No</td><td>ジャンルをstring配列で返す。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "count" : 3,
  "media" : [ {
    "mediaId" : "1234",
    "mimeType" : "audio/mpeg",
    "title" : "Test Music 1",
    "type" : "Music",
    "language" : "ja",
    "description" : "",
    "imageUri" : "",
    "duration" : 100,
    "creators" : [ {
      "creator" : "Tester 1",
      "role" : "Artist"
    }, {
      "creator" : "Tester 1",
      "role" : "Composer"
    } ],
    "keywords" : [ "Test1", "Sample" ],
    "genres" : [ "J-POP", "Sample" ]
  }, {
    "mediaId" : "2345",
    "mimeType" : "audio/mpeg",
    "title" : "Test Music 2",
    "type" : "Music",
    "language" : "ja",
    "description" : "",
    "imageUri" : "",
    "duration" : 200,
    "creators" : [ {
      "creator" : "Tester 2",
      "role" : "Artist"
    }, {
      "creator" : "Tester 2",
      "role" : "Composer"
    } ],
    "keywords" : [ "Test 2", "Sample" ],
    "genres" : [ "J-POP", "Sample" ]
  }, {
    "mediaId" : "3456",
    "mimeType" : "audio/mpeg",
    "title" : "Test Music 3",
    "type" : "Music",
    "language" : "ja",
    "description" : "",
    "imageUri" : "",
    "duration" : 300,
    "creators" : [ {
      "creator" : "Tester 3",
      "role" : "Artist"
    }, {
      "creator" : "Tester 3",
      "role" : "Composer"
    } ],
    "keywords" : [ "Test 3", "Sample" ],
    "genres" : [ "J-POP", "Sample" ]
  } ]
}</pre>

## <a id="get-gotapimediaplayermute">GET /gotapi/mediaPlayer/mute</a>

### 種別
one-shot

### 概要
スマートデバイスのメディアプレイヤー再生音量のミュート状態を取得する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">ミュート状態</td><td>mute</td><td>boolean</td><td>Yes</td><td>再生音量のミュート状態を表す。<br>true: ミュート有り<br>false: ミュート無し</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "mute" : false
}</pre>

## <a id="put-gotapimediaplayermute">PUT /gotapi/mediaPlayer/mute</a>

### 種別
one-shot

### 概要
スマートデバイスのメディアプレイヤー再生音量のミュートを有効にする。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="delete-gotapimediaplayermute">DELETE /gotapi/mediaPlayer/mute</a>

### 種別
one-shot

### 概要
スマートデバイスのメディアプレイヤー再生音量のミュートを解除する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapimediaplayeronstatuschange">GET /gotapi/mediaPlayer/onStatusChange</a>

### 種別
one-shot

### 概要
スマートデバイスのコンテンツ再生状態の変化（音声または映像の再生・一時停止・ミュート、再生コンテンツ変更、音量変更）通知イベントを取得する。

再生位置の変化はイベント通知対象ではないが、先述のコンテンツ再生状態の変化通知の際、再生位置が併せて通知される。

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
        <tr><td colspan="2">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="2">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="2">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="2">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="2">Player情報</td><td>mediaPlayer</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">状態</td><td>status</td><td>string</td><td>Yes</td><td>メディアプレイヤーの状態。<br>play : 再生<br>stop : 再生停止<br>mute : ミュート<br>unmute : ミュート解除<br>pause : 一時停止<br>resume : 一時停止解除<br>media : 再生コンテンツ変更<br>volume : 音量変更<br>complete : 再生完了</td></tr>
        <tr><td></td><td colspan="1">メディアID</td><td>mediaId</td><td>string</td><td>Yes</td><td>メディアを識別するID。</td></tr>
        <tr><td></td><td colspan="1">MimeType</td><td>mimeType</td><td>string</td><td>No</td><td>録画・録音が開始されたメディアのMimeType。このタイプで、動画、音声などを識別する。</td></tr>
        <tr><td></td><td colspan="1">再生位置</td><td>pos</td><td>string</td><td>No</td><td>トラックの再生位置を秒単位で返す。</td></tr>
        <tr><td></td><td colspan="1">メディア再生音量</td><td>volume</td><td>string</td><td>No</td><td>メディアの再生音量を0から1の割合で表す。<br>範囲 (0.0 <= volume <= 1.0)</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "mediaplayer",
  "attribute" : "onstatuschange",
  "mediaPlayer" : {
    "status" : "media",
    "mediaId" : "1234",
    "mimeType" : "application/ogg",
    "pos" : 0,
    "volume" : 1
  }
}</pre>

## <a id="put-gotapimediaplayeronstatuschange">PUT /gotapi/mediaPlayer/onStatusChange</a>

### 種別
event

### 概要
スマートデバイスのコンテンツ再生状態の変化（音声または映像の再生・一時停止・ミュート、再生コンテンツ変更、音量変更）通知イベントを開始する。

再生位置の変化はイベント通知対象ではないが、先述のコンテンツ再生状態の変化通知の際、再生位置が併せて通知される。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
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
        <tr><td colspan="2">Player情報</td><td>mediaPlayer</td><td>object</td><td>Yes</td><td></td></tr>
        <tr><td></td><td colspan="1">状態</td><td>status</td><td>string</td><td>Yes</td><td>メディアプレイヤーの状態。<br>play : 再生<br>stop : 再生停止<br>mute : ミュート<br>unmute : ミュート解除<br>pause : 一時停止<br>resume : 一時停止解除<br>media : 再生コンテンツ変更<br>volume : 音量変更<br>complete : 再生完了</td></tr>
        <tr><td></td><td colspan="1">メディアID</td><td>mediaId</td><td>string</td><td>Yes</td><td>メディアを識別するID。</td></tr>
        <tr><td></td><td colspan="1">MimeType</td><td>mimeType</td><td>string</td><td>No</td><td>録画・録音が開始されたメディアのMimeType。このタイプで、動画、音声などを識別する。</td></tr>
        <tr><td></td><td colspan="1">再生位置</td><td>pos</td><td>string</td><td>No</td><td>トラックの再生位置を秒単位で返す。</td></tr>
        <tr><td></td><td colspan="1">メディア再生音量</td><td>volume</td><td>string</td><td>No</td><td>メディアの再生音量を0から1の割合で表す。<br>範囲 (0.0 <= volume <= 1.0)</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.dummyId.localhost.deviceconnect.org",
  "profile" : "mediaplayer",
  "attribute" : "onstatuschange",
  "mediaPlayer" : {
    "status" : "media",
    "mediaId" : "1234",
    "mimeType" : "application/ogg",
    "pos" : 0,
    "volume" : 1
  }
}</pre>

## <a id="delete-gotapimediaplayeronstatuschange">DELETE /gotapi/mediaPlayer/onStatusChange</a>

### 種別
event

### 概要
スマートデバイスのコンテンツ再生状態の変化（音声または映像の再生・一時停止・ミュート、再生コンテンツ変更、音量変更）通知イベントを停止する。

再生位置の変化はイベント通知対象ではないが、先述のコンテンツ再生状態の変化通知の際、再生位置が併せて通知される。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="put-gotapimediaplayerpause">PUT /gotapi/mediaPlayer/pause</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を一時停止に変更する。

再生中のメディアが無い場合はエラーを返却する。再生中以外の状態で呼び出された場合はエラーを返却する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="put-gotapimediaplayerplay">PUT /gotapi/mediaPlayer/play</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を再生中に変更する。

再生中のメディアが無い場合はエラーを返却する。停止状態以外の状態で呼び出された場合はエラーを返却する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapimediaplayerplaystatus">GET /gotapi/mediaPlayer/playStatus</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態（音声・映像の再生・一時停止・ミュート）を取得する。

再生中のメディアが無い場合はエラーを返却する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">再生状態</td><td>status</td><td>string</td><td>Yes</td><td>・play : 再生<br>・stop : 停止<br>・pause : 一時停止</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "status" : "stop"
}</pre>

## <a id="put-gotapimediaplayerresume">PUT /gotapi/mediaPlayer/resume</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を再生中に変更する。

再生中のメディアが無い場合はエラーを返却する。一時停止以外の状態で呼び出された場合はエラーを返却する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapimediaplayerseek">GET /gotapi/mediaPlayer/seek</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生位置を取得する。

再生中のメディアが無い場合はエラーを返却する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">再生位置</td><td>pos</td><td>integer</td><td>Yes</td><td>秒単位。最大値はMedia API（GET）やMediaList APIで取得できるパラメータ duration に相当する。<br>範囲(0 ≤ pos ≤ duration)</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "pos" : 60
}</pre>

## <a id="put-gotapimediaplayerseek">PUT /gotapi/mediaPlayer/seek</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生位置を変更する。

再生中のメディアが無い場合はエラーを返却する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>pos</td><td>long</td><td>Yes</td><td>再生位置。秒単位。最大値はMedia API（GET）やMediaList APIで取得できるパラメータ duration に相当する。<br>範囲(0 ≤ pos ≤ duration)</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="put-gotapimediaplayerstop">PUT /gotapi/mediaPlayer/stop</a>

### 種別
one-shot

### 概要
スマートデバイスの再生コンテンツ（再生対象の音楽、映像）の再生状態を停止に変更する。

再生中のメディアが無い場合はエラーを返却する。再生中以外の状態で呼び出された場合はエラーを返却する。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapimediaplayervolume">GET /gotapi/mediaPlayer/volume</a>

### 種別
one-shot

### 概要
スマートデバイスのメディアプレイヤーの再生音量を取得する。

システム全体の音量を取得したい場合はSettingプロファイルのVolume Setting APIを用いる事。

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
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">設定したいメディア再生音量</td><td>volume</td><td>float</td><td>Yes</td><td>メディアの再生音量を0から1の割合で表す。<br>範囲 (0.0 <= voleme <= 1.0)</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "volume" : 0.25
}</pre>

## <a id="put-gotapimediaplayervolume">PUT /gotapi/mediaPlayer/volume</a>

### 種別
one-shot

### 概要
スマートデバイスのメディアプレイヤーの再生音量を変更する。

システム全体の音量を変更したい場合はSettingプロファイルのVolume Setting APIを用いる事。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>volume</td><td>float</td><td>Yes</td><td>設定したいメディア再生音量。メディアの再生音量を0から1の割合で表す。<br>範囲 (0.0 <= voleme <= 1.0)</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br>0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>
