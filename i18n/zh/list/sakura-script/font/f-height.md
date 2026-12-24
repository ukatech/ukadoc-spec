# `\f[height,数値]`

**カテゴリ:** 文字修改命令

将文本更改为指定的文字大小。

- **数值**: 像素数。
- **+数值 / -数值**: 相对当前大小的增减量（像素）。
- **数值%**: 相对于 balloon 设置中标准大小的百分比。
- **xx-small / x-small / small / medium / large / x-large / xx-large**: 与样式表的写法相同。medium 为标准大小，每一级约为上一级的 1.2 倍。
- **smaller / larger**: 分别为当前大小的约 1/1.2 倍、1.2 倍。
- **default**: 恢复 balloon 设置中的标准大小。
- **disable**: 变为与禁用显示相同的大小。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\f[height,15]15pixelで表示。\f[height,+3]3pixel大きくする。\f[height,200%]デフォルトサイズの200%で表示。\f[height,default]元のサイズに戻す。
```
