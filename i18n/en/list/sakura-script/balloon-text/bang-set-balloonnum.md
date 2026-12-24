# `\![set,balloonnum,ファイル名,現在の数,最大数]`

**カテゴリ:** balloon, text command

Displays the data format shown during file reception.<br />
The display appears in the balloon to which the current scope belongs.<br />
To clear it, omit all arguments or leave them empty.

- **File name**: The string to display. If omitted, the display is cleared.
- **Current count**: Defaults to 0. If omitted along with the maximum count, only the file name is displayed.
- **Maximum count**: Defaults to 0. If 0, only the current count is displayed instead of "current count/maximum count".

Since 2.6.67, this can also be displayed in the `\1` balloon and subsequent balloons.

Remains in effect until the ghost exits or a feature that normally uses this area, such as network update, is activated.

**対応:** SSP

## 記述例

```sakurascript
\![set,balloonnum,テスト表示,1,5]ファイル受信時の表示テスト。\![set,balloonnum,,,]表示内容削除。
```
