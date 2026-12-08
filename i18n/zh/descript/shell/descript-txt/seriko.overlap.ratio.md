# seriko.overlap.ratio,缩小率

**カテゴリ:** descript.txt

用于整体的出屏和重叠判定的矩形（重叠判定范围）的缩小率。影响 [OnOverlap](../../../list/shiori-event/overlap/OnOverlap.md)、[OnOffscreen](../../../list/shiori-event/overlap/OnOffscreen.md)、[OnOtherOverlap](../../../list/shiori-event/overlap/OnOtherOverlap.md)、[OnOtherOffscreen](../../../list/shiori-event/overlap/OnOtherOffscreen.md) 以及 `#kasanari`、`#mikire`、`#mikirezu` 的判定。不影响鼠标碰撞判定（collision）。<br />
值为整数百分比。保持 surface 的实际绘制矩形（不含透明部分的外轮廓；小于50像素时为包含动画的外轮廓）的中心不变，宽度和高度乘以相同的比例。`100` 表示不缩小，超过 `100` 则扩大（用于希望将阴影或光晕也纳入判定的情况）。<br />
有效值为 `10` 以上、`200` 以下的整数。超出范围或非整数的值（如 `80.5`、`80%`）会被忽略，并在错误日志中输出警告。<br />
除了整体指定，还可以在前面加上 `sakura.`（本体侧）、`kero.`（搭档侧）或 `char*.`（第2个及之后的搭档侧），按 scope 指定（[sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md)、[kero.seriko.overlap.ratio](kero.seriko.overlap.ratio.md)、[char\*.seriko.overlap.ratio](char-star-.seriko.overlap.ratio.md)）。

也可以写在 ghost 的 descript.txt 中。优先级与 [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md) 相同，后读取的设置优先。<br />
※ghost 侧整体指定＜ghost 侧 scope 单独指定＜此项＜shell 侧 scope 单独指定（如 [sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md)）<br />
在 shell 侧写入整体指定时，此前写入的 scope 单独指定（包括 ghost 侧的指定）会被清除。

**既定値:** 80（与以往的判定相同）

**対応:** SSP 2.9.45

## 記述例

```
seriko.overlap.ratio,100
sakura.seriko.overlap.ratio,60
```
