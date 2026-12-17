# system.monitor.index(ID).wallpaper.(鍵)

**カテゴリ:** 屬性系統

設定於 ID 所指定顯示器的 OS 桌面桌布。(鍵)可填入的字串如下。ID 是與[system.monitor.index(ID).rect](system.monitor.index-ID-.rect.md)等相同的顯示器編號。

- **path**: 桌布影像的完整路徑。純色背景或無法取得時為空。<br />
  由於 Windows 的規格，取得的可能不是使用者選擇的原始影像檔案，而是 OS 建立的快取(TranscodedWallpaper 或焦點快取)路徑。
- **fit**: 顯示樣式。為 center / tile / stretch / fit / fill / span 其中之一。由於 OS 不會為各顯示器分別保存，目前所有顯示器的值皆相同。

即使在[視窗模式](../../shiori-event/os-state/OnWindowModeChange.md)下，此處讀取的也是 OS 桌布，而非容器背景。ghost 所看到的桌布可透過[system.wallpaper.(鍵)](system.wallpaper.md)讀取。<br />
在無法處理各顯示器桌布的環境(Windows 7 以前)中，或 ID 所指定的顯示器不存在時，取得會失敗。<br />
其值與[OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md)的 Reference6 之後相同(視窗模式期間除外)。

**対応:** SSP 2.9.51
