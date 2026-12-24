# sakura.seriko.overlap.ratio,缩放率

**カテゴリ:** descript.txt

主体侧用于判定画面外移和重叠的矩形（重叠判定范围）的缩放率。值的含义、有效范围和影响与 [seriko.overlap.ratio](seriko.overlap.ratio.md) 相同。<br />
优先级高于全局设置（[seriko.overlap.ratio](seriko.overlap.ratio.md)）。<br />
※ghost 侧全局设置＜ghost 侧 scope 单独设置＜shell 侧全局设置＜此项

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。

**既定値:** [seriko.overlap.ratio](seriko.overlap.ratio.md) 的值，如果也未指定则为 80

**対応:** SSP 2.9.45
