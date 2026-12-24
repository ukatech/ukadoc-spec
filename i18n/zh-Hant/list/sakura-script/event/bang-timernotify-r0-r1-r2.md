# `\![timernotify,時間,繰り返すか否か,イベント名,r0,r1,r2...]`

**カテゴリ:** 事件命令

與 timerraise 相同，唯一的差異是即使此通知事件傳回任何值，也不會反映到 SSP。

**対応:** SSP

## 記述例

```sakurascript
\![timernotify,5000,1,OnNotifyTest,test]5秒(5000ミリ秒)後にOnNotifyTestが通知され、Reference0に「test」が入っている。OnNotifyTestでトークを書いてもSSPに反映されない。
```
