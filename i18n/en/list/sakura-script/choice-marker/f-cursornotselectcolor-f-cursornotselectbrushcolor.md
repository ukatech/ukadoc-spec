# `\f[cursornotselectcolor,色指定]` or `\f[cursornotselectbrushcolor,色指定]`

**カテゴリ:** Choice marker modification command

Changes the color inside an unselected marker's rectangle. Note that the resulting color is affected by `\f[cursornotselectmethod,描画方法]`.<br />
For how to specify the color, see [below](note-1.md#文字色指定の方法).

**対応:** SSP

## 記述例

```sakurascript
\f[cursornotselectbrushcolor,red]\q[選択肢,OnTest]非選択中の選択肢の形状がsquareの場合、背景色が赤色になる。
```
