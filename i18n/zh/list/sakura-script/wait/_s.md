# `\_s`

**カテゴリ:** 等待命令

同步段。<br />
在下一个`\_s`或`\e`之前，将消息显示在两个 balloon（`\0`和`\1`）中。要以其他 scope 为对象时，使用[`\_s[ID1,ID2,ID3...]`](_s-ID1-ID2-ID3.md)。

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\_s本体側と相方側が同時に喋る。\_s
```
