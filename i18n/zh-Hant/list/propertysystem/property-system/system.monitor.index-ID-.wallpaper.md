# system.monitor.index(ID).wallpaper.(キー)

**カテゴリ:** 屬性系統

**型別:** [螢幕資訊](type/monitor-info.md)（僅限 `system.monitor.index(ID)`）

ID 所指定螢幕上設定的 OS 桌面桌布。(キー) 可填入的字串如下。ID 與 [system.monitor.index(ID).rect](system.monitor.index-ID-.rect.md) 等使用相同的螢幕編號。

- **path**: 桌布圖片的完整路徑。若為純色背景或無法取得，則為空值。<br />
  由於 Windows 的規格限制，取得的路徑可能不是使用者選擇的原始圖片檔案，而是 OS 建立的快取（TranscodedWallpaper 或焦點快取）。
- **fit**: 顯示樣式。為 center / tile / stretch / fit / fill / span 其中之一。由於 OS 不會個別保存各螢幕的設定，目前所有螢幕的值都相同。

即使在[視窗模式](../../shiori-event/os-state/OnWindowModeChange.md)下，此處讀取的仍是 OS 的桌布，而非容器的背景。ghost 所看到的桌布可透過 [system.wallpaper.(キー)](system.wallpaper.md) 讀取。<br />
在無法處理各螢幕個別桌布的環境（Windows 7以前），以及 ID 所指定的螢幕不存在時，取得會失敗。<br />
值與 [OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md) 的 Reference6 及之後的值相同（視窗模式期間除外）。

**対応:** SSP 2.9.51
