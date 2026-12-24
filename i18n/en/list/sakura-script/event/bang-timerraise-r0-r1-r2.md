# `\![timerraise,時間,繰り返すか否か,イベント名,r0,r1,r2...]`

**カテゴリ:** Event command

Executes an event after the specified time has elapsed.

- **Time**: The waiting time in milliseconds. Values from 1 to 49 become 50. A value of 0 cancels the timer for the same event name.
- **Repeat**: A value of 0 causes the event to recur at the specified interval; 1 causes it to occur only once. This argument cannot be omitted.
- **Event name**: The event to execute.
- **r0,r1,r2...**: Values placed in Reference0 onward. If omitted, no references are supplied.

Timers for differently named events can run independently, but repeatedly setting a timer for an event with the same name overwrites it.<br />
Timers persist after a network update.

If the repeat argument is 0, the timer remains active until canceled or the ghost exits. If it is 1, the timer remains active until the specified event occurs.

**対応:** SSP

## 記述例

```sakurascript
\![timerraise,5000,1,OnTimerraiseTest,test]5秒(5000ミリ秒)後に、OnTimerraiseTestが発生する。さくらスクリプトが実行された瞬間から時間をカウントする。\![timerraise,0,1,OnTimerraiseTest]ここで先ほどのタイマー予約をキャンセル。
```
