# `\f[anchornotselectcolor,色指定]` or `\f[anchornotselectbrushcolor,色指定]`

**カテゴリ:** Choice marker modification command

Changes the color inside an unselected anchor's rectangle. Note that the resulting color is affected by `\f[anchornotselectmethod,描画方法]`.<br />
For how to specify the color, see [below](note-1.md#文字色指定の方法).

**対応:** SSP

## 記述例

```sakurascript
\f[anchornotselectbrushcolor,red]\_a[OnTest]アンカー\_a非選択のアンカーの形状がsquareの場合、背景色が赤色になる。
```
