# paint_transparent_region_black,数值

**カテゴリ:** descript.txt

设置颜色为图像透明色（图像左上角的颜色），但按透明度值判断并非透明的区域的显示方式。<br />
为 0 时，以指定的透明度显示图像原色（透明色）。<br />
为 1 时，先用黑色代替图像颜色填充，再以指定的透明度显示。<br />
例如，指定 0 并为图像准备全白的 pna 后，图像将按原样显示，不使用透明色。<br />
此设置只能应用于整个 balloon，无法通过[单独指定](../balloonsoption/caption_override.md)覆盖。

**既定値:** 1（[use_self_alpha](use_self_alpha.md) 为 1 或 full 时为 0）

**対応:** SSP
