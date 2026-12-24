# paint_transparent_region_black,Numeric value

**カテゴリ:** descript.txt

Controls the display of regions that have the image's transparent color (the color at the top left of the image) but are not transparent according to their alpha values.<br />
If 0, the image's original color (the transparent color) is displayed at the specified opacity.<br />
If 1, the regions are filled with black instead of the image color and then displayed at the specified opacity.<br />
For example, if 0 is specified and an image has an entirely white pna, the image is displayed as is, without a transparent color.<br />
This setting applies only to the balloon as a whole and cannot be overridden by [individual settings](../balloonsoption/caption_override.md).

**既定値:** 1 (0 if [use_self_alpha](use_self_alpha.md) is 1 or full)

**対応:** SSP
