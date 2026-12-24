# menu.sidebar.width,数值

**カテゴリ:** descript.txt

owner draw 菜单侧边栏的宽度（像素）。0与未指定的处理方式相同。<br />
指定的值大于侧边栏图像([menu.sidebar.bitmap.filename](menu.sidebar.bitmap.filename.md))时，多余部分以图像边缘的颜色填充。没有图像和[menu.sidebar.text](menu.sidebar.text.md)，只指定此值时，显示该宽度的纯色侧边栏。

[也可写在 ghost 的 descript.txt 中](caption_override.md)。两处均有指定时，shell 侧优先。

**既定値:** 侧边栏图像的宽度（没有图像而只有[menu.sidebar.text](menu.sidebar.text.md)时，为适合文字高度的宽度）

**対応:** SSP
