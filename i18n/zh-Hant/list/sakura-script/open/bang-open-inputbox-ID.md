# `\![open,inputbox,ID,表示時間,テキスト,オプション,...]`

**カテゴリ:** 開啟指令

開啟 InputBox。<br />
確認時（按下 OK 按鈕）會觸發 SHIORI 事件 [OnUserInput](../../shiori-event/inputbox/OnUserInput.md)。<br />
超過顯示時間（逾時）或按下關閉按鈕關閉時，會觸發 [OnUserInputCancel](../../shiori-event/inputbox/OnUserInputCancel.md)。<br />
若 OnUserInputCancel 沒有回應且因超過顯示時間而逾時，為了確保相容性，會觸發以 "timeout" 為輸入文字的 OnUserInput。<br />
原本輸入時會限制所有其他操作，但 SSP 不會如此。

<br />
ID 會儲存在確認時觸發的 OnUserInput 中，但若 ID 以「On」開頭，則會觸發以該 ID 命名的事件。參閱[※ID](bang-close-textareabox-ID.note-2.md)。<br />
- **ID**: 如上所述。省略時 ID 為空。
- **顯示時間**: 單位為毫秒。省略或指定為0以下的數值時，顯示時間不受限制。
- **文字**: 開啟時輸入欄中已有的字串（CROW 不支援）。省略時為空白。
- **選項**: 僅 SSP 可用 `--名前=値` 的形式指定[※選項](bang-close-textareabox-ID.note.md)。省略時無選項。只要指定一個選項，其後的引數也必須以選項形式指定。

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
