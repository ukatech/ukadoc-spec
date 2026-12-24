# paint_transparent_region_black,number

**カテゴリ:** descript.txt

Controls the display of areas that have the image's transparent color (the color at the top left) but are not transparent according to their alpha values.<br />
If 0, the image's original color (the transparent color) is displayed at the specified opacity.<br />
If 1, the area is filled with black instead of the image's color, then displayed at the specified opacity.<br />
For example, if 0 is specified and an image has an entirely white pna, the image is displayed as-is without a transparent color.<br />
This setting applies to the entire balloon and cannot be overridden.

**既定値:** 1 (0 if [use_self_alpha](use_self_alpha.md) is 1 or full)

**対応:** SSP
