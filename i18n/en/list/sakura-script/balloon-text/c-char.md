# `\c[char,数値]`

**カテゴリ:** Balloon, text command

Clears the specified number of characters immediately before the cursor position in the current scope. The number defaults to 1. Characters to clear are determined by their order of appearance in the script, regardless of their display position in the balloon. An image inserted with `\_b[ファイルパス,inline]` counts as one character and is cleared.

**対応:** SSP

## 記述例

```sakurascript
トークを3文字削除\c[char,3]削除終了。
```
