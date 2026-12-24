# `\![open,communicatebox]`

**カテゴリ:** 開啟指令

開啟 CommunicateBox。<br />
確認輸入後會觸發 [OnCommunicate](../../shiori-event/inputbox/OnCommunicate.md)。關閉時會觸發 [OnCommunicateInputCancel](../../shiori-event/inputbox/OnCommunicateInputCancel.md)。<br />
僅 SSP 可接續指定預設文字（格式為 `\![open,communicatebox,テキスト]`）。省略時為空白。在 2.9.52 以前的版本中，此格式的文字不會顯示，請使用 `--text=`。<br />
僅 SSP 可使用 --option=○○ 的格式指定[※選項](bang-close-textareabox-ID.note.md)。可省略。

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\![open,communicatebox,テスト]CommunicateBoxを開く。最初から「テスト」の文字が入っている。
```

```sakurascript
\![open,communicatebox,--text=テスト]上記と同じ(オプション指定の書き方)
```
