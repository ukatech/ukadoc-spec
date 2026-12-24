# `\![open,inputbox,ID,表示時間,テキスト,オプション,...]`

**カテゴリ:** 打开命令

打开 InputBox。<br />
确认时（按下 OK 按钮）触发 SHIORI 事件 [OnUserInput](../../shiori-event/inputbox/OnUserInput.md)。<br />
超过显示时间（超时）或按关闭按钮关闭时，触发 [OnUserInputCancel](../../shiori-event/inputbox/OnUserInputCancel.md)。<br />
如果 OnUserInputCancel 没有响应，且因显示时间到期而超时，则为确保兼容性，触发以 "timeout" 为输入文本的 OnUserInput。<br />
原本输入期间会禁止所有其他操作，但 SSP 中不会如此。

<br />
ID 存储在确认时触发的 OnUserInput 中，但如果 ID 以“On”开头，则触发以该 ID 命名的事件。参见[※ID](bang-close-textareabox-ID.note-2.md)。<br />
- **ID**: 如上所述。省略时 ID 为空。
- **显示时间**: 单位为毫秒。省略或指定为0以下的数值时，显示时间不受限制。
- **文本**: 打开时输入栏中的字符串（CROW 不支持）。省略时为空。
- **选项**: 仅 SSP 支持以 `--名前=値` 的形式指定[※选项](bang-close-textareabox-ID.note.md)。省略时无选项。一旦写入选项，其后的参数也必须以选项形式编写。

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
