# `\![open,dateinput,ID,表示時間,年,月,日,オプション]`

**カテゴリ:** Open command

Opens an InputBox for entering a date.<br />
Specify the display time in milliseconds.<br />
The year, month, and day are initial values. If omitted, the current date is used. If only trailing fields are omitted, their current values are used.<br />
When input is submitted, the SHIORI event [OnUserInput](../../shiori-event/inputbox/OnUserInput.md) occurs, and Reference1 contains "year,month,day" as comma-separated values.<br />
If the display time expires (times out) or the box is closed with the close button, [OnUserInputCancel](../../shiori-event/inputbox/OnUserInputCancel.md) occurs.<br />
[Options](bang-close-textareabox-ID.note.md) can be specified in the form --option=○○.<br />
Other behavior is the same as [inputbox](bang-open-inputbox-ID.md).

**対応:** SSP

## 記述例

```sakurascript
\![open,dateinput,日付入力テスト,30000,2012,12,23]初期値が2012年12月23日の年月日入力InputBoxを開く。30秒でタイムアウトする。
```

```sakurascript
\![open,dateinput,日付入力テスト,--timeout=30000,"--text=2012,12,23"] 上記と同じ(新オプション指定)
```
