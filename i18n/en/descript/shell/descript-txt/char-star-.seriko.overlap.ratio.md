# char\*.seriko.overlap.ratio,reduction ratio

**カテゴリ:** descript.txt

The reduction ratio of the rectangle used to detect clipping and overlap (overlap detection area) for the second and subsequent characters. The meaning, valid range, and effect of the value are the same as for [seriko.overlap.ratio](seriko.overlap.ratio.md).<br />
This takes precedence over the global setting ([seriko.overlap.ratio](seriko.overlap.ratio.md)).<br />
Priority: ghost-wide setting < ghost scope-specific setting < shell-wide setting < this setting

[This can also be specified in the ghost's descript.txt](caption_override.md).

**既定値:** The value of [seriko.overlap.ratio](seriko.overlap.ratio.md), or 80 if not specified

**対応:** SSP 2.9.45
