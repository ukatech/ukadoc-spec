# `\![open,ipinput,ID,表示時間,IP1桁目,IP2桁目,IP3桁目,IP4桁目,オプション]`

**カテゴリ:** Open command

Opens an InputBox for entering an IP address.<br />
Each component is an initial value; omitted components default to 0.<br />
On Windows, only IPv4 addresses are accepted due to input box limitations.<br />
[Options](bang-close-textareabox-ID.note.md) can be specified in the form --option=○○.

<br />
Other behavior is the same as [inputbox](bang-open-inputbox-ID.md).

**対応:** SSP

## 記述例

```sakurascript
\![open,ipinput,IP入力テスト,30000,192,168,0,1]
```

```sakurascript
\![open,ipinput,IP入力テスト,--timeout=30000,"--text=192,168,0,1"]
```
