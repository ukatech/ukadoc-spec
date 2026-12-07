# char\*.seriko.overlap.ratio,reduction ratio

**カテゴリ:** descript.txt

The reduction ratio of the rectangle used to detect clipping and overlap (the overlap detection area) for the second and subsequent partners. The meaning, valid range, and effect of the value are the same as for [seriko.overlap.ratio](seriko.overlap.ratio.md).<br />
This takes precedence over the global setting ([seriko.overlap.ratio](seriko.overlap.ratio.md)).<br />
Priority: ghost global setting < ghost per-scope setting < shell global setting < this setting

This can also be specified in the ghost's descript.txt.

**既定値:** No value (the global setting, or 80 if none is set)

**対応:** SSP 2.9.45
