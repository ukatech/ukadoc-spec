# OnDesktopWallpaperChange

**カテゴリ:** OS 狀態事件

OS 端的桌面桌布變更時觸發。*\[啟動時為 NOTIFY／其他情況為 GET\]*<br />
除了使用者透過個人化設定等方式變更桌布，投影片放映或 Windows 焦點自動更換桌布，以及切換佈景主題時也會觸發。<br />
由於投影片放映和 Windows 焦點最短每分鐘自動切換一次，因此由這兩者觸發時，即使已啟動也會以 NOTIFY（無法發話）通知。<br />
這是與透過拖放圖片檔案變更桌布時觸發的 [OnWallpaperChange](../file-drop/OnWallpaperChange.md) 不同的事件；SSP 自行變更桌布時（Reference1 為 self）兩者都會觸發。若對兩者都做出反應，請注意避免重複處理。<br />
在[視窗模式](OnWindowModeChange.md)下，對 ghost 而言，桌布是容器的背景。只有容器背景為「桌面」時，OS 端的桌布變更才會觸發此事件；背景為白色、灰色、黑色或圖片時則不會。此時會在容器背景切換時（透過容器選單、[`\![set,wallpaper]`](../../sakura-script/event/bang-set-wallpaper.md)、[`\![restore,wallpaper]`](../../sakura-script/event/bang-restore-wallpaper.md)），以及因切換視窗模式而使 ghost 看到的背景改變時觸發。僅重新選取相同背景不會觸發。<br />
在 perghost（每個 ghost 一個容器）模式下，只有所在容器的背景改變時才會觸發。

- **Reference0**: init（啟動時通知）或 update（啟動後的變更）
- **Reference1**: 變更的起因。<br />
  user：使用者變更<br />
  slideshow：投影片放映自動切換<br />
  spotlight：Windows 焦點自動更新<br />
  theme：隨佈景主題切換而變更<br />
  self：SSP 自行變更（拖放圖片、從設定檔還原）<br />
  unknown：確定已變更，但無法辨別起因<br />
  在視窗模式下，由容器選單或切換視窗模式造成的變更為 user，由 `\![set,wallpaper]`、`\![restore,wallpaper]` 造成的變更為 self。啟動時通知（init）若容器背景不是「桌面」，則為 unknown。
- **Reference2**: 目前桌布圖片的完整路徑。純色背景或無法取得時為空。<br />
  依 Windows 的規格，有時會是 OS 建立的快取（TranscodedWallpaper 或 Windows 焦點快取）路徑，而非使用者選取的原始圖片檔案路徑。<br />
  在視窗模式下，容器背景為「桌面」時是 OS 端的桌布，為圖片時是該圖片的完整路徑，為白色、灰色、黑色或未指定圖片而指定顏色時為空。
- **Reference3**: 前一張桌布圖片的完整路徑。Reference0 為 init 時為空。
- **Reference4**: 顯示樣式。為 center / tile / stretch / fit / fill / span 其中之一。<br />
  在視窗模式下，容器背景為圖片時也可能是 stretch-x / stretch-y。為白色、灰色、黑色時為 center。
- **Reference5**: 桌面背景色。即顯示在桌布留白處的顏色。以半形逗號分隔的 R,G,B。<br />
  在視窗模式下，容器背景為圖片時是其底色（有指定顏色則為該顏色，否則為從圖片求得的顏色），為白色、灰色、黑色時則為該顏色。
- **Reference6～**: 後續依照螢幕數量，以以下格式列出各螢幕的桌布資訊。\[`\1`\] 是位元組值 1。<br />
  螢幕編號\[`\1`\]桌布圖片的完整路徑\[`\1`\]顯示樣式<br />
  螢幕編號對應 [OnDisplayChangeEx](OnDisplayChangeEx.md) 的 Reference1～排列順序（Reference1 對應螢幕編號 0）。<br />
  由於 OS 不會為每個螢幕分別保存顯示樣式，目前所有螢幕的值都相同（與 Reference4 相同）。<br />
  在無法處理各螢幕桌布的環境（Windows 7 以前）中，不會附加 Reference6 之後的資料。<br />
  在視窗模式下，不論容器背景的類型為何，都只會將容器視為一個畫面，附加一筆資料（螢幕編號 0）。

目前的桌布也可從屬性系統的 [system.wallpaper.(キー)](../../propertysystem/property-system/system.wallpaper.md)（對應 Reference2、4、5 的值）及 [system.monitor.index(ID).wallpaper.(キー)](../../propertysystem/property-system/system.monitor.index-ID-.wallpaper.md)（各螢幕在 OS 端的桌布，對應 Reference6 之後的值）讀取。

**対応:** SSP 2.8.86
