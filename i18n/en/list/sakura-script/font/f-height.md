# `\f[height,数値]`

**カテゴリ:** Text formatting command

Changes the text to the specified font size.

- **Value**: Size in pixels.
- **+value / -value**: Increase or decrease from the current size in pixels.
- **Value%**: Percentage of the standard size in the balloon settings.
- **xx-small / x-small / small / medium / large / x-large / xx-large**: Uses the same syntax as style sheets. medium is the standard size, and each step is approximately 1.2 times the previous size.
- **smaller / larger**: Approximately 1/1.2 times or 1.2 times the current size, respectively.
- **default**: Returns to the standard size in the balloon settings.
- **disable**: Uses the same size as disabled text.

**対応:** SSP / Ninix

## 記述例

```sakurascript
\f[height,15]15pixelで表示。\f[height,+3]3pixel大きくする。\f[height,200%]デフォルトサイズの200%で表示。\f[height,default]元のサイズに戻す。
```
