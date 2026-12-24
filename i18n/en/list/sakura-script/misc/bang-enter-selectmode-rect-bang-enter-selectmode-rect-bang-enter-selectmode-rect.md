# `\![enter,selectmode,モード(rect),左,上,右,下]\![enter,selectmode,モード(rect),当たり判定名]\![enter,selectmode,モード(rect)]`

**カテゴリ:** Miscellaneous command

Starts selection mode. When executed, transparent areas are also displayed, and a region can be selected by dragging the mouse.<br />
After execution, [OnSelectModeBegin](../../shiori-event/select-region-mode/OnSelectModeBegin.md) is executed. See also OnSelectModeMouseUp, OnSelectModeMouseDown, OnSelectModeCancel, and OnSelectModeComplete.<br />
Currently, only "rect", indicating rectangular selection mode, can be specified. Omitting it has the same effect as specifying rect.<br />
An initial selection can be specified after the mode. Enter coordinates or the name of a collision region whose size the selection should match. If omitted, nothing is selected initially.<br />
In this mode, the surface is not redrawn. Sakura Script (`\s[ID]`) and dressup do not change the display, but their changes are applied and drawn when `\![leave,selectmode]` is executed.

Remains active until the ghost exits.

**対応:** SSP

## 記述例

```sakurascript
\![enter,selectmode,rect,head]セレクトモードを開始する。判定名headの範囲が初期選択されている。
```
