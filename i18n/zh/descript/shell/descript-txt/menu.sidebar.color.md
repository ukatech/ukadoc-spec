# menu.sidebar.color,颜色

**カテゴリ:** descript.txt

owner draw 菜单的侧边栏背景色。没有侧边栏图像([menu.sidebar.bitmap.filename](menu.sidebar.bitmap.filename.md))，且只指定了[menu.sidebar.text](menu.sidebar.text.md)或[menu.sidebar.width](menu.sidebar.width.md)时，整个侧边栏都以此颜色填充。<br />
有图像时，SSP 不使用此设置，图像未覆盖的部分以图像边缘的颜色（左下角的颜色；在[menu.sidebar.alignment](menu.sidebar.alignment.md)中指定 bottom 时为左上角的颜色）填充。<br />
颜色可指定为颜色名称（如 `red`）、`#RRGGBB` 或 `#RGB`（可省略 `#`）。<br />
也可以在 `menu.sidebar.color.r` / `menu.sidebar.color.g` / `menu.sidebar.color.b` 中分别填写0～255的数值，指定红、绿、蓝分量。

[也可写在 ghost 的 descript.txt 中](caption_override.md)。两处均有指定时，shell 侧优先。

**既定値:** 与[menu.foreground.color](menu.foreground.color.md)相同的颜色

**対応:** SSP
