# paint_transparent_region_black,数值

**カテゴリ:** descript.txt

设置颜色为图像透明色（图像左上角的颜色），但透明度值不为透明的区域的显示方式。<br />
为0时，以指定的透明度显示图像原本的颜色（透明色）。<br />
为1时，先用黑色替代图像颜色填充，再以指定的透明度显示。<br />
例如，指定0并为图像准备全白的pna时，图像将不使用透明色，按原样显示。<br />
此设置只能对整个balloon统一设置，不能覆盖。

**既定値:** 1（[use_self_alpha](use_self_alpha.md)为1或full时为0）

**対応:** SSP
