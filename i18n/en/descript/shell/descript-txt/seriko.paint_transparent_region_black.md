# seriko.paint_transparent_region_black,number

**カテゴリ:** descript.txt

Controls the display of regions that have the image's transparency key color (the color at the top-left corner) but are not transparent according to their alpha values.<br />
If 0, displays the image's original color (the transparency key color) at the specified opacity.<br />
If 1, fills those regions with black instead of the image's color, then displays them at the specified opacity.<br />
For example, with 0 specified, an image with an entirely white pna is displayed as-is, without a transparency key color.

[This can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's setting takes precedence.

**既定値:** 1 (0 if [seriko.use_self_alpha](seriko.use_self_alpha.md) is 1 or full)

**対応:** SSP
