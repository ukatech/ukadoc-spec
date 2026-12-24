# `\i[ID,wait]`

**カテゴリ:** Surface command

Displays the surface animation with the specified ID and waits for it to finish.<br />
A string defined by animation\*.name in surfaces.txt can be used instead of the ID.

If `wait` is omitted, this behaves like [`\i[ID番号]`](i-ID.md) and continues without waiting.

**対応:** SSP

## 記述例

```sakurascript
\1\s[10]相方側にサーフェス10番を表示。\i[2,wait]この文章はサーフェス10番内のアニメーション2番を表示し終わってから表示。
```
