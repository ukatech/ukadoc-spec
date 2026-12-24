# `\![execute,schedule-add,オプション,オプション,オプション...]`

**カテゴリ:** 未分類指令

在 ghost 用的行事曆中登錄一筆行程。登錄的行程會顯示在 SSP 的日曆中，並與使用者的行程一樣，列入今日行程及 [OnSchedule5MinutesToGo](../../shiori-event/calendar/OnSchedule5MinutesToGo.md) 的處理對象。<br />
ghost 用的行事曆儲存在與使用者行程及行程 sensor 不同的檔案（data/schedule/ghost/schedule.ics）中，並由所有 ghost 共用。也可以覆寫或刪除其他 ghost 登錄的行程。<br />
使用者可以在日曆上檢視，但無法編輯。可透過日曆選單的「全部刪除」→「ghost 登錄的行程」批次刪除。<br />
結果由 [OnExecuteScheduleComplete](../../shiori-event/other-communication/OnExecuteScheduleComplete.md) 通知，失敗時由 [OnExecuteScheduleFailure](../../shiori-event/other-communication/OnExecuteScheduleFailure.md) 通知。無法在透過 SSTP 等方式從外部傳送的腳本中執行。

選項如下。`--summary=` 和 `--start=` 不可省略。

- **--summary=標題**: 行程標題（SUMMARY）。
- **--start=日期時間**: 開始日期時間。yyyymmdd 表示全天行程，yyyymmddThhmm 或 yyyymmddThhmmss 表示包含時間（本地時間）。分隔用的 - 和 : 會被忽略。
- **--end=日期時間**: 結束日期時間。格式與 --start 相同。省略時為僅在開始日當天的行程。
- **--uid=UID**: 行程的識別子。只能使用不含空白的半形英數字及符號。若存在相同 UID 的行程則會取代。省略時由 SSP 指派，並透過 OnExecuteScheduleComplete 回傳。
- **--description=說明**: DESCRIPTION。省略時無。
- **--location=地點**: LOCATION。省略時無。
- **--url=URL**: URL。省略時無。
- **--categories=分類**: CATEGORIES。多個值以逗號分隔（會直接儲存為 iCal 的 CATEGORIES 值）。省略時無。
- **--status=狀態**: STATUS（CONFIRMED / TENTATIVE / CANCELLED）。省略時無。
- **--type=種類**: 行程種類。會放入 [OnSchedule5MinutesToGo](../../shiori-event/calendar/OnSchedule5MinutesToGo.md) 等事件的 Reference0。省略時無。
- **--rrule=規則**: 重複規則（RRULE 的值部分，例如 FREQ=WEEKLY;BYDAY=MO）。省略時無。
- **--exdate=日期**: 從重複行程中排除的日期（yyyymmdd）。多個日期以逗號分隔。省略時無。
- **--notify=分鐘**: 提前多少分鐘通知。省略時依照 SSP 的設定。
- **--script=腳本**: 附加於行程的 Sakura Script。通知時及讀取行程時會執行。省略時無。
- **--event=事件ID**: 指定以 On 開頭的 ID 時，結果的事件名稱會變成該 ID（失敗時為在 ID 後加上 Failure 的名稱）。省略時會觸發 [OnExecuteScheduleComplete](../../shiori-event/other-communication/OnExecuteScheduleComplete.md) 等事件。

指定包含逗號的值（如 --rrule、--exdate、--categories）時，請以 " " 將整個引數括住。

**対応:** SSP 2.8.91

## 記述例

```sakurascript
\![execute,schedule-add,--uid=myghost-meeting,--summary=打ち合わせ,--start=20261001T1000,--end=20261001T1100,"--rrule=FREQ=WEEKLY;BYDAY=TH",--notify=10,--event=OnMyScheduleAdded]2026年10月1日から毎週木曜10時の予定を登録し、10分前に通知させる。
```

```sakurascript
\![execute,schedule-add,--summary=記念日,--start=20261224,--rrule=FREQ=YEARLY]毎年12月24日の終日予定を登録する。
```
