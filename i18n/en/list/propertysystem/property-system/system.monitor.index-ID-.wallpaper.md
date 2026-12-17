# system.monitor.index(ID).wallpaper.(key)

**カテゴリ:** Property system

The OS desktop wallpaper set for the monitor identified by ID. The strings for (key) are as follows. ID is the same monitor number used by [system.monitor.index(ID).rect](system.monitor.index-ID-.rect.md) and similar properties.

- **path**: Full path to the wallpaper image. Empty for a solid-color background or if the path could not be obtained.<br />
  Due to Windows behavior, this may be the path to a cache created by the OS (such as TranscodedWallpaper or a Spotlight cache), rather than the original image file selected by the user.
- **fit**: Display style. One of center / tile / stretch / fit / fill / span. Because the OS does not store this per monitor, the value is currently the same for all monitors.

Even in [window mode](../../shiori-event/os-state/OnWindowModeChange.md), this property returns the OS wallpaper, not the container background. The wallpaper as seen by the ghost can be read from [system.wallpaper.(key)](system.wallpaper.md).<br />
Retrieval fails in environments that do not support per-monitor wallpapers (Windows 7 and earlier) or if no monitor has the specified ID.<br />
The values are the same as Reference6 onward of [OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md), except in window mode.

**対応:** SSP 2.9.51
