# shiori.logo.file,ファイル名

**カテゴリ:** descript.txt

AIグラフ背景に使用する画像ファイル名。<br />
複数グラフ表示の場合は拡張子の前に数字をつけたものを読み込む。<br />
例：aigraph.pngと指定した場合、aigraph0.png、aigraph1.png…<br />
画像サイズは288x288pxでグラフ描画面一杯になる。<br />
ダークモード時はさらに後ろに\_darkがついたファイル名のものが使われる。上記の例であればaigraph0_dark.png。ない時はライトモード固定表示。

[ゴースト側のdescript.txtにも書ける](caption_override.md)。両方に書いたときは、シェル側が優先される。

**既定値:** ai.png（番号と\_darkの付け方は上と同じ）。なければベースウェア標準の画像

**対応:** Materia廃止仕様 / SSP 複数指定は2.4.26～ ダークモードは2.8.56～
