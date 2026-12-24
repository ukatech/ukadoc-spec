# `\![timernotify,時間,繰り返すか否か,イベント名,r0,r1,r2...]`

**カテゴリ:** Event command

Same as timerraise, except that any value returned by this notification event is not reflected in SSP.

**対応:** SSP

## 記述例

```sakurascript
\![timernotify,5000,1,OnNotifyTest,test]5秒(5000ミリ秒)後にOnNotifyTestが通知され、Reference0に「test」が入っている。OnNotifyTestでトークを書いてもSSPに反映されない。
```
