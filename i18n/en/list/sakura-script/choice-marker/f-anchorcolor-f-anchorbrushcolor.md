# `\f[anchorcolor,色指定]` or `\f[anchorbrushcolor,色指定]`

**カテゴリ:** Choice marker modification command

Changes the color inside the selected anchor's rectangle. Note that the resulting color is affected by `\f[anchormethod,描画方法]`.<br />
For how to specify the color, see [below](note-1.md#文字色指定の方法).

**対応:** SSP

## 記述例

```sakurascript
\f[anchorbrushcolor,red]\_a[OnTest]アンカー\_a選択中のアンカーの形状がsquareの場合、背景色が赤色になる。
```
