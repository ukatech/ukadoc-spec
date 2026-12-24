# `\![timernotifyother,時間,繰り返すか否か,ゴースト名,イベント名,r0,r1,r2...]`

**カテゴリ:** 事件命令

與 timerraiseother 相同，唯一的差異是即使此通知事件傳回任何值，也不會反映到 SSP。同樣可以使用 UUID 代替 ghost 名稱。

**対応:** SSP

## 記述例

```sakurascript
\![timernotifyother,30000,0,Emily/Phase4.5,OnRoastedPotate,sweet potato]Emily/Phase4.5が同時起動していれば、Emily/Phase4.5に30秒(30000ミリ秒)おきに繰り返しOnRoastedPotateを通知。Reference0には「sweet potato」が入っている。もしこの通知イベントでEmily/Phase4.5が何かトークをしても、バルーンには何も表示されない。
```
