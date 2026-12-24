# `\i[ID,wait]`

**カテゴリ:** surface 指令

顯示指定 ID 編號的 surface 動畫，並等待其完成。<br />
可以使用 surfaces.txt 的 animation\*.name 定義的字串取代 ID。

省略 `wait` 時與 [`\i[ID番号]`](i-ID.md) 相同，不會等待，直接繼續執行。

**対応:** SSP

## 記述例

```sakurascript
\1\s[10]相方側にサーフェス10番を表示。\i[2,wait]この文章はサーフェス10番内のアニメーション2番を表示し終わってから表示。
```
