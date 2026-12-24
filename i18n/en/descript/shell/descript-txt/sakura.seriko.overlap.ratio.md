# sakura.seriko.overlap.ratio,reduction ratio

**カテゴリ:** descript.txt

The reduction ratio for the rectangle used to detect offscreen placement and overlap (the overlap detection area) for the main character. The meaning, valid range, and effects are the same as for [seriko.overlap.ratio](seriko.overlap.ratio.md).<br />
This takes precedence over the global setting ([seriko.overlap.ratio](seriko.overlap.ratio.md)).<br />
Precedence: ghost-wide setting < ghost scope-specific setting < shell-wide setting < this setting

[This can also be specified in the ghost's descript.txt](caption_override.md).

**既定値:** The value of [seriko.overlap.ratio](seriko.overlap.ratio.md), or 80 if that is also absent

**対応:** SSP 2.9.45
