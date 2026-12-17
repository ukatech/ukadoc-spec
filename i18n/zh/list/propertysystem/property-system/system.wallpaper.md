# system.wallpaper.(键)

**カテゴリ:** 属性系统

ghost所见的桌面壁纸。(键)中填写的字符串如下。

- **path**: 壁纸图像的完整路径。如果是纯色背景或无法获取，则为空。<br />
  根据Windows的实现，获取到的可能不是用户选择的原始图像文件，而是OS创建的缓存(TranscodedWallpaper或聚焦缓存)路径。
- **fit**: 显示样式。为center / tile / stretch / fit / fill / span之一。<br />
  在窗口模式下，如果容器背景是图像，也可能为stretch-x / stretch-y。如果是白色、灰色或黑色，则为center。
- **color**: 桌面背景色，即壁纸留白处显示的颜色。R,G,B之间以半角逗号分隔。

在[窗口模式](../../shiori-event/os-state/OnWindowModeChange.md)下，ghost所见的壁纸是容器背景。如果容器背景为「桌面」，则使用OS壁纸；如果为图像，则使用该图像；如果指定为白色、灰色、黑色或无图像的其他颜色，则path为空，color为该颜色。perghost(每个ghost一个容器)模式下，返回发起读取的ghost所在容器的背景。<br />
其值与[OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md)的Reference2、4、5相同。壁纸更改时会触发该事件。<br />
各显示器的OS壁纸可通过[system.monitor.index(ID).wallpaper.(键)](system.monitor.index-ID-.wallpaper.md)读取。

**対応:** SSP 2.9.51
