## 概要
スマートデバイスに対してのファイル操作機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapifile">GET /gotapi/file</a></td><td>スマートデバイスへの、 テキスト（歩数、消費カロリー、睡眠時間などのバイナリーの任意のデータ）や 画像、音声、動画（リソースも含む）を受け取る。</td></tr>
        <tr><td><a href="#post-gotapifile">POST /gotapi/file</a></td><td>スマートデバイスに対して、テキストや画像、音声、動画（リソースも含む）を渡す。</td></tr>
        <tr><td><a href="#put-gotapifile">PUT /gotapi/file</a></td><td>ファイルパスで指定したテキストや画像、音声、動画（リソースも含む）の名前を 変更、ファイルの移動をする。</td></tr>
        <tr><td><a href="#delete-gotapifile">DELETE /gotapi/file</a></td><td>ファイルパスで指定したテキストや画像、音声、動画（リソースも含む）を削除する。</td></tr>
        <tr><td><a href="#get-gotapifiledirectory">GET /gotapi/file/directory</a></td><td>保存されているファイルの一覧を取得する。</td></tr>
        <tr><td><a href="#post-gotapifiledirectory">POST /gotapi/file/directory</a></td><td>ディレクトリの作成要求を渡す。</td></tr>
        <tr><td><a href="#put-gotapifiledirectory">PUT /gotapi/file/directory</a></td><td>ディレクトリの名前の変更、移動要求を渡す。</td></tr>
        <tr><td><a href="#delete-gotapifiledirectory">DELETE /gotapi/file/directory</a></td><td>ディレクトリの削除要求を渡す。</td></tr>
        <tr><td><a href="#get-gotapifilelist">GET /gotapi/file/list</a></td><td>スマートデバイスに保存されているファイルの一覧を取得する。</td></tr>
    </tbody>
</table>


## <a id="get-gotapifile">GET /gotapi/file</a>

### 種別
one-shot

### 概要
スマートデバイスへの、 テキスト（歩数、消費カロリー、睡眠時間などのバイナリーの任意のデータ）や 画像、音声、動画（リソースも含む）を受け取る。

このリクエストのレスポンスでURLを返し、 そのURLにアクセスすることでリソースにアクセスできるようにすること。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>Yes</td><td>ファイルパス。ファイル名とパス</td></tr>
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
        <tr><td colspan="1">MimeType</td><td>mimeType</td><td>string</td><td>Yes</td><td>URIデータのMimeType</td></tr>
        <tr><td colspan="1">URI</td><td>uri</td><td>string</td><td>Yes</td><td>ContentProviderのURI<br> このURIからデータを読み込む</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "mimeType" : "image/png",
  "uri" : "http://localhost:4035/gotapi/files?uri=content%3A%2F%2FTest.png"
}</pre>

## <a id="post-gotapifile">POST /gotapi/file</a>

### 種別
one-shot

### 概要
スマートデバイスに対して、テキストや画像、音声、動画（リソースも含む）を渡す。

マルチパート形式でファイルを送信する。 ファイルの容量制限に関しては、スマートデバイスごとにより異なる。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>Yes</td><td>ファイルパス。ファイル名とパス</td></tr>
        <tr><td>mimeType</td><td>string</td><td>No</td><td>MimeType。送信するファイルのMimeType</td></tr>
        <tr><td>uri</td><td>string</td><td>No</td><td>URI。このURIに送信するデータを格納する。<br> dataと同時に省略することはできない。<br> 両方指定した場合はdataが優先され、uriは無視される。</td></tr>
        <tr><td>data</td><td>file</td><td>No</td><td>ファイルのbinary。送信するファイルのbinary。<br> uriと同時に省略することはできない。<br> 両方指定した場合はdataが優先され、uriは無視される。</td></tr>
        <tr><td>forceOverwrite</td><td>boolean</td><td>No</td><td>上書きフラグ。<br> true : 既にpath名と同じファイルがある場合は上書きされる。<br> false : 既にpath名と同じファイルがある場合は上書きされない。</td></tr>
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

## <a id="put-gotapifile">PUT /gotapi/file</a>

### 種別
one-shot

### 概要
ファイルパスで指定したテキストや画像、音声、動画（リソースも含む）の名前を 変更、ファイルの移動をする。

ディレクトリの移動を行いたい場合は、 同プロファイルのPUT /file/directoryを使用すること。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>oldPath</td><td>string</td><td>Yes</td><td>移動前のファイル名を含んだファイルパス。<br> ファイル名を含む。</td></tr>
        <tr><td>newPath</td><td>string</td><td>Yes</td><td>移動先のファイル名を含んだファイルパス。<br> ファイル名を含まなくても良い。</td></tr>
        <tr><td>forceOverwrite</td><td>boolean</td><td>No</td><td>上書きフラグ。<br> true : 既にpath名と同じファイルがある場合は上書きされる。<br> false : 既にpath名と同じファイルがある場合は上書きされない。</td></tr>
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

## <a id="delete-gotapifile">DELETE /gotapi/file</a>

### 種別
one-shot

### 概要
ファイルパスで指定したテキストや画像、音声、動画（リソースも含む）を削除する。

ディレクトリの削除を行いたい場合は、 同プロファイルのDELETE /file/directoryを使用すること。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>Yes</td><td>ファイルパス。ファイル名とパス</td></tr>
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

## <a id="get-gotapifiledirectory">GET /gotapi/file/directory</a>

### 種別
one-shot

### 概要
保存されているファイルの一覧を取得する。

/file/listと同じ動作をする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>No</td><td>パス。検索対象のディレクトリ。<br> 省略されたらそのデバイスプラグインのアプリがもつディレクトリのルートディレクトリを指定する。<br> 例)/files/test/</td></tr>
        <tr><td>mimeType</td><td>string</td><td>No</td><td>MimeType。<br> 情報を取得するファイルの種別ごとに区切りたい場合は、mimeTypeを指定する。<br> 例)image/png</td></tr>
        <tr><td>order</td><td>array(string)</td><td>No</td><td>取得ファイルの並び順。<br> 取得する一覧のエントリの並び順。<br> 昇順はascで、降順はdescを後ろに指定する。<br> 並び順として選択する行をカンマ区切りでレスポンスの物理名を選択する。<br> 例)updateDate,asc</td></tr>
        <tr><td>offset</td><td>integer</td><td>No</td><td>取得件数の始まり。<br> 取得できるファイル数が多いときに、表示開始位置を指定できる。<br> 例)4</td></tr>
        <tr><td>limit</td><td>integer</td><td>No</td><td>取得件数の制限。<br> 取得できるファイル数を制限するときに、その件数を指定できる。<br> 例)30</td></tr>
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
        <tr><td colspan="2">検索結果数</td><td>count</td><td>integer</td><td>Yes</td><td>検索結果のファイル数</td></tr>
        <tr><td colspan="2">検索にヒットしたファイルの情報リスト</td><td>file</td><td>array(object)</td><td>Yes</td><td>検索にヒットしたファイルの情報を持つオブジェクト(object)の配列。</td></tr>
        <tr><td></td><td colspan="1">ファイルパス</td><td>path</td><td>string</td><td>Yes</td><td>ファイル名を含めたファイルの存在するパス。</td></tr>
        <tr><td></td><td colspan="1">MimeType</td><td>mimeType</td><td>string</td><td>Yes</td><td>fileのエンコードするタイプ。</td></tr>
        <tr><td></td><td colspan="1">ファイルの種別</td><td>fileType</td><td>integer</td><td>Yes</td><td>0: ファイル<br> 1: ディレクトリ</td></tr>
        <tr><td></td><td colspan="1">ファイルの名前</td><td>fileName</td><td>string</td><td>Yes</td><td>拡張子を含む。ディレクトリ名は含まない。</td></tr>
        <tr><td></td><td colspan="1">更新時間</td><td>updateDate</td><td>dateTime</td><td>Yes</td><td>RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="1">ファイルサイズ</td><td>fileSize</td><td>integer</td><td>Yes</td><td>単位はbyte。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "count" : 2,
  "file" : [ {
    "path" : "/test/file1.txt",
    "fileName" : "file1.txt",
    "mimeType" : "text/plain",
    "updateDate" : "2015-05-17T10:02:20+09:00",
    "fileSize" : 123,
    "fileType" : 0
  } ]
}</pre>

## <a id="post-gotapifiledirectory">POST /gotapi/file/directory</a>

### 種別
one-shot

### 概要
ディレクトリの作成要求を渡す。

ディレクトリの作成は、スマートデバイス上で行う。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>Yes</td><td>パス。作成するディレクトリのパス</td></tr>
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

## <a id="put-gotapifiledirectory">PUT /gotapi/file/directory</a>

### 種別
one-shot

### 概要
ディレクトリの名前の変更、移動要求を渡す。

移動するディレクトリ内にファイルがある場合に移動処理を行うかどうかは、 スマートデバイスおよびデバイスプラグインの仕様に依存する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>oldPath</td><td>string</td><td>Yes</td><td>移動前のディレクトリパス。ファイル名を含まない</td></tr>
        <tr><td>newPath</td><td>string</td><td>Yes</td><td>移動先のディレクトリパス。ファイル名を含まない</td></tr>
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

## <a id="delete-gotapifiledirectory">DELETE /gotapi/file/directory</a>

### 種別
one-shot

### 概要
ディレクトリの削除要求を渡す。

削除するディレクトリ内にファイルがある場合に削除処理を行うかどうかは、 スマートデバイスおよびデバイスプラグインの仕様に依存する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>Yes</td><td>パス。削除するディレクトリのパス</td></tr>
        <tr><td>forceRemove</td><td>boolean</td><td>No</td><td>強制削除フラグ。<br> trueが指定された場合には、空ではないディレクトリも削除する。<br> falseが指定された場合には、空でないディレクトリは削除できない。<br> 省略された場合には、falseと同じ動作となる。</td></tr>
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

## <a id="get-gotapifilelist">GET /gotapi/file/list</a>

### 種別
one-shot

### 概要
スマートデバイスに保存されているファイルの一覧を取得する。

GET /file/directoryと同じ動作を行う。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>path</td><td>string</td><td>No</td><td>パス。検索対象のディレクトリ。<br> 省略されたらそのデバイスプラグインのアプリがもつディレクトリのルートディレクトリを指定する。<br> 例)/files/test/</td></tr>
        <tr><td>mimeType</td><td>string</td><td>No</td><td>MimeType。<br> 情報を取得するファイルの種別ごとに区切りたい場合は、mimeTypeを指定する。<br> 例)image/png</td></tr>
        <tr><td>order</td><td>array(string)</td><td>No</td><td>取得ファイルの並び順。<br> 取得する一覧のエントリの並び順。<br> 昇順はascで、降順はdescを後ろに指定する。<br> 並び順として選択する行をカンマ区切りでレスポンスの物理名を選択する。<br> 例)updateDate,asc</td></tr>
        <tr><td>offset</td><td>integer</td><td>No</td><td>取得件数の始まり。<br> 取得できるファイル数が多いときに、表示開始位置を指定できる。<br> 例)4</td></tr>
        <tr><td>limit</td><td>integer</td><td>No</td><td>取得件数の制限。<br> 取得できるファイル数を制限するときに、その件数を指定できる。例)30</td></tr>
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
        <tr><td colspan="2">検索結果数</td><td>count</td><td>integer</td><td>Yes</td><td>検索結果のファイル数</td></tr>
        <tr><td colspan="2">検索にヒットしたファイルの情報リスト</td><td>file</td><td>array(object)</td><td>Yes</td><td>検索にヒットしたファイルの情報を持つオブジェクト(object)の配列。</td></tr>
        <tr><td></td><td colspan="1">ファイルパス</td><td>path</td><td>string</td><td>Yes</td><td>ファイル名を含めたファイルの存在するパス。</td></tr>
        <tr><td></td><td colspan="1">MimeType</td><td>mimeType</td><td>string</td><td>Yes</td><td>fileのエンコードするタイプ。</td></tr>
        <tr><td></td><td colspan="1">ファイルの種別</td><td>fileType</td><td>integer</td><td>Yes</td><td>0: ファイル<br> 1: ディレクトリ</td></tr>
        <tr><td></td><td colspan="1">ファイルの名前</td><td>fileName</td><td>string</td><td>Yes</td><td>拡張子を含む。ディレクトリ名は含まない。</td></tr>
        <tr><td></td><td colspan="1">更新時間</td><td>updateDate</td><td>dateTime</td><td>Yes</td><td>RFC3339「yyyy-MM-dd''T''HH:mm:ssZZZZZ」の形式で返す。</td></tr>
        <tr><td></td><td colspan="1">ファイルサイズ</td><td>fileSize</td><td>integer</td><td>Yes</td><td>単位はbyte。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "count" : 2,
  "file" : [ {
    "path" : "/test/file1.txt",
    "fileName" : "file1.txt",
    "mimeType" : "text/plain",
    "updateDate" : "2015-05-17T10:02:20+09:00",
    "fileSize" : 123,
    "fileType" : 0
  } ]
}</pre>
