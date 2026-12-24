# `\![execute,extractarchive,ファイル名,ディレクトリ名,オプション...]`

**カテゴリ:** 未分類指令

解壓縮 ZIP 檔案。建議使用完整路徑指定。若指定相對路徑，會解讀為相對於 ghost/master/ 的路徑。<br />
選項如下。

- **--event=事件識別碼**：指定事件識別碼後，會在繼續執行 Sakura Script 後續內容的同時解壓縮，並在完成後觸發事件。若識別碼以 On 開頭，會觸發該識別碼的事件；否則會觸發 OnExtractArchiveComplete 或 OnExtractArchiveFailure。省略時，腳本會停止執行，直到處理完成。
- **--password=密碼**：使用指定密碼解壓縮，不會詢問密碼。省略時視為無密碼，對需要密碼的 ZIP 檔案會解壓縮失敗。

處理後觸發的事件規格，請參閱 [OnExtractArchiveComplete](../../shiori-event/other/OnExtractArchiveComplete.md) 與 [OnExtractArchiveFailure](../../shiori-event/other/OnExtractArchiveFailure.md)。<br />
基於安全考量，解壓縮目的地僅限 SSP 管理的資料夾（ghost 資料夾、balloon 資料夾等在「資料夾」設定中指定的位置）及其下層。<br />
此外，此限制可能視需要加強，因此建議僅使用存放 ghost 自身資料的資料夾及其下層。

**対応:** SSP 選項指定功能自 2.7.23 起支援

## 記述例

```sakurascript
\![execute,extractarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4]Cドライブ直下にSSPがインストールされている場合、test.zipをemily4フォルダに解凍する。処理が完了するまでスクリプトの実行は停止する。
```

```sakurascript
\![execute,extractarchive,C:/SSP/ghost/test.zip,C:/SSP/ghost/emily4,--event=OnExtractComplete]非同期で解凍を実行し、完了時にOnExtractCompleteイベントが発生する。
```
