# `\![execute,schedule-add,オプション,オプション,オプション...]`

**カテゴリ:** Uncategorized command

Registers one event in the schedule for ghosts. The registered event appears in the SSP calendar and, like user events, is included in today's events and can trigger [OnSchedule5MinutesToGo](../../shiori-event/calendar/OnSchedule5MinutesToGo.md).<br />
The schedule for ghosts is stored in a separate file (data/schedule/ghost/schedule.ics) from user events and schedule sensors, and is shared by all ghosts. Events registered by other ghosts can also be overwritten or deleted.<br />
Users can view events on the calendar but cannot edit them. They can delete them all using the calendar menu: "Delete all" → "Events registered by ghosts".<br />
The result is reported by [OnExecuteScheduleComplete](../../shiori-event/other-communication/OnExecuteScheduleComplete.md), or [OnExecuteScheduleFailure](../../shiori-event/other-communication/OnExecuteScheduleFailure.md) on failure. It cannot be executed by scripts sent externally, such as via SSTP.

The options are as follows. `--summary=` and `--start=` are required.

- **--summary=title**: The event title (SUMMARY).
- **--start=date and time**: The start date and time. yyyymmdd specifies an all-day event; yyyymmddThhmm or yyyymmddThhmmss specifies an event with a time (local time). The separators - and : are ignored.
- **--end=date and time**: The end date and time. The format is the same as --start. If omitted, the event lasts only for the start date.
- **--uid=UID**: The event identifier. Only single-byte alphanumeric characters and symbols without whitespace are allowed. If an event with the same UID exists, it is replaced. If omitted, SSP assigns one and returns it in OnExecuteScheduleComplete.
- **--description=description**: DESCRIPTION. None if omitted.
- **--location=location**: LOCATION. None if omitted.
- **--url=URL**: URL. None if omitted.
- **--categories=categories**: CATEGORIES. Separate multiple values with commas (saved as-is as the iCal CATEGORIES value). None if omitted.
- **--status=status**: STATUS (CONFIRMED / TENTATIVE / CANCELLED). None if omitted.
- **--type=type**: The event type. Passed in Reference0 of events such as [OnSchedule5MinutesToGo](../../shiori-event/calendar/OnSchedule5MinutesToGo.md). None if omitted.
- **--rrule=rule**: Recurrence rule (the value portion of RRULE, e.g. FREQ=WEEKLY;BYDAY=MO). None if omitted.
- **--exdate=date**: Dates to exclude from recurrence (yyyymmdd). Separate multiple dates with commas. None if omitted.
- **--notify=minutes**: How many minutes in advance to notify. If omitted, uses the SSP setting.
- **--script=script**: Sakura Script attached to the event. Executed when notification occurs and when the event is read. None if omitted.
- **--event=event ID**: If an ID beginning with On is specified, the result event uses that ID as its name (on failure, the name is the ID followed by Failure). If omitted, events such as [OnExecuteScheduleComplete](../../shiori-event/other-communication/OnExecuteScheduleComplete.md) occur.

When specifying a value containing commas (such as --rrule, --exdate, or --categories), enclose the entire argument in " ".

**対応:** SSP 2.8.91

## 記述例

```sakurascript
\![execute,schedule-add,--uid=myghost-meeting,--summary=打ち合わせ,--start=20261001T1000,--end=20261001T1100,"--rrule=FREQ=WEEKLY;BYDAY=TH",--notify=10,--event=OnMyScheduleAdded]2026年10月1日から毎週木曜10時の予定を登録し、10分前に通知させる。
```

```sakurascript
\![execute,schedule-add,--summary=記念日,--start=20261224,--rrule=FREQ=YEARLY]毎年12月24日の終日予定を登録する。
```
