# char\*.seriko.overlap.ratio,缩小率

**カテゴリ:** descript.txt

第2个及之后的搭档角色用于判断超出边界和重叠的矩形（重叠判定范围）的缩小率。值的含义、有效范围和影响与[seriko.overlap.ratio](seriko.overlap.ratio.md)相同。<br />
优先级高于全局指定（[seriko.overlap.ratio](seriko.overlap.ratio.md)）。<br />
※ghost 侧全局指定＜ghost 侧各 scope 单独指定＜shell 侧全局指定＜此项

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。

**既定値:** [seriko.overlap.ratio](seriko.overlap.ratio.md)的值，若未指定则为80

**対応:** SSP 2.9.45
