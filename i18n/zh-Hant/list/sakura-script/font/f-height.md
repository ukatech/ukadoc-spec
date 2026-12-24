# `\f[height,数値]`

**カテゴリ:** 文字變更指令

將文字變更為指定的字元大小。

- **數值**: 像素數。
- **+數值 / -數值**: 相對於目前大小的增減量（像素）。
- **數值%**: 相對於 balloon 設定中標準大小的比例。
- **xx-small / x-small / small / medium / large / x-large / xx-large**: 與樣式表相同的寫法。medium 是標準大小，每一級約為前一級的 1.2 倍。
- **smaller / larger**: 分別為目前大小的約 1/1.2 倍、1.2 倍。
- **default**: 恢復為 balloon 設定中的標準大小。
- **disable**: 變為與停用顯示相同的大小。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\f[height,15]15pixelで表示。\f[height,+3]3pixel大きくする。\f[height,200%]デフォルトサイズの200%で表示。\f[height,default]元のサイズに戻す。
```
