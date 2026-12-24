# `\![timernotifyplugin,時間,繰り返すか否か,プラグインのIDまたは名前,イベント名,r0,r1,r2...]`

**カテゴリ:** 事件命令

與 timerraiseplugin 相同，唯一的差異是即使此通知事件傳回任何值，也不會反映到 SSP。同樣可以指定 UUID。

**対応:** SSP

## 記述例

```sakurascript
\![timernotifyplugin,5000,1,スタンプ帳,OnStampAdd,[実行したゴーストのフォルダ]/ghost/master/stamp.png,マイスタンプ,スタンプを押したよ。よろしくね。]プラグイン「スタンプ帳」の登録イベントを、5秒(5000ミリ秒)後にnotifyで呼び出す。プラグイン実行で処理は行われるが、ゴースト側への返答は無視される。
```
