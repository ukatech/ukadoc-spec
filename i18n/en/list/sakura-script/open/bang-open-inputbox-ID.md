# `\![open,inputbox,ID,表示時間,テキスト,オプション,...]`

**カテゴリ:** Open command

Opens an InputBox.<br />
When the user confirms the input (by pressing the OK button), the SHIORI event [OnUserInput](../../shiori-event/inputbox/OnUserInput.md) is raised.<br />
If the display time elapses (a timeout occurs) or the user closes the box with the close button, [OnUserInputCancel](../../shiori-event/inputbox/OnUserInputCancel.md) is raised.<br />
If there is no response to OnUserInputCancel and the display time has elapsed, OnUserInput is raised with "timeout" as the input text for compatibility.<br />
While input is in progress, all other operations were previously blocked, but SSP does not behave this way.

<br />
The ID is stored in the OnUserInput event raised upon confirmation, but if the ID starts with "On", an event with the ID as its name is raised. See [※ID](bang-close-textareabox-ID.note-2.md).<br />
- **ID**: As described above. If omitted, the ID is empty.
- **Display time**: In milliseconds. If omitted or set to 0 or less, the display time is unlimited.
- **Text**: The string in the input field when it opens (not supported by CROW). If omitted, the field is empty.
- **Options**: SSP only. [※Options](bang-close-textareabox-ID.note.md) can be specified in the form `--名前=値`. If omitted, no options are set. Once an option is specified, all subsequent arguments must also be written as options.

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\![open,inputbox,インプットテスト,10000,テスト入力]「テスト入力」と初期入力されたInputBoxを開く。OKボタンを押すか、10秒経過で自動的に閉じる。
```

```sakurascript
\![open,inputbox,インプットテスト,--timeout=10000,--text=テスト入力] 上記と同じ(新オプション指定)
```

```sakurascript
\![open,inputbox,OnNameInput,--placeholder=あなたの名前] 空欄に「あなたの名前」と薄く表示されたInputBoxを開く。[2.9.10]
```
