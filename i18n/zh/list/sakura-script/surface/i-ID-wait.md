# `\i[ID,wait]`

**カテゴリ:** surface 命令

显示 ID 编号对应的 surface 动画，并等待其结束。<br />
可以使用 surfaces.txt 的 animation\*.name 中定义的字符串代替 ID。

省略`wait`时与[`\i[ID番号]`](i-ID.md)相同，不等待就继续。

**対応:** SSP

## 記述例

```sakurascript
\1\s[10]相方側にサーフェス10番を表示。\i[2,wait]この文章はサーフェス10番内のアニメーション2番を表示し終わってから表示。
```
