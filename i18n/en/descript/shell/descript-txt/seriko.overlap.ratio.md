# seriko.overlap.ratio,reduction ratio

**カテゴリ:** descript.txt

The reduction ratio for the overall rectangle used to detect offscreen areas and overlaps (overlap detection area). It affects the detection for [OnOverlap](../../../list/shiori-event/overlap/OnOverlap.md), [OnOffscreen](../../../list/shiori-event/overlap/OnOffscreen.md), [OnOtherOverlap](../../../list/shiori-event/overlap/OnOtherOverlap.md), [OnOtherOffscreen](../../../list/shiori-event/overlap/OnOtherOffscreen.md), `#kasanari`, `#mikire`, and `#mikirezu`. It does not affect mouse hit testing (collision).<br />
The value is an integer percentage. The width and height of the surface's actual drawing rectangle (the bounds excluding transparent areas, or the bounds including animations when under 50 pixels) are multiplied by the same ratio, keeping the center fixed. `100` leaves it unchanged; values above `100` expand it (for example, to include shadows or auras in detection).<br />
Valid values are integers from `10` to `200` inclusive. Out-of-range or non-integer values (such as `80.5` or `80%`) are ignored, and a warning is written to the error log.<br />
In addition to the overall setting, it can be specified per scope by adding `sakura.` (main character), `kero.` (partner), or `char*.` (additional partners) as a prefix ([sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md), [kero.seriko.overlap.ratio](kero.seriko.overlap.ratio.md), [char\*.seriko.overlap.ratio](char-star-.seriko.overlap.ratio.md)).

It can also be written in the ghost's descript.txt. Precedence is the same as for [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md): the last setting read wins.<br />
Note: ghost overall setting < ghost per-scope setting < this setting < shell per-scope setting (such as [sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md))<br />
An overall setting on the shell side clears any previously written per-scope settings, including those on the ghost side.

**既定値:** 80 (same as the previous detection behavior)

**対応:** SSP 2.9.45

## 記述例

```
seriko.overlap.ratio,100
sakura.seriko.overlap.ratio,60
```
