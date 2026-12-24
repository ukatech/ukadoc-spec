# `\![open,communicatebox]`

**カテゴリ:** Open commands

Opens the CommunicateBox.<br />
[OnCommunicate](../../shiori-event/inputbox/OnCommunicate.md) occurs when input is submitted. [OnCommunicateInputCancel](../../shiori-event/inputbox/OnCommunicateInputCancel.md) occurs when it is closed.<br />
In SSP only, default text can be specified after the command (in the form `\![open,communicatebox,テキスト]`). If omitted, the field is empty. In 2.9.52 and earlier, text specified in this form is not displayed, so use `--text=` instead.<br />
In SSP only, optional [options](bang-close-textareabox-ID.note.md) can be specified in the form --option=○○.

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\![open,communicatebox,テスト]CommunicateBoxを開く。最初から「テスト」の文字が入っている。
```

```sakurascript
\![open,communicatebox,--text=テスト]上記と同じ(オプション指定の書き方)
```
