## 概要
スマートフォンまたは周辺機器から他方のスマートデバイスに対しての ファイルディスクリプタ操作機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#put-gotapifiledescriptorclose">PUT /gotapi/fileDescriptor/close</a></td><td>スマートデバイスのファイルのクローズを要求する。</td></tr>
        <tr><td><a href="#get-gotapifiledescriptoronwatchfile">GET /gotapi/fileDescriptor/onWatchFile</a></td><td>スマートデバイスのファイルの更新時間が変化したことを取得する。</td></tr>
        <tr><td><a href="#put-gotapifiledescriptoronwatchfile">PUT /gotapi/fileDescriptor/onWatchFile</a></td><td>スマートデバイスのファイルの更新時間が変化したことを通知するイベントを開始する。</td></tr>
        <tr><td><a href="#delete-gotapifiledescriptoronwatchfile">DELETE /gotapi/fileDescriptor/onWatchFile</a></td><td>スマートデバイスのファイルの更新時間が変化したことを通知するイベントを登録解除する。</td></tr>
        <tr><td><a href="#get-gotapifiledescriptoropen">GET /gotapi/fileDescriptor/open</a></td><td>スマートデバイスのファイルオープンを要求する。</td></tr>
        <tr><td><a href="#get-gotapifiledescriptorread">GET /gotapi/fileDescriptor/read</a></td><td>スマートデバイスのファイルを指定したサイズ分取得する。</td></tr>
        <tr><td><a href="#put-gotapifiledescriptorwrite">PUT /gotapi/fileDescriptor/write</a></td><td>スマートデバイスのファイルへの書き込みを要求する。</td></tr>
    </tbody>
</table>


## <a id="put-gotapifiledescriptorclose">PUT /gotapi/fileDescriptor/close</a>

### 種別
one-shot

### 概要
スマートデバイスのファイルのクローズを要求する。

ファイルがクローズされるまで、 オープンされたファイルはFileプロファイルなどで参照できない。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>Yes</td><td>ファイルパス。ファイルが存在するパス。<br> ルートはデバイスプラグインごとに異なる。<br> ディレクトリを指定した場合はエラーを返す。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="get-gotapifiledescriptoronwatchfile">GET /gotapi/fileDescriptor/onWatchFile</a>

### 種別
one-shot

### 概要
スマートデバイスのファイルの更新時間が変化したことを取得する。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "file" : {
    "path" : "Test1.png",
    "curr" : "2017-01-01T12:34:56+0900",
    "prev" : "2017-01-01T01:23:45+0900"
  }
}</pre>

## <a id="put-gotapifiledescriptoronwatchfile">PUT /gotapi/fileDescriptor/onWatchFile</a>

### 種別
event

### 概要
スマートデバイスのファイルの更新時間が変化したことを通知するイベントを開始する。

スマートデバイスのファイルへの書き込みが発生した時にイベントが発行される。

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
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">サービスID</td><td>serviceId</td><td>string</td><td>Yes</td><td>イベントを送信したサービスのID</td></tr>
        <tr><td colspan="1">プロファイル名</td><td>profile</td><td>string</td><td>Yes</td><td>プロファイル名。</td></tr>
        <tr><td colspan="1">インターフェース名</td><td>interface</td><td>string</td><td>Yes</td><td>インターフェース名。</td></tr>
        <tr><td colspan="1">アトリビュート名</td><td>attribute</td><td>string</td><td>Yes</td><td>アトリビュート名。</td></tr>
    </tbody>
</table>

### イベントサンプル
<pre>{
  "serviceId" : "Host.exampleId.localhost.deviceconnect.org",
  "profile" : "filedescriptor",
  "attribute" : "onwatchfile",
  "file" : {
    "path" : "/dir/file1.txt",
    "curr" : "2014-05-02 T10:32:10+0900",
    "prev" : "2014-05-01 T10:32:10+0900"
  }
}</pre>

## <a id="delete-gotapifiledescriptoronwatchfile">DELETE /gotapi/fileDescriptor/onWatchFile</a>

### 種別
event

### 概要
スマートデバイスのファイルの更新時間が変化したことを通知するイベントを登録解除する。

スマートデバイスのファイルへの書き込みが発生した時にイベントが発行される。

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
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0"
}</pre>

## <a id="get-gotapifiledescriptoropen">GET /gotapi/fileDescriptor/open</a>

### 種別
one-shot

### 概要
スマートデバイスのファイルオープンを要求する。

ここで使用するpathは、Fileプロファイルで取得できる。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>Yes</td><td>ファイルパス。ファイルが存在するパス。<br> ルートはデバイスプラグインごとに異なる。<br> ディレクトリを指定した場合はエラーを返す。</td></tr>
        <tr><td>flag</td><td>string</td><td>Yes</td><td>フラグ。<br> r : 読み込みのみ<br> rw : 読み込み＆書き込み</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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

## <a id="get-gotapifiledescriptorread">GET /gotapi/fileDescriptor/read</a>

### 種別
one-shot

### 概要
スマートデバイスのファイルを指定したサイズ分取得する。

スマートデバイスのファイルが読み込み完了していない場合には、 再度このAPIを利用して取得を行う。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>Yes</td><td>ファイルパス。ファイルが存在するパス。<br> ルートはデバイスプラグインごとに異なる。<br> ディレクトリを指定した場合はエラーを返す。</td></tr>
        <tr><td>length</td><td>long</td><td>Yes</td><td>読み込みサイズ。一度の読み込みで取得する最大サイズ。<br> length > 0</td></tr>
        <tr><td>position</td><td>long</td><td>No</td><td>読み込み開始位置。読み込みファイルの開始位置を指定する。<br> 省略された場合には、現在ファイルが読み込んでいる位置から読み込む。<br> position >= 0</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
        <tr><td colspan="1">システム名</td><td>product</td><td>string</td><td>Yes</td><td>DeviceConnectシステムの名前。</td></tr>
        <tr><td colspan="1">システムバージョン</td><td>version</td><td>string</td><td>Yes</td><td>DeviceConnectシステムのバージョン名。</td></tr>
        <tr><td colspan="1">署名</td><td>hmac</td><td>string</td><td>No</td><td>レスポンスに対する署名。<br> アプリケーション側から事前にHMACキーを共有されていた場合は必須。</td></tr>
        <tr><td colspan="1">データサイズ</td><td>size</td><td>integer</td><td>Yes</td><td>読み込んだデータのサイズ</td></tr>
        <tr><td colspan="1">データ</td><td>fileData</td><td>string</td><td>Yes</td><td>読み込んだデータをdata URI schemeの形式で設定する</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "size" : 100,
  "fileData" : "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAAHElEQVQI12P4//8/w38GIAXDIBKE0DHxgljNBAAO9TXL0Y4OHwAAAABJRU5ErkJggg=="
}</pre>

## <a id="put-gotapifiledescriptorwrite">PUT /gotapi/fileDescriptor/write</a>

### 種別
one-shot

### 概要
スマートデバイスのファイルへの書き込みを要求する。

スマートデバイスのファイルが書き込み完了していない場合には、 デバイスプラグイン側で書き込みが終わるまで待つこと。 書き込み中の場合はエラーを返し、再度リクエストを出すこと。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>Yes</td><td>ファイルパス。ファイルが存在するパス。<br> ルートはデバイスプラグインごとに異なる。<br> ディレクトリを指定した場合はエラーを返す。</td></tr>
        <tr><td>uri</td><td>string</td><td>No</td><td>URI。dataと同時に省略することはできない。<br> 両方指定した場合はdataが優先され、uriは無視される。</td></tr>
        <tr><td>data</td><td>file</td><td>No</td><td>ファイルのbinary。送信するファイルのbinary。<br> uriと同時に省略することはできない。<br> 両方指定した場合はdataが優先され、uriは無視される。</td></tr>
        <tr><td>position</td><td>long</td><td>No</td><td>ファイルオフセット。<br> ファイルの書き込み開始位置を指定する。<br> 省略された場合には、現在ファイルが書き込んでいる位置から書き込む。</td></tr>
    </tbody>
</table>

### レスポンス
<table>
    <tbody>
        <tr><th colspan="1">論理名</th><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td colspan="1">処理結果</td><td>result</td><td>integer</td><td>Yes</td><td>0: 正常応答<br> 0以外: 異常応答</td></tr>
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
