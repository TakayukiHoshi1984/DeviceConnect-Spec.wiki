## 概要
全方位パノラマ画像をROI画像へ変換する機能を提供する。<br> ※ROI:Region of Imageのこと。

## 目次
<table>
    <tbody>
        <tr><th>API</th><th>概要</th></tr>
        <tr><td><a href="#put-gotapiomnidirectionalimageroi">PUT /gotapi/omnidirectionalImage/roi</a></td><td>ROI画像の受信を開始するAPI。</td></tr>
        <tr><td><a href="#delete-gotapiomnidirectionalimageroi">DELETE /gotapi/omnidirectionalImage/roi</a></td><td>ROI画像の受信を終了する。</td></tr>
        <tr><td><a href="#put-gotapiomnidirectionalimageroisettings">PUT /gotapi/omnidirectionalImage/roi/settings</a></td><td>ROI画像の設定を変更する。</td></tr>
    </tbody>
</table>


## <a id="put-gotapiomnidirectionalimageroi">PUT /gotapi/omnidirectionalImage/roi</a>

### 種別
streaming

### 概要
ROI画像の受信を開始するAPI。

本APIのレスポンスで返されるURIでROI画像を参照できる。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>source</td><td>string</td><td>Yes</td><td>全方位パノラマ画像URI。ROI画像に変換する全方位パノラマ画像のURI。</td></tr>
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
        <tr><td colspan="2">ROI画像配信サーバURI</td><td>uri</td><td>string</td><td>Yes</td><td>ROI画像を配信するサーバのURIを示す。<br> 配信される画像の形式はMotionJPEGとする。</td></tr>
        <tr><td colspan="2">ストリームのリスト</td><td>streams</td><td>array(object)</td><td>No</td><td>ストリーム情報の配列。</td></tr>
        <tr><td></td><td colspan="1">ストリームのMIMEType</td><td>mimeType</td><td>string</td><td>Yes</td><td>ストリームのMIMEType。</td></tr>
        <tr><td></td><td colspan="1">ストリームのURI</td><td>uri</td><td>string</td><td>Yes</td><td>ストリームのURI。</td></tr>
    </tbody>
</table>

### レスポンスサンプル
<pre>{
  "streams" : [ {
    "mimeType" : "video/x-mjpeg",
    "uri" : "http://localhost:9000/xxxxxx"
  }, {
    "mimeType" : "video/x-mjpeg",
    "uri" : "https://localhost:9100/xxxxxx"
  } ],
  "result" : 0,
  "product" : "Example System",
  "version" : "1.0.0",
  "uri" : "Example Preview URI"
}</pre>

## <a id="delete-gotapiomnidirectionalimageroi">DELETE /gotapi/omnidirectionalImage/roi</a>

### 種別
streaming

### 概要
ROI画像の受信を終了する。

本APIのレスポンスで返されるURIでROI画像を参照できなくする。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>uri</td><td>string</td><td>Yes</td><td>ROI画像URI。</td></tr>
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

## <a id="put-gotapiomnidirectionalimageroisettings">PUT /gotapi/omnidirectionalImage/roi/settings</a>

### 種別
one-shot

### 概要
ROI画像の設定を変更する。

注1: OpenGLで実装する場合、ワールド座標上の長さ1は実世界上の1メートルに換算する。

### リクエスト
<table>
    <tbody>
        <tr><th>物理名</th><th>データ型</th><th>必須</th><th>説明</th></tr>
        <tr><td>serviceId</td><td>string</td><td>Yes</td><td>サービスID。取得対象スマートデバイス</td></tr>
        <tr><td>uri</td><td>string</td><td>Yes</td><td>ROI画像URI。</td></tr>
        <tr><td>x</td><td>float</td><td>No</td><td>視点の絶対座標 (x)。ワールド座標上の視点の絶対座標(前後方向)。<br> 単位はメートル。（注1）指定なしの場合は 0.0。</td></tr>
        <tr><td>y</td><td>float</td><td>No</td><td>視点の絶対座標 (y)。ワールド座標上の視点の絶対座標(左右方向)。以下、同上。</td></tr>
        <tr><td>z</td><td>float</td><td>No</td><td>視点の絶対座標 (z)。ワールド座標上の視点の絶対座標(上下方向)。以下、同上。</td></tr>
        <tr><td>roll</td><td>float</td><td>No</td><td>視点の回転 (ロール)。ワールド座標系に対する視点の回転(前後方向の軸中心)。<br> 単位はdegree。角度の範囲は0.0〜360.0。0.0,360.0は撮影時の角度とする。<br> 指定なしの場合は0.0。配信開始時の視点の向きは全方位パノラマ画像の中央点。<br> 回転の順番はroll,pitch, yawの順。</td></tr>
        <tr><td>pitch</td><td>float</td><td>No</td><td>視点の回転 (ピッチ)。<br> ワールド座標系に対する視点の回転(左右方向の軸中心)。以下、同上。</td></tr>
        <tr><td>yaw</td><td>float</td><td>No</td><td>視点の回転 (ヨー)。<br> ワールド座標系に対する視点の回転(上下方向の軸中心)。以下、同上。</td></tr>
        <tr><td>fov</td><td>float</td><td>No</td><td>視点の画角。視点の画角。角度の範囲は0.0〜180.0。<br> 単位はdegree。指定なしの場合は90度。</td></tr>
        <tr><td>sphereSize</td><td>float</td><td>No</td><td>天球の大きさ。天球の大きさを半径で指定。単位はメートル。<br> （注1）指定なしの場合は 1。</td></tr>
        <tr><td>width</td><td>integer</td><td>No</td><td>ROI画像のサイズ(横)。配信されるROI画像の横サイズ。単位はピクセル。<br> 指定なしの場合は600。<br> ステレオ画像生成フラグがtrueの場合、 左右それぞれに対しての画像のサイズとして適用される。(よって、ステレオ画像全体としての横幅は2 * width となる)</td></tr>
        <tr><td>height</td><td>integer</td><td>No</td><td>ROI画像のサイズ (縦)。<br> 配信されるROI画像の縦サイズ。単位はピクセル。指定なしの場合は400。</td></tr>
        <tr><td>stereo</td><td>boolean</td><td>No</td><td>ステレオ画像生成フラグ。<br> trueの場合、ROI画像がステレオ画像形式で配信されるようになる。(ステレオ画像左右の視点が) 指定なしの場合はfalse。</td></tr>
        <tr><td>vr</td><td>boolean</td><td>No</td><td>仮想現実モードフラグ。<br> trueの場合、仮想現実モード (ホストデバイスの向きとROIの向きを連動させるモード) をONにする。指定なしの場合はfalse。</td></tr>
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
