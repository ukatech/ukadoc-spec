# `\![set,balloonoffset,x,y]`

**カテゴリ:** Balloon, text command

Changes the balloon's offset to the specified XY coordinates. The position set by the user by dragging the balloon is added to these values to determine the balloon's display position.<br />
Normally, specifying numeric values overrides the default offset values in descript.txt. Prefixing them with @ instead specifies coordinates relative to the offset values in descript.txt or surfaces.txt.

- **x**: If omitted, cancels the settings made by this tag, including y, and restores the values from descript.txt or surfaces.txt.
- **y**: Defaults to `@0` (leaving the value from descript.txt or surfaces.txt unchanged).

**対応:** SSP / Ninix

## 記述例

```sakurascript
\![set,balloonoffset,100,-50]バルーン位置の基準点をX:100,Y:-50に移動。
```

```sakurascript
\![set,balloonoffset,@100,@-50]バルーン位置の基準点をdescript.txtやsurfaces.txtの指定プラスX:100,Y:-50(相対座標)に移動。
```
