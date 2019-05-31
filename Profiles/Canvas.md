## 概要
デバイスに画像を描画・削除する機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#post-gotapicanvasdrawimage">POST /gotapi/canvas/drawImage</a></td><td>デバイスに画像を描画する。</td></tr>
        <tr><td><a href="#delete-gotapicanvasdrawimage">DELETE /gotapi/canvas/drawImage</a></td><td>デバイスに描画した画像を削除する。</td></tr>
    </tbody>
</table>


## <a id="post-gotapicanvasdrawimage">POST /gotapi/canvas/drawImage</a>

### 種別
one-shot

### 概要
デバイスに画像を描画する。

すでにCanvasで画像が表示されている場合は、画像が更新される。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>mimeType</td><td>string</td><td>No</td><td>MIMEタイプ。表示する画像のMimeType。</td></tr>
        <tr><td>data</td><td>file</td><td>No</td><td>ファイルのbinary。 表示する画像ファイルのbinary。 uriと同時に省略することはできない。 両方指定した場合の挙動は未定義。</td></tr>
        <tr><td>uri</td><td>string</td><td>No</td><td>ファイルのURI。 表示する画像ファイルのURI。 dataと同時に省略することはできない。 両方指定した場合の挙動は未定義。</td></tr>
        <tr><td>x</td><td>integer</td><td>No</td><td>デバイスが持つ空間の左上を原点としたx座標。 0～デバイスの空間領域。 等倍描画モードの場合のみ有効。</td></tr>
        <tr><td>y</td><td>integer</td><td>No</td><td>デバイスが持つ空間の左上を原点としたy座標。 0～デバイスの空間領域。 等倍描画モードの場合のみ有効。</td></tr>
        <tr><td>mode</td><td>string</td><td>No</td><td>画像描画モード。<br> (省略時)：等倍描画モード。座標(x,y)に画像の左上隅がくるように描画する。<br> scales：スケールモード。アスペクト比を保持して最大限に拡大して画面中央に描画する。 x,y座標は無効。<br> fills：フィルモード。等倍の画像を並べて画面全体に敷き詰めるように描画する。 x, y座標は無効。</td></tr>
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

## <a id="delete-gotapicanvasdrawimage">DELETE /gotapi/canvas/drawImage</a>

### 種別
one-shot

### 概要
デバイスに描画した画像を削除する。

Canvasにより、デバイスに画像が描画されていない場合はエラーを返すこと。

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
