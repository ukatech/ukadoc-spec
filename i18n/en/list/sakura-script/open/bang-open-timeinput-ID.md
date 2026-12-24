# `\![open,timeinput,ID,表示時間,時,分,秒,オプション]`

**カテゴリ:** Open command

Opens a time input InputBox.<br />
The hour, minute, and second are initial values in 24-hour format. If omitted, they default to the current time. If only trailing fields are omitted, they default to their current values.<br />
The input value is placed in Reference1 of OnUserInput as a comma-separated "hour,minute,second".<br />
[Options](bang-close-textareabox-ID.note.md) can be specified in the form --option=○○.

<br />
Otherwise, it behaves the same as [inputbox](bang-open-inputbox-ID.md).

**対応:** SSP

## 記述例

```sakurascript
\![open,timeinput,時間入力テスト,30000,23,45,12]初期値が23時45分12秒の時間入力InputBoxを開く。30秒でタイムアウトする。
```

```sakurascript
\![open,timeinput,時間入力テスト,--timeout=30000,"--text=23,45,12"] 上記と同じ(新オプション指定)
```
