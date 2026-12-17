# system.wallpaper.(鍵)

**カテゴリ:** 屬性系統

ghost 所看到的桌面桌布。(鍵)可填入的字串如下。

- **path**: 桌布影像的完整路徑。純色背景或無法取得時為空。<br />
  由於 Windows 的規格，取得的可能不是使用者選擇的原始影像檔案，而是 OS 建立的快取(TranscodedWallpaper 或焦點快取)路徑。
- **fit**: 顯示樣式。為 center / tile / stretch / fit / fill / span 其中之一。<br />
  在視窗模式下，若容器背景為影像，也可能是 stretch-x / stretch-y。若為白、灰、黑則為 center。
- **color**: 桌面背景色，即顯示於桌布空白處的顏色。以半形逗號分隔的 R,G,B。

在[視窗模式](../../shiori-event/os-state/OnWindowModeChange.md)下，ghost 的桌布即為容器背景。容器背景若為「桌面」，則使用 OS 桌布；若為影像，則使用該影像；若為白、灰、黑或未使用影像的指定顏色，則 path 為空，color 為該顏色。perghost(每個 ghost 一個容器)的情況下，使用執行讀取的 ghost 所在容器的背景。<br />
其值與[OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md)的 Reference2、4、5 相同。桌布變更時會觸發此事件。<br />
各顯示器的 OS 桌布可透過[system.monitor.index(ID).wallpaper.(鍵)](system.monitor.index-ID-.wallpaper.md)讀取。

**対応:** SSP 2.9.51
