# OnDesktopWallpaperChange

**カテゴリ:** OS状态事件

OS的桌面壁纸更改时触发。*\[启动时NOTIFY/其他情况GET\]*<br />
除用户通过个性化设置等更改壁纸外，幻灯片放映或Windows聚焦自动更换壁纸、切换主题时也会触发。<br />
幻灯片放映和Windows聚焦的自动切换间隔最短为1分钟，因此由这两者触发时，即使在启动后也会以NOTIFY（无法说话）通知。<br />
此事件与通过拖放图片文件更改壁纸时触发的[OnWallpaperChange](../file-drop/OnWallpaperChange.md)不同；当SSP自身更改壁纸（Reference1为self）时，两个事件都会触发。如果同时响应这两个事件，注意避免重复处理。<br />
在[窗口模式](OnWindowModeChange.md)下，对ghost而言，壁纸是容器的背景。仅当容器背景为“桌面”时，OS壁纸更改才会触发此事件；背景为白、灰、黑或图片时不会触发。此时，容器背景切换时（通过容器菜单、[`\![set,wallpaper]`](../../sakura-script/event/bang-set-wallpaper.md)、[`\![restore,wallpaper]`](../../sakura-script/event/bang-restore-wallpaper.md)）以及切换窗口模式导致ghost看到的背景改变时，也会触发此事件。仅重新选择相同背景不会触发。<br />
在perghost（每个ghost一个容器）模式下，仅当自身所在容器的背景改变时触发。

- **Reference0**: init（启动时通知）或update（启动后的更改）
- **Reference1**: 更改的原因。<br />
  user：用户更改<br />
  slideshow：幻灯片放映自动切换<br />
  spotlight：Windows聚焦自动更新<br />
  theme：随主题切换而更改<br />
  self：SSP自身更改（拖放图片、从配置文件恢复）<br />
  unknown：确定已更改，但无法判断原因<br />
  在窗口模式下，通过容器菜单或切换窗口模式引起的更改为user，通过`\![set,wallpaper]`或`\![restore,wallpaper]`引起的更改为self。启动时通知（init）中，如果容器背景不是“桌面”，则为unknown。
- **Reference2**: 当前壁纸图片的完整路径。纯色背景或无法取得时为空。<br />
  由于Windows的机制，此路径可能不是用户选择的原始图片文件，而是OS创建的缓存（TranscodedWallpaper或聚焦缓存）的路径。<br />
  在窗口模式下，容器背景为“桌面”时为OS壁纸的完整路径，为图片时为该图片的完整路径，为白、灰、黑或不带图片的指定颜色时为空。
- **Reference3**: 更改前的壁纸图片的完整路径。Reference0为init时为空。
- **Reference4**: 显示样式。center / tile / stretch / fit / fill / span 中的一个。<br />
  在窗口模式下，容器背景为图片时也可能为 stretch-x / stretch-y。为白、灰、黑时为 center。
- **Reference5**: 桌面背景色，即壁纸留白处显示的颜色。R,G,B 以半角逗号分隔。<br />
  在窗口模式下，容器背景为图片时为其底色（指定了颜色则为指定的颜色，否则为从图片计算出的颜色），为白、灰、黑时为对应颜色。
- **Reference6～**: 后续按显示器数量提供各显示器的壁纸信息，格式如下。\[`\1`\]为字节值1。<br />
  显示器编号\[`\1`\]壁纸图片的完整路径\[`\1`\]显示样式<br />
  显示器编号对应[OnDisplayChangeEx](OnDisplayChangeEx.md)中Reference1～的排列顺序（Reference1对应显示器编号0）。<br />
  由于OS不会按显示器分别保存显示样式，目前所有显示器的值都相同（与Reference4相同）。<br />
  在无法处理各显示器壁纸的环境中（Windows 7及更早版本），不附带Reference6及之后的值。<br />
  在窗口模式下，无论容器背景的类型如何，都只附带一条将容器视为单个屏幕的信息（显示器编号0）。

当前壁纸也可通过属性系统的[system.wallpaper.(键)](../../propertysystem/property-system/system.wallpaper.md)（对应Reference2、4、5的值）和[system.monitor.index(ID).wallpaper.(键)](../../propertysystem/property-system/system.monitor.index-ID-.wallpaper.md)（各显示器的OS壁纸，对应Reference6及之后的值）读取。

**対応:** SSP 2.8.86
