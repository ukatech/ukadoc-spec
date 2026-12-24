# seriko.paint_transparent_region_black,数值

**カテゴリ:** descript.txt

对图像中颜色为透明色（图像左上角的颜色），但按透明度值判断并非透明的区域的显示设置。<br />
为 0 时，以指定的透明度显示图像原有颜色（透明色）。<br />
为 1 时，先用黑色替代图像颜色填充，再以指定的透明度显示。<br />
例如，指定 0 后，对使用全白 pna 的图像，将不应用透明色而按原样显示。

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。两侧均有指定时，shell 侧优先。

**既定値:** 1（如果 [seriko.use_self_alpha](seriko.use_self_alpha.md) 为 1 或 full，则为 0）

**対応:** SSP
