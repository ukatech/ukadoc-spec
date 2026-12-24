# `\![set,balloonalign,ID]`

**カテゴリ:** balloon、文字指令

將 balloon 切換至下列 ID 指定的顯示方向。ID 可指定為以下值。<br />
以以下位置為基準，套用 [shell 的 descript.txt 中 balloon.offsetx 及 balloon.offsety 的值](../../../descript/shell/descript-txt/sakura.balloon.offsetx.md)、[surfaces.txt 中 balloon.offsetx 及 balloon.offsety 的值](../../../descript/shell-surfaces/surface-brace/sakura.balloon.offsetx.md)。<br />
省略 ID 時，取消此標籤的指定，恢復為 [shell 的 descript.txt 中的 balloon.alignment](../../../descript/shell/descript-txt/sakura.balloon.alignment.md) 等設定。

有效至 ghost 結束。

- **left**: balloon 的右上角座標與 shell 的左上角座標相接。
- **center**: balloon 的下方中央座標與 shell 的上方中央座標相接。
- **top**: 與 center 相同。
- **right**: balloon 的左上角座標與 shell 的右上角座標相接。
- **bottom**: balloon 的上方中央座標與 shell 的下方中央座標相接。
- **none**: 依座標切換 left 和 right。拖曳移動 shell 後，若 balloon 超出顯示範圍則切換。
- **上述以外**: 與 none 相同。

也可以依方向使用不同的偏移值。left/right 優先使用 offsetxl/offsetxr，center、top 優先使用 offsetxc，bottom 優先使用 offsetxb（不存在時使用 offsetxc）。詳情請參閱 [sakura.balloon.offsetx](../../../descript/shell/descript-txt/sakura.balloon.offsetx.md)。

**対応:** SSP

## 記述例

```sakurascript
\0\![set,balloonalign,top]本体側バルーンを、シェルの頭上に表示。\1\![set,balloonalign,right]相方側バルーンを、シェルの右側に表示。
```
