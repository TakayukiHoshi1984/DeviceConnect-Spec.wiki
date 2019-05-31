## 概要
スマートデバイス(Cameraデバイスなど）のズーム操作機能を提供するAPI。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#get-gotapicamerazoom">GET /gotapi/camera/zoom</a></td><td>Cameraデバイスの現在の倍率を取得する。</td></tr>
        <tr><td><a href="#put-gotapicamerazoom">PUT /gotapi/camera/zoom</a></td><td>Cameraデバイスに対してレンズのズームイン・アウトリクエストを送る。</td></tr>
    </tbody>
</table>


## <a id="get-gotapicamerazoom">GET /gotapi/camera/zoom</a>

### 種別
one-shot

### 概要
Cameraデバイスの現在の倍率を取得する。

倍率の値は0.0〜1.0で表現する。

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
        <tr><td colspan="1">カメラの倍率</td><td>zoomPosition</td><td>float</td><td>Yes</td><td>カメラの倍率(%)<br> 例)<br> QX-10の場合<br> 0(%):拡大なし<br> 50(%):倍率5倍での拡大</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "zoomPosition" : 0
}</pre>

## <a id="put-gotapicamerazoom">PUT /gotapi/camera/zoom</a>

### 種別
one-shot

### 概要
Cameraデバイスに対してレンズのズームイン・アウトリクエストを送る。

ズームイン・アウトの倍率は、なるべく標準化し、 どのデバイスでも同じように動くようにすること。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>direction</td><td>string</td><td>Yes</td><td>方向。ズームの方向<br> in<br> out</td></tr>
        <tr><td>movement</td><td>string</td><td>Yes</td><td>動作。ズームの動作<br>in-startで開始してin-stopで終了。<br> 1shotは開始してから所定位置まで動作する。<br> maxはin-startと同じ動作を行う。</td></tr>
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
