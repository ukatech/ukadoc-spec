# `\![anim,pause,ID]`

**カテゴリ:** Surface command

Pauses the surface animation identified by ID.

This remains in effect until the surface changes (when `\s[ID]` is executed).

**対応:** SSP

## 記述例

```sakurascript
\s[0]\i[200]長いアニメーションを再生中。\![anim,pause,200]ここで、一時停止。
```
