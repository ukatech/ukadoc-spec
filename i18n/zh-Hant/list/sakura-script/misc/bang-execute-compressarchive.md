# `\![execute,compressarchive,ファイル名,ディレクトリ名,オプション...]`

**カテゴリ:** 未分類指令

將資料夾壓縮成 ZIP 檔案。檔案名稱的副檔名為`.7z`時，會產生 7z 檔案。建議使用完整路徑指定。若指定相對路徑，則會解讀為相對於 ghost/master/ 的路徑。<br />
選項如下。

- **--event=事件識別碼**：指定事件識別碼時，會在繼續執行 Sakura Script 後續內容的同時進行壓縮，完成後觸發事件。若識別碼以 On 開頭，則觸發該識別碼的事件；否則觸發 OnCompressArchiveComplete 或 OnCompressArchiveFailure。省略時，腳本會停止執行，直到處理完成。
- **--password=密碼**：使用指定的密碼啟用 AES 加密 ZIP。省略時不加密。
- **--option=overwrite**：如果壓縮目的地的檔案已存在，則刪除後重新建立。如果同時省略`--option=overwrite`和`--option=append`，且檔案已存在，則不做任何變更並回報失敗。
- **--option=append**：如果壓縮目的地的檔案已存在，則將內容加入其中。如果其中已有同名檔案，則以新檔案取代（不區分大小寫）。如果壓縮目的地不存在，則建立新檔案。可用於 ZIP 和 7z（檔案名稱的副檔名為`.7z`時）。在 2.9.52 以前的版本中，加入 ZIP 會導致原有內容無法取出，因此只能用於 7z。

執行後的事件規格請參閱 [OnCompressArchiveComplete](../../shiori-event/other/OnCompressArchiveComplete.md)・[OnCompressArchiveFailure](../../shiori-event/other/OnCompressArchiveFailure.md)。

目錄名稱應指定為資料夾。\[SSP 2.9.33\] 如果不是資料夾（例如檔案路徑），則不會壓縮並回報失敗（若有指定`--event=`，失敗事件（OnCompressArchiveFailure，或在識別碼後加上`Failure`的事件）的`Reference1`會是`invalid parameter`）。<br />
基於安全性考量，壓縮目的地限制在 SSP 管理的資料夾（ghost 資料夾、balloon 資料夾等，在「資料夾」設定中指定的位置）之下。<br />
此外，由於此限制可能視需要加強，建議限定在存放 ghost 自身資料的資料夾之下。

**対応:** SSP 選項指定功能自 2.7.23 起支援

## 記述例

```sakurascript
\![execute,compressarchive,backup.zip,savedata,--option=append]ghost/master/savedataフォルダの中身を、ghost/master/backup.zipに追加する。
```

```sakurascript
\![execute,compressarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4]Cドライブ直下にSSPがインストールされている場合、Emily/Phase4.5のフォルダをtest.zipに圧縮してghostフォルダに置く。処理が完了するまでスクリプトの実行は停止する。
```

```sakurascript
\![execute,compressarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4,--event=OnCompressComplete]非同期で圧縮を実行し、完了時にOnCompressCompleteイベントが発生する。
```
