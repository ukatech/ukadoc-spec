# `\![execute,dropdefault,file,ファイルパス,ファイルパス...]` `\![execute,dropdefault,url,URL,種別]`

**カテゴリ:** 未分類指令

執行因 ghost 回應拖放事件而未執行的本體預設處理。<br />
用於接收拖放後先說些話，再將後續處理交給本體的情況。除了回應事件的指令碼中，也可以在選擇選項後等稍後的時機執行。

- **file**: 執行與未回應 [OnFileDrop2](../../shiori-event/file-drop/OnFileDrop2.md)（包括 OnFileDropEx、OnFileDrop 等）時相同的處理。圖片以圖片檢視器開啟，音訊與影片以媒體播放器開啟，封存檔以封存檔檢視器開啟。對於上述方式均無法開啟的檔案則不做任何處理（不會以關聯的應用程式開啟）。<br />
  檔案路徑可以直接傳入 OnFileDrop2 的 Reference0（以 byte 值 1 分隔），也可以用逗號分隔並列出多個路徑。路徑含有逗號時，須以 " " 包住。相對路徑以 ghost 的資料夾（ghost/master）為基準。<br />
  目錄原本就沒有 ghost 未回應時的處理方式，因此第一個項目若是目錄，則不做任何處理。<br />
  nar 與 SSF 的安裝、桌布變更（[OnWallpaperChange](../../shiori-event/file-drop/OnWallpaperChange.md)）會在 OnFileDrop2 之前處理，因此此標籤不會執行這些處理。
- **url**: 執行與未回應 [OnURLQuery](../../shiori-event/url-drop/OnURLQuery.md) 時相同的處理。類型直接傳入 OnURLQuery 的 Reference3。<br />
  類型為 unknown 時不做任何處理。省略類型時，會根據 Content-Type 和檔案內容重新判別（會再次進行通訊以供判別）。<br />
  處理方式與 [`\![execute,install,url]`](bang-execute-install-url-URL.md) 相同，但之後觸發的 OnURLDropping 等事件，其 scope 編號會是執行此標籤的 scope。

對於此標籤開啟的圖片檢視器等，也會觸發 [OnPictureViewerOpen](../../shiori-event/file-drop/OnPictureViewerOpen.md)、[OnMediaPlayerOpen](../../shiori-event/file-drop/OnMediaPlayerOpen.md) 和 [OnArchiveViewerOpen](../../shiori-event/file-drop/OnArchiveViewerOpen.md)。Reference1（scope 編號）會是執行此標籤的 scope。

**対応:** SSP 2.9.10

## 記述例

```sakurascript
\0画像を見せてくれるの？\![execute,dropdefault,file,"C:/Users/user/Pictures/photo.png"]OnFileDrop2に応答して喋ったうえで、ドロップされた画像を画像ビューアーで開く。実際にはOnFileDrop2のReference0をそのまま渡す。
```

```sakurascript
\0ダウンロードするね。\![execute,dropdefault,url,http://ssp.shillest.net/ghost/emily4.nar,nar]OnURLQueryに応答して喋ったうえで、本来の処理(この場合はnarのダウンロードとインストール)を続ける。実際にはOnURLQueryのReference0とReference3をそのまま渡す。
```
