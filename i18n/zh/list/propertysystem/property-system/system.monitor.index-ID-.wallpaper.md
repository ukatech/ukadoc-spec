# system.monitor.index(ID).wallpaper.(键)

**カテゴリ:** 属性系统

ID对应的显示器上设置的OS桌面壁纸。(键)中填写的字符串如下。ID与[system.monitor.index(ID).rect](system.monitor.index-ID-.rect.md)等使用的显示器编号相同。

- **path**: 壁纸图像的完整路径。如果是纯色背景或无法获取，则为空。<br />
  根据Windows的实现，获取到的可能不是用户选择的原始图像文件，而是OS创建的缓存(TranscodedWallpaper或聚焦缓存)路径。
- **fit**: 显示样式。为center / tile / stretch / fit / fill / span之一。由于OS不按显示器分别保存该值，目前所有显示器的值都相同。

即使在[窗口模式](../../shiori-event/os-state/OnWindowModeChange.md)下，这里读取的也是OS壁纸，而不是容器背景。ghost所见的壁纸可通过[system.wallpaper.(键)](system.wallpaper.md)读取。<br />
在不支持按显示器分别设置壁纸的环境(Windows 7及更早版本)中，或ID对应的显示器不存在时，获取会失败。<br />
其值与[OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md)的Reference6及后续参数相同(窗口模式下除外)。

**対応:** SSP 2.9.51
