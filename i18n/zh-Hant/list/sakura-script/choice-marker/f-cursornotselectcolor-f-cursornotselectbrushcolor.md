# `\f[cursornotselectcolor,色指定]` 或 `\f[cursornotselectbrushcolor,色指定]`

**カテゴリ:** 選項標記變更指令

變更未選取標記的矩形內部顏色。請注意，顏色會受到 `\f[cursornotselectmethod,描画方法]` 的效果影響。<br />
指定方法請[參見下方](note-1.md#文字色指定の方法)。

**対応:** SSP

## 記述例

```sakurascript
\f[cursornotselectbrushcolor,red]\q[選択肢,OnTest]非選択中の選択肢の形状がsquareの場合、背景色が赤色になる。
```
