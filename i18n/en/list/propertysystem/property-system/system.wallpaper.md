# system.wallpaper.(key)

**カテゴリ:** Property system

The desktop wallpaper as seen by the ghost. The strings for (key) are as follows.

- **path**: Full path to the wallpaper image. Empty for a solid-color background or if the path could not be obtained.<br />
  Due to Windows behavior, this may be the path to a cache created by the OS (such as TranscodedWallpaper or a Spotlight cache), rather than the original image file selected by the user.
- **fit**: Display style. One of center / tile / stretch / fit / fill / span.<br />
  In window mode, stretch-x / stretch-y are also possible if the container background is an image. For white, gray, or black, the value is center.
- **color**: Desktop background color. The color shown around the wallpaper, as R,G,B separated by ASCII commas.

In [window mode](../../shiori-event/os-state/OnWindowModeChange.md), the container background is the wallpaper as seen by the ghost. If the container background is "desktop", it is the OS wallpaper; if it is an image, it is that image; if it is white, gray, black, or a specified color without an image, path is empty and color is that color. In perghost mode (one container per ghost), it is the background of the container containing the ghost that reads the property.<br />
The values are the same as Reference2, Reference4, and Reference5 of [OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md). This event occurs when the wallpaper changes.<br />
The OS wallpaper for each monitor can be read from [system.monitor.index(ID).wallpaper.(key)](system.monitor.index-ID-.wallpaper.md).

**対応:** SSP 2.9.51
