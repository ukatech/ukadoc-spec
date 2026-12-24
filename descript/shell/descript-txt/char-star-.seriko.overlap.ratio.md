# char\*.seriko.overlap.ratio,縮小率

**カテゴリ:** descript.txt

2人目以降の相方側の、見切れ・重なりの判定に使う矩形（重なり判定範囲）の縮小率。値の意味・有効範囲・影響は[seriko.overlap.ratio](seriko.overlap.ratio.md)と同じ。<br />
全体指定（[seriko.overlap.ratio](seriko.overlap.ratio.md)）より優先度が高い。<br />
※ゴースト側全体指定＜ゴースト側スコープ個別指定＜シェル側全体指定＜これ

[ゴースト側のdescript.txtにも書ける](caption_override.md)。

**既定値:** [seriko.overlap.ratio](seriko.overlap.ratio.md)の値、それもなければ80

**対応:** SSP 2.9.45
