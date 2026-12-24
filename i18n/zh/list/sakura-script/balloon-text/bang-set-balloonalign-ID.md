# `\![set,balloonalign,ID]`

**カテゴリ:** balloon、文本命令

将 balloon 的显示方向切换为下列 ID 指定的方向。ID 可指定为以下值。<br />
以下列位置为基准，应用 [shell 的 descript.txt 中的 balloon.offsetx 和 balloon.offsety 值](../../../descript/shell/descript-txt/sakura.balloon.offsetx.md)、[surfaces.txt 中的 balloon.offsetx 和 balloon.offsety 值](../../../descript/shell-surfaces/surface-brace/sakura.balloon.offsetx.md)。<br />
省略 ID 时，取消此标签的指定，恢复为 [shell 的 descript.txt 中的 balloon.alignment](../../../descript/shell/descript-txt/sakura.balloon.alignment.md) 等设置。

在 ghost 结束前有效。

- **left**: balloon 的右上角与 shell 的左上角相接。
- **center**: balloon 的底边中点与 shell 的顶边中点相接。
- **top**: 与 center 相同。
- **right**: balloon 的左上角与 shell 的右上角相接。
- **bottom**: balloon 的顶边中点与 shell 的底边中点相接。
- **none**: 根据坐标切换 left 和 right。拖动 shell 后，如果 balloon 显示不全，则切换方向。
- **上述以外**: 与 none 相同。

也可以为各个方向使用不同的偏移值。left/right 优先使用 offsetxl/offsetxr，center、top 优先使用 offsetxc，bottom 优先使用 offsetxb（不存在时使用 offsetxc）。详情参见 [sakura.balloon.offsetx](../../../descript/shell/descript-txt/sakura.balloon.offsetx.md)。

**対応:** SSP

## 記述例

```sakurascript
\0\![set,balloonalign,top]本体側バルーンを、シェルの頭上に表示。\1\![set,balloonalign,right]相方側バルーンを、シェルの右側に表示。
```
