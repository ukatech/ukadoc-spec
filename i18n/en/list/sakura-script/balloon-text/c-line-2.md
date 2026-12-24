# `\c[line,数値,開始位置]`

**カテゴリ:** Balloon, text command

Clears the specified number of lines from the starting position (line number) in the current scope. The starting position is zero-based (0 for the first line, 1 for the second). Lines to clear are determined in the same way as for `\c[line,数値]`.

If the starting position is omitted, lines are cleared backward from the cursor position, as with [`\c[line,数値]`](c-line.md).

**対応:** SSP

## 記述例

```sakurascript
トークを3行目から、\n1行削除。\nこの部分が\_l[,]削除される。\c[line,1,2]削除終了。
```
