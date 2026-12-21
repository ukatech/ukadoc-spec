# system.monitor.index(ID).wallpaper.(キー)

**カテゴリ:** 属性系统

**类型:** [显示器信息](type/monitor-info.md)（仅限 `system.monitor.index(ID)`）

ID 对应的显示器上设置的操作系统桌面壁纸。(キー) 中填写的字符串如下。ID 是与 [system.monitor.index(ID).rect](system.monitor.index-ID-.rect.md) 等相同的显示器编号。

- **path**: 壁纸图像的完整路径。纯色背景或获取失败时为空。<br />
  根据 Windows 的规格，该路径可能指向操作系统创建的缓存（TranscodedWallpaper 或聚焦缓存），而不是用户选择的原始图像文件。
- **fit**: 显示样式。为 center / tile / stretch / fit / fill / span 之一。由于操作系统不按显示器分别保存该值，目前所有显示器的值都相同。

即使在[窗口模式](../../shiori-event/os-state/OnWindowModeChange.md)下，此处读取的也是操作系统壁纸，而不是容器背景。ghost 看到的壁纸可通过 [system.wallpaper.(キー)](system.wallpaper.md) 读取。<br />
在无法处理各显示器壁纸的环境中（Windows 7及以前），以及 ID 对应的显示器不存在时，获取会失败。<br />
其值与 [OnDesktopWallpaperChange](../../shiori-event/os-state/OnDesktopWallpaperChange.md) 的 Reference6 及后续参数相同（窗口模式下除外）。

**対応:** SSP 2.9.51
