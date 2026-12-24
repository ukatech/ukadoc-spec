# `\![execute,schedule-add,オプション,オプション,オプション...]`

**カテゴリ:** 未分类命令

在 ghost 专用日程表中注册一条日程。注册的日程会显示在 SSP 的日历中，与用户日程一样，属于今日日程及 [OnSchedule5MinutesToGo](../../shiori-event/calendar/OnSchedule5MinutesToGo.md) 的处理对象。<br />
ghost 专用日程表保存在独立于用户日程和日程传感器的文件（data/schedule/ghost/schedule.ics）中，由所有 ghost 共享。其他 ghost 注册的日程也可以覆盖或删除。<br />
用户可以在日历中查看，但不能编辑。可以通过日历菜单“全部删除”→“ghost 注册的日程”批量删除。<br />
结果通过 [OnExecuteScheduleComplete](../../shiori-event/other-communication/OnExecuteScheduleComplete.md) 通知，失败时通过 [OnExecuteScheduleFailure](../../shiori-event/other-communication/OnExecuteScheduleFailure.md) 通知。不能在通过 SSTP 等从外部发送的脚本中执行。

选项如下。`--summary=`和`--start=`不可省略。

- **--summary=标题**: 日程标题（SUMMARY）。
- **--start=日期时间**: 开始日期时间。yyyymmdd 表示全天日程，yyyymmddThhmm 或 yyyymmddThhmmss 表示带时间的日程（本地时间）。分隔符 - 和 : 会被忽略。
- **--end=日期时间**: 结束日期时间。格式与 --start 相同。省略时，日程仅持续开始日期当天。
- **--uid=UID**: 日程标识符。只能使用不含空格的半角英文字母、数字和符号。如果存在相同 UID 的日程，则将其替换。省略时由 SSP 分配，并通过 OnExecuteScheduleComplete 返回。
- **--description=说明**: DESCRIPTION。省略时无。
- **--location=地点**: LOCATION。省略时无。
- **--url=URL**: URL。省略时无。
- **--categories=分类**: CATEGORIES。多个分类用逗号分隔（原样保存为 iCal 的 CATEGORIES 值）。省略时无。
- **--status=状态**: STATUS（CONFIRMED / TENTATIVE / CANCELLED）。省略时无。
- **--type=种类**: 日程种类。填入 [OnSchedule5MinutesToGo](../../shiori-event/calendar/OnSchedule5MinutesToGo.md) 等事件的 Reference0。省略时无。
- **--rrule=规则**: 重复规则（RRULE 的值部分，例如 FREQ=WEEKLY;BYDAY=MO）。省略时无。
- **--exdate=日期**: 从重复日程中排除的日期（yyyymmdd）。多个日期用逗号分隔。省略时无。
- **--notify=分钟数**: 提前多少分钟通知。省略时遵循 SSP 的设置。
- **--script=脚本**: 附加到日程的 Sakura Script。在通知时及读取日程时执行。省略时无。
- **--event=事件 ID**: 指定以 On 开头的 ID 时，结果事件名将使用该 ID（失败时在 ID 后加上 Failure）。省略时触发 [OnExecuteScheduleComplete](../../shiori-event/other-communication/OnExecuteScheduleComplete.md) 等事件。

指定包含逗号的值（如 --rrule、--exdate、--categories）时，请用 " " 括起整个参数。

**対応:** SSP 2.8.91

## 記述例

```sakurascript
\![execute,schedule-add,--uid=myghost-meeting,--summary=打ち合わせ,--start=20261001T1000,--end=20261001T1100,"--rrule=FREQ=WEEKLY;BYDAY=TH",--notify=10,--event=OnMyScheduleAdded]2026年10月1日から毎週木曜10時の予定を登録し、10分前に通知させる。
```

```sakurascript
\![execute,schedule-add,--summary=記念日,--start=20261224,--rrule=FREQ=YEARLY]毎年12月24日の終日予定を登録する。
```
