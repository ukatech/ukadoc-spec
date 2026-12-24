# `\f[cursornotselectcolor,色指定]` 或 `\f[cursornotselectbrushcolor,色指定]`

**カテゴリ:** 选项标记更改命令

更改未选中标记的矩形内部颜色。请注意，颜色会受到 `\f[cursornotselectmethod,描画方法]` 的影响。<br />
指定方法[※参见下文](note-1.md#文字色指定の方法)。

**対応:** SSP

## 記述例

```sakurascript
\f[cursornotselectbrushcolor,red]\q[選択肢,OnTest]非選択中の選択肢の形状がsquareの場合、背景色が赤色になる。
```
