# seriko.overlap.ratio,縮小率

**カテゴリ:** descript.txt

全体の、見切れ・重なりの判定に使う矩形（重なり判定範囲）の縮小率。[OnOverlap](../../../list/shiori-event/overlap/OnOverlap.md)・[OnOffscreen](../../../list/shiori-event/overlap/OnOffscreen.md)・[OnOtherOverlap](../../../list/shiori-event/overlap/OnOtherOverlap.md)・[OnOtherOffscreen](../../../list/shiori-event/overlap/OnOtherOffscreen.md)と、`#kasanari`・`#mikire`・`#mikirezu`の判定に効く。マウスの当たり判定（collision）には影響しない。<br />
値は整数のパーセント。サーフェスの実描画矩形（透明部分を除いた外形。50ピクセル未満のときはアニメーションを含めた外形）の中心を保ったまま、幅と高さに同じ率を掛ける。`100`で縮めず、`100`を超えると広げる（影やオーラまで判定に含めたいとき）。<br />
有効なのは`10`以上`200`以下の整数。範囲外や整数でない値（`80.5`、`80%`など）は無視され、警告がエラーログに出る。<br />
全体のほか、`sakura.`（本体側）・`kero.`（相方側）・`char*.`（2人目以降の相方側）を前に付けて、スコープごとにも指定できる（[sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md)・[kero.seriko.overlap.ratio](kero.seriko.overlap.ratio.md)・[char\*.seriko.overlap.ratio](char-star-.seriko.overlap.ratio.md)）。

[ゴースト側のdescript.txtにも書ける](caption_override.md)。優先度は[seriko.alignmenttodesktop](seriko.alignmenttodesktop.md)と同じで、後に読んだものが勝つ。<br />
※ゴースト側全体指定＜ゴースト側スコープ個別指定＜これ＜シェル側スコープ個別指定（[sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md)など）<br />
シェル側で全体指定を書くと、それより前に書かれたスコープ個別指定（ゴースト側のものも含む）は消える。

**既定値:** 80（従来の判定と同じ）

**対応:** SSP 2.9.45

## 記述例

```
seriko.overlap.ratio,100
sakura.seriko.overlap.ratio,60
```
