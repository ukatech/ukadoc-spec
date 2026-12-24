# 開啟檔案 / 儲存檔案 / 選擇資料夾 / 選擇調色盤參數

全部都可以省略。

- **--title=文字**: 顯示在對話方塊標題列的文字<br />
  省略時，open 對話方塊為「Open File」、save 對話方塊為「Save File」、folder 對話方塊為空白、color 對話方塊為「色の設定」。
- **--dir=路徑**: 初始顯示的資料夾，以絕對路徑指定<br />
  省略時為上次在對話方塊中開啟的資料夾<br />
  路徑部分可使用以下項目指定 Windows 特殊資料夾<br />
  \_\_system_mydocument\_\_<br />
  \_\_system_mypictures\_\_<br />
  \_\_system_myvideo\_\_<br />
  \_\_system_mymusic\_\_<br />
  \_\_system_desktop\_\_
- **--filter=篩選條件**: 以 BMP|\*.bmp|其他|\*.png;\*.gif 的形式填寫<br />
  僅適用於 open 和 save 對話方塊。省略時為所有檔案（\*.\*）。
- **--ext=副檔名**: 儲存時的預設副檔名<br />
  僅適用於 save 對話方塊。省略時不補上副檔名。
- **--name=檔案名稱**: 儲存時的預設檔案名稱<br />
  僅適用於 save 對話方塊。省略時為空白。
- **--id=事件ID**: 傳送至 OnSystemDialog/OnSystemDialogCancel 的 ID<br />
  將事件 ID 設為以 On 開頭時，會觸發該 ID 的事件。Reference 的內容與 OnSystemDialog 相同。省略時 ID 為空。<br />
  Reference0 依對話方塊種類填入「open」「save」「folder」其中之一。
