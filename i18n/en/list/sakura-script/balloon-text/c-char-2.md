# `\c[char,数値,開始位置]`

**カテゴリ:** Balloon, text command

Clears the specified number of characters from the specified position in the current scope. The starting position is zero-based (0 for the first character, 1 for the second). Characters to clear are determined in the same way as for `\c[char,数値]`.

If the starting position is omitted, characters are cleared backward from the cursor position, as with [`\c[char,数値]`](c-char.md).

**対応:** SSP

## 記述例

```sakurascript
トークの5文字目から、3文字削除\c[char,3,4]削除終了。
```
