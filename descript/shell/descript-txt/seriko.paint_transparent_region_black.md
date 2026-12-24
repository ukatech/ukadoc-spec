# seriko.paint_transparent_region_black,数値

**カテゴリ:** descript.txt

画像の透過色（画像左上の色）になっているにも関わらず、透明度の値では透明でない領域の表示設定。<br />
0の場合は画像本来の色（透過色）を指定の透明度で表示する。<br />
1の場合は画像の色の替わりに黒で塗りつぶされてから指定の透明度で表示する。<br />
例えば0を指定した上で全面真っ白のpnaを用意した画像は、透過色なしで画像のまま表示される。

[ゴースト側のdescript.txtにも書ける](caption_override.md)。両方に書いたときは、シェル側が優先される。

**既定値:** 1（[seriko.use_self_alpha](seriko.use_self_alpha.md)が1かfullなら0）

**対応:** SSP
