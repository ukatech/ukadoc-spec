# seriko.overlap.ratio,缩放率

**カテゴリ:** descript.txt

全局用于判定画面外移和重叠的矩形（重叠判定范围）的缩放率。影响 [OnOverlap](../../../list/shiori-event/overlap/OnOverlap.md)、[OnOffscreen](../../../list/shiori-event/overlap/OnOffscreen.md)、[OnOtherOverlap](../../../list/shiori-event/overlap/OnOtherOverlap.md)、[OnOtherOffscreen](../../../list/shiori-event/overlap/OnOtherOffscreen.md) 以及 `#kasanari`、`#mikire`、`#mikirezu` 的判定。不影响鼠标碰撞判定（collision）。<br />
值为整数百分比。保持 surface 实际绘制矩形（排除透明部分后的外形；小于 50 像素时为包含动画的外形）的中心不变，将宽度和高度乘以相同的比例。`100` 表示不缩小，超过 `100` 时则扩大范围（用于将阴影或光晕也纳入判定）。<br />
有效值为 `10` 至 `200` 的整数。超出范围或非整数的值（如 `80.5`、`80%`）会被忽略，并在错误日志中输出警告。<br />
除了全局设置外，还可以加上 `sakura.`（主体侧）、`kero.`（搭档侧）、`char*.`（第 2 位及之后的搭档侧）前缀，按 scope 单独设置（[sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md)、[kero.seriko.overlap.ratio](kero.seriko.overlap.ratio.md)、[char\*.seriko.overlap.ratio](char-star-.seriko.overlap.ratio.md)）。

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。优先级与 [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md) 相同，后读取的设置优先。<br />
※ghost 侧全局设置＜ghost 侧 scope 单独设置＜此项＜shell 侧 scope 单独设置（如 [sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md)）<br />
在 shell 侧写入全局设置时，此前写入的 scope 单独设置（包括 ghost 侧的设置）会被清除。

**既定値:** 80（与原有判定相同）

**対応:** SSP 2.9.45

## 記述例

```
seriko.overlap.ratio,100
sakura.seriko.overlap.ratio,60
```
