# system.monitor.index(ID).wallpaper.(key)

**カテゴリ:** Property system

**Type:** [Monitor information](type/monitor-info.md) (`system.monitor.index(ID)` only)

The OS desktop wallpaper set for the monitor with the specified ID. The strings that can be specified as (key) are listed below. ID is the same monitor number used by [system.monitor.index(ID).rect](system.monitor.index-ID-.rect.md) and similar properties.

- **path**: The full path to the wallpaper image. Empty for a solid-color background or if retrieval fails.<br />
  Due to Windows behavior, this may be the path to a cache created by the OS (TranscodedWallpaper or the Spotlight cache) rather than the original image file selected by the user.
- **fit**: The display style. One of center / tile / stretch / fit / fill / span. Because the OS does not store this per monitor, the value is currently the same for all monitors.

In [window mode](../../shiori-event/os-state/OnWindowModeChange.md), this property also returns the OS wallpaper, not the container background. The wallpaper as seen by the ghost can be read using [system.wallpaper.(key)](system.wallpaper.md).<br />
Retrieval fails in environments that do not support per-monitor wallpapers (Windows 7 or earlier), or if no monitor exists with the specified ID.<br />
The values are the same as Reference6 onward in [OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md), except in window mode.

**対応:** SSP 2.9.51
