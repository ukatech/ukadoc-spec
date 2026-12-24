# `\![set,balloonoffset,x,y]`

**カテゴリ:** balloon、文字指令

將 balloon 的偏移值變更為指定的 XY 座標。此值加上使用者拖曳 balloon 所決定的座標，即為 balloon 的顯示座標。<br />
直接指定數值時會忽略 descript.txt 的預設 offset 值，但在開頭加上 @ 時，會指定相對於 descript.txt 或 surfaces.txt 中偏移值的座標。

- **x**: 省略時，取消此標籤對 x 和 y 的指定，恢復為 descript.txt 或 surfaces.txt 的值。
- **y**: 省略時為 `@0`（維持 descript.txt 或 surfaces.txt 的值）。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\![set,balloonoffset,100,-50]バルーン位置の基準点をX:100,Y:-50に移動。
```

```sakurascript
\![set,balloonoffset,@100,@-50]バルーン位置の基準点をdescript.txtやsurfaces.txtの指定プラスX:100,Y:-50(相対座標)に移動。
```
