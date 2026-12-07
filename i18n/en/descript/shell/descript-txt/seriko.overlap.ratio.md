# seriko.overlap.ratio,Reduction ratio

**カテゴリ:** descript.txt

The global reduction ratio for the rectangle used to detect offscreen and overlap states (the overlap detection area). Affects [OnOverlap](../../../list/shiori-event/overlap/OnOverlap.md), [OnOffscreen](../../../list/shiori-event/overlap/OnOffscreen.md), [OnOtherOverlap](../../../list/shiori-event/overlap/OnOtherOverlap.md), [OnOtherOffscreen](../../../list/shiori-event/overlap/OnOtherOffscreen.md), and detection for `#kasanari`, `#mikire`, and `#mikirezu`. Does not affect mouse hit testing (collision).<br />
The value is an integer percentage. The width and height of the surface's actual drawing rectangle (the bounds excluding transparent areas; including animations when under 50 pixels) are multiplied by the same ratio while preserving its center. `100` leaves it unchanged; values above `100` enlarge it, allowing shadows or auras to be included in detection.<br />
Valid values are integers from `10` through `200`. Out-of-range or non-integer values (such as `80.5` or `80%`) are ignored, and a warning is written to the error log.

This can also be specified in the ghost's descript.txt. As with [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md), the last value read takes precedence.<br />
Note: ghost-wide setting < ghost scope-specific setting < this setting < shell scope-specific setting (such as [sakura.seriko.overlap.ratio](sakura.seriko.overlap.ratio.md))<br />
A shell-wide setting clears previously specified scope-specific settings, including those on the ghost side.

**既定値:** 80

**対応:** SSP 2.9.45

## 記述例

```
seriko.overlap.ratio,100
sakura.seriko.overlap.ratio,60
```
