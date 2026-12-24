# `\![set,trayballoon,オプション,オプション,オプション...]`

**カテゴリ:** Event command

Displays a balloon from the tray icon.<br />
OnTrayBalloonClick occurs when the balloon is dismissed by clicking it.<br />
OnTrayBalloonTimeout occurs when it times out or is closed with the close button.<br />
The available options are listed below.

On Windows 10 and later, if the file association setting is "shortcuts only" or higher, excluding kiosk mode and read-only mode, a toast notification is displayed instead of a balloon and remains in the notification center. Changes to the setting take effect on the next launch. In this case, nothing is displayed at the tray icon. If the conditions are not met or display fails, a balloon is displayed as before.<br />
For toast notifications, OnTrayBalloonClick occurs when clicked, and OnTrayBalloonTimeout occurs when closed with the close button or moved to the notification center after timing out. Clicking the notification after it has moved to the notification center does not trigger an event.\[2.9.14\]

- **--text=text**: The string to display in the balloon. Specify multiple times for multiple lines. (Required)
- **--title=title**: The balloon title. Defaults to the ghost's name.
- **--icon=icon setting name**: The icon to display in the balloon. One of `info`, `error`, `warning`, or `none` below. Defaults to the ghost's icon.<br />
  In toast notifications, the icon appears to the left of the body text.\[2.9.14\]
- **info**: Information icon
- **error**: Error icon
- **warning**: Warning icon
- **none**: None
- **--timeout=seconds**: Balloon display duration in seconds. Only values from 10 to 30 seconds are allowed. Defaults to 30. Ignored on Windows 7 and later. Also ignored for toast notifications.\[2.9.14\]

**対応:** SSP

## 記述例

```sakurascript
\![set,trayballoon,--text=何らかのエラーにより、処理が失敗しました,--title=エラーが発生しました,--icon=error]
```
