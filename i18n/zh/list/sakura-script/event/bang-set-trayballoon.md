# `\![set,trayballoon,オプション,オプション,オプション...]`

**カテゴリ:** 事件命令

从托盘图标显示 balloon。<br />
点击 balloon 使其消失时触发 OnTrayBalloonClick。<br />
超时或使用关闭按钮关闭时触发 OnTrayBalloonTimeout。<br />
可指定的选项如下。

在 Windows 10 及更高版本中，如果文件关联设置为「仅快捷方式」或更高级别（不包括信息亭模式和只读模式；设置更改在下次启动时生效），则以 toast 通知代替 balloon 显示，并保留在通知中心。此时托盘图标处不会显示 balloon。不满足条件或显示失败时，则与以往一样以 balloon 显示。<br />
对于 toast 通知，点击时触发 OnTrayBalloonClick，使用关闭按钮关闭或超时移入通知中心时触发 OnTrayBalloonTimeout。移入通知中心后再点击不会触发事件。\[2.9.14\]

- **--text=文本**: balloon 中显示的字符串，多次指定可显示多行。（必需）
- **--title=标题**: balloon 的标题。省略时为 ghost 的名称。
- **--icon=图标设置名称**: balloon 中显示的图标设置。为下列 `info`、`error`、`warning`、`none` 之一。省略时使用 ghost 的图标。<br />
  在 toast 通知中，图标显示在正文左侧。\[2.9.14\]
- **info**: 信息图标
- **error**: 错误图标
- **warning**: 警告图标
- **none**: 无
- **--timeout=秒数**: balloon 的显示时间（单位为秒）。只能指定 10～30 秒。省略时为 30。在 Windows 7 及更高版本中会被忽略，在 toast 通知中也会被忽略。\[2.9.14\]

**対応:** SSP

## 記述例

```sakurascript
\![set,trayballoon,--text=何らかのエラーにより、処理が失敗しました,--title=エラーが発生しました,--icon=error]
```
