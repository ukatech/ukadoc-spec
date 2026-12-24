# `\![set,balloonoffset,x,y]`

**カテゴリ:** balloon、文本命令

将 balloon 的偏移值更改为指定的 XY 坐标。该值与用户通过拖动 balloon 确定的坐标相加，得到 balloon 的显示坐标。<br />
直接指定数值时，会忽略 descript.txt 中的默认 offset 值；在数值前加 @ 时，则指定相对于 descript.txt 或 surfaces.txt 中偏移值的坐标。

- **x**: 省略时，连同 y 一起取消此标签的指定，恢复为 descript.txt 或 surfaces.txt 中的值。
- **y**: 省略时为 `@0`（保持 descript.txt 或 surfaces.txt 中的值）。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\![set,balloonoffset,100,-50]バルーン位置の基準点をX:100,Y:-50に移動。
```

```sakurascript
\![set,balloonoffset,@100,@-50]バルーン位置の基準点をdescript.txtやsurfaces.txtの指定プラスX:100,Y:-50(相対座標)に移動。
```
