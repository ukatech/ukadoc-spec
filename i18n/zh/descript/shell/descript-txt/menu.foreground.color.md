# menu.foreground.color,颜色

**カテゴリ:** descript.txt

owner draw 菜单中选中（光标所在）项目的背景色。没有图像（[menu.foreground.bitmap.filename](menu.foreground.bitmap.filename.md)）时，以此颜色填充整个项目。<br />
有图像时，SSP 不使用此设置，而是以图像边缘的颜色（左下角的颜色；图像靠下对齐时为左上角的颜色）填充图像未覆盖的部分。<br />
颜色可指定为颜色名（如 `red`）、`#RRGGBB` 或 `#RGB`（`#` 可省略）。<br />
也可以在 `menu.foreground.color.r` / `menu.foreground.color.g` / `menu.foreground.color.b` 中填写 0～255 的数值，分别指定红、绿、蓝。

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。两侧都填写时，shell 侧的设置优先。

**既定値:** OS 的选中项（高亮）颜色

**対応:** SSP
