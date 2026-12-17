# OnDesktopWallpaperChange

**カテゴリ:** OS state event

Occurs when the desktop wallpaper is changed by the OS. *\[NOTIFY at startup / GET otherwise\]*<br />
This occurs when the user changes the wallpaper through personalization settings, as well as when a slideshow or Windows Spotlight changes it automatically, or when the theme changes.<br />
Since slideshows and Spotlight can change the wallpaper automatically as often as once per minute, changes triggered by either are reported by NOTIFY (cannot speak) even after startup.<br />
This is separate from [OnWallpaperChange](../file-drop/OnWallpaperChange.md), which occurs when the wallpaper is changed by dropping an image file. Both events occur when SSP itself changes the wallpaper (Reference1 is self). If responding to both, take care to avoid duplicate responses.<br />
In [window mode](OnWindowModeChange.md), the container background serves as the wallpaper for the ghost. A wallpaper change by the OS triggers this event only when the container background is "Desktop", not when it is white, gray, black, or an image. Instead, it occurs when the container background changes (through the container menu, [`\![set,wallpaper]`](../../sakura-script/event/bang-set-wallpaper.md), or [`\![restore,wallpaper]`](../../sakura-script/event/bang-restore-wallpaper.md)), or when switching window mode changes the background visible to the ghost. It does not occur when the same background is selected again.<br />
In perghost mode (one container per ghost), it occurs only when the background of the ghost's own container changes.

- **Reference0**: init (startup notification) or update (change after startup)
- **Reference1**: What triggered the change.<br />
  user: Changed by the user<br />
  slideshow: Automatic slideshow advancement<br />
  spotlight: Automatic Windows Spotlight update<br />
  theme: Changed as part of a theme switch<br />
  self: Changed by SSP itself (image DnD or restoration from a profile)<br />
  unknown: The wallpaper was changed, but the trigger cannot be determined<br />
  In window mode, changes through the container menu or by switching window mode are user, and changes through `\![set,wallpaper]` or `\![restore,wallpaper]` are self. If the container background is not "Desktop" at startup notification (init), this is unknown.
- **Reference2**: The full path to the current wallpaper image. Empty for a solid-color background or if the path could not be obtained.<br />
  Due to Windows behavior, this may be the path to a cache created by the OS (TranscodedWallpaper or the Spotlight cache) rather than the original image file selected by the user.<br />
  In window mode, this is the OS wallpaper path if the container background is "Desktop", the full path to the image if it is an image, or empty if it is white, gray, black, or a specified color without an image.
- **Reference3**: The full path to the previous wallpaper image. Empty if Reference0 is init.
- **Reference4**: Display style. One of center / tile / stretch / fit / fill / span.<br />
  In window mode, stretch-x / stretch-y are also possible if the container background is an image. If it is white, gray, or black, this is center.
- **Reference5**: Desktop background color. This color appears in the margins around the wallpaper. R,G,B separated by ASCII commas.<br />
  In window mode, this is the background color of the image if the container background is an image (the specified color, if any, or a color derived from the image otherwise), or the corresponding color if it is white, gray, or black.
- **Reference6～**: Wallpaper information for each monitor follows in the format below, with one entry per monitor. \[`\1`\] is byte value 1.<br />
  Monitor number\[`\1`\]Full path to wallpaper image\[`\1`\]Display style<br />
  Monitor numbers correspond to the order of Reference1 onward in [OnDisplayChangeEx](OnDisplayChangeEx.md) (Reference1 is monitor number 0).<br />
  Since the OS does not retain the display style per monitor, all entries currently have the same value (the same as Reference4).<br />
  In environments that do not support per-monitor wallpapers (Windows 7 and earlier), Reference6 onward is omitted.<br />
  In window mode, regardless of the container background type, only one entry (monitor number 0) is included, treating the container as a single screen.

The current wallpaper can also be read from [system.wallpaper.(キー)](../../propertysystem/property-system/system.wallpaper.md) in the property system (values corresponding to Reference2, Reference4, and Reference5) and [system.monitor.index(ID).wallpaper.(キー)](../../propertysystem/property-system/system.monitor.index-ID-.wallpaper.md) (the OS wallpaper for each monitor, corresponding to Reference6 onward).

**対応:** SSP 2.8.86
