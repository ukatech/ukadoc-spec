# `\![timernotifyother,時間,繰り返すか否か,ゴースト名,イベント名,r0,r1,r2...]`

**カテゴリ:** イベントコマンド

timerraiseotherと同じで、違いはこの通知イベントで何か値を返してもSSPに反映されないということのみ。ゴースト名の代わりにUUIDも指定できる点も同じ。

**対応:** SSP

## 記述例

```sakurascript
\![timernotifyother,30000,0,Emily/Phase4.5,OnRoastedPotate,sweet potato]Emily/Phase4.5が同時起動していれば、Emily/Phase4.5に30秒(30000ミリ秒)おきに繰り返しOnRoastedPotateを通知。Reference0には「sweet potato」が入っている。もしこの通知イベントでEmily/Phase4.5が何かトークをしても、バルーンには何も表示されない。
```
