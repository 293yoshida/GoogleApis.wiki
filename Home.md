Welcome to the GoogleApis wiki!

## Google Maps API の読み込み<br>
 \<script type="text/javascript" <br>
    src="http://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&sensor=SET_TO_TRUE_OR_FALSE"><br>
 \</script>

script タグ内の URL は、JavaScript ファイルの位置を示しており、このファイルには Google Maps API を使用する上で必要なシンボルと定義がすべて入っています。この script タグは必須です。

key パラメータにはアプリケーションの API キーが含まれています。詳細については、API キーを取得するをご覧ください。このキーは、API V2 で使用されていたキーとは異なります。API コンソールから生成する必要があります。

URL の sensor パラメータは必須です。このアプリケーションがユーザーの位置情報を取得するのにセンサー（GPS など）を使用するかどうかを示します。この例では、パラメータの値を true または false に明示的に設定する必要があることを強調するために、set_to_true_or_false を変数のままにしています。<br>

## API の非同期読み込み<br>
 Maps API JavaScript コードは、ページの読み込みの完了後に読み込むか、オンデマンドで読み込むことができます。これを行うには、独自の script タグを window.onload イベントへのレスポンスや関数コールに挿入します。さらに、Maps JavaScript API ブートストラップに対し、Maps JavaScript API コードが完全に読み込まれてからアプリケーション コードを実行するように指示する必要があります。そのためには、callback パラメータを使用します。このパラメータは、API の読み込み完了後に実行する関数を引数として受け取ります。

次のコードは、ページが完全に読み込まれてから Maps API を読み込み（window.onload を使用）、ページ内の scriptタグに Maps JavaScript API を書き込むようアプリケーションに指示しています。また、Maps API ブートストラップに callback=initialize を渡すことで、API の読み込みが完了してから initialize() 関数を実行するように、API に指示しています。
 
## 地図の DOM 要素<br>
 \<div id="map_canvas" style="width: 100%; height: 100%"></div><br>
地図をウェブページに表示するには、そのための領域を用意する必要があります。それには、ブラウザのドキュメント オブジェクト モデル（DOM）内で名前付きの div 要素を作成し、この要素への参照を取得するのが一般的です。

上の例では「map_canvas」という名前の \<div> を定義し、style 属性でそのサイズを設定しています。この値は携帯端末で適切なサイズに拡張されるよう「100%」に設定されています。これらの値は、必要に応じてブラウザの画面サイズに合わせて調整します。地図は常にそのサイズを、地図を収容する要素のサイズから取得するので、\<div> のサイズは常に明示的に設定する必要があります。

## 地図のオプション<br>
 var mapOptions = {<br>
   center: new google.maps.LatLng(-34.397, 150.644),<br>
   zoom: 8,<br>
   mapTypeId: google.maps.MapTypeId.ROADMAP<br>
 };<br>

地図を初期化するために、まず地図の初期化変数を保持する Map options オブジェクトを作成します。このオブジェクトは構築するのではなく、オブジェクト リテラルとして作成します。

 var mapOptions = {};<br>

### 緯度と経度

特定の地点を地図の center として設定するには、その位置を格納するための LatLng オブジェクトを作成し、位置の座標を {緯度, 経度} の順序で渡します:

 center = new google.maps.LatLng(-34.397, 150.644)<br>

「住所」を地理的位置に変換する処理を「ジオコーディング」と呼びます。ジオコーディングは Google Maps API のこのリリースでサポートされています。詳細については、このガイドのサービスの章のジオコーディングをご覧ください。

#### ズーム レベル

地図を表示するための最初の解像度は、zoom プロパティで設定します。ズーム 0 は、完全にズームアウトして地球全体を表示した状態です。ズーム レベルを上げるほど、ズームインして解像度が高くなります。

 zoom: 8<br>


## マップ タイプ<br>
初期マップ タイプも明示的に設定する必要があります。

 mapTypeId: google.maps.MapTypeId.ROADMAP
サポートされているマップ タイプは次のとおりです:

* ROADMAP は、Google マップの通常のデフォルトである 2D タイルを表示します。
* SATELLITE は、写真タイルを表示します。
* HYBRID は、写真タイルと主要な対象物（道路、地名）のタイル レイヤを組み合わせて表示します。
* TERRAIN は、物理的な起伏を示すタイルで、高度や水系の対象物（山、河川など）を表示します。

