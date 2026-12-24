# kero.seriko.overlap.ratio,Reduction ratio

**カテゴリ:** descript.txt

The reduction ratio for the companion's rectangle used to detect clipping and overlap (overlap detection area). The meaning, valid range, and effects of the value are the same as for [seriko.overlap.ratio](seriko.overlap.ratio.md).<br />
This takes precedence over the global setting ([seriko.overlap.ratio](seriko.overlap.ratio.md)).<br />
※ Ghost-wide setting < ghost per-scope setting < shell-wide setting < this setting

[This can also be specified in the ghost's descript.txt](caption_override.md).

**既定値:** The value of [seriko.overlap.ratio](seriko.overlap.ratio.md), or 80 if that is also absent

**対応:** SSP 2.9.45
