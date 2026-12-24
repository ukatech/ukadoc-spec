# `\_s[ID1,ID2,ID3...]`

**カテゴリ:** Wait command

Starts a synchronize section for the scopes with the specified IDs.

At least two IDs are required. If omitted, `\0` and `\1` are used ([`\_s`](_s.md)).

**対応:** SSP

## 記述例

```sakurascript
\_s[0,2,3]本体側と3人目のキャラと4人目のキャラが同時に喋る。\_s
```
