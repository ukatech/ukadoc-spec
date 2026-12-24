# seriko.overlap.ratio,reduction ratio

**カテゴリ:** descript.txt

The global reduction ratio for the rectangle used to detect offscreen placement and overlap (the overlap detection area). It affects detection for [OnOverlap](../../../list/shiori-event/overlap/OnOverlap.md), [OnOffscreen](../../../list/shiori-event/overlap/OnOffscreen.md), [OnOtherOverlap](../../../list/shiori-event/overlap/OnOtherOverlap.md), [OnOtherOffscreen](../../../list/shiori-event/overlap/OnOtherOffscreen.md), `#kasanari`, `#mikire`, and `#mikirezu`. It does not affect mouse hit testing (collision).<br />
The value is an integer percentage. The width and height of the surface's actual drawing rectangle (the outline excluding transparent areas, or the outline including animation when it is less than 50 pixels) are multiplied by the same ratio while keeping the center fixed. `100` leaves it unchanged, and values greater than `100` expand it (for example, to include shadows or auras in detection).<br />
Valid values are integers from `10` through `200`. Out-of-range or non-integer values such as `80.5` and `80%` are ignored, and a warning is written to the error log.<br />
In addition to the global setting, it can be specified per scope by prefixing it with `sakura.` (main character), `kero.` (partner), or `char*.` (second and subsequent partners): [sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md), [kero.seriko.overlap.ratio](kero.seriko.overlap.ratio.md), or [char\*.seriko.overlap.ratio](char-star-.seriko.overlap.ratio.md).

[This can also be specified in the ghost's descript.txt](caption_override.md). Precedence is the same as for [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md), with the last setting read taking precedence.<br />
Precedence: ghost-wide setting < ghost scope-specific setting < this setting < shell scope-specific setting (such as [sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md))<br />
A shell-wide setting clears scope-specific settings written before it, including those in the ghost.

**既定値:** 80 (equivalent to the previous detection behavior)

**対応:** SSP 2.9.45

## 記述例

```
seriko.overlap.ratio,100
sakura.seriko.overlap.ratio,60
```
