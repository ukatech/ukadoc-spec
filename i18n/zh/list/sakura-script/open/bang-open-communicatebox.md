# `\![open,communicatebox]`

**カテゴリ:** 打开命令

打开 CommunicateBox。<br />
确认输入后触发 [OnCommunicate](../../shiori-event/inputbox/OnCommunicate.md)。关闭时触发 [OnCommunicateInputCancel](../../shiori-event/inputbox/OnCommunicateInputCancel.md)。<br />
仅 SSP 支持在后面指定默认文本（格式为 `\![open,communicatebox,テキスト]`）。省略时为空。2.9.52 及更早版本不会显示以此形式指定的文本，请使用 `--text=`。<br />
仅 SSP 支持以 --option=○○ 的形式指定[※选项](bang-close-textareabox-ID.note.md)。可省略。

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\![open,communicatebox,テスト]CommunicateBoxを開く。最初から「テスト」の文字が入っている。
```

```sakurascript
\![open,communicatebox,--text=テスト]上記と同じ(オプション指定の書き方)
```
