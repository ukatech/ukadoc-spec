# `\![enter,selectmode,モード(rect),左,上,右,下]\![enter,selectmode,モード(rect),当たり判定名]\![enter,selectmode,モード(rect)]`

**カテゴリ:** 未分类命令

启动选择模式。执行后透明部分也会显示，可以通过拖动鼠标指定区域。<br />
执行后会运行 [OnSelectModeBegin](../../shiori-event/select-region-mode/OnSelectModeBegin.md)。另请参见 OnSelectModeMouseUp、OnSelectModeMouseDown、OnSelectModeCancel、OnSelectModeComplete。<br />
目前只能指定表示矩形选择模式的 "rect"。未指定时也按指定了 rect 处理。<br />
可在模式参数之后指定选择区域的初始位置。填入坐标或希望设置为相同大小的碰撞判定名称。省略时，以未选择任何区域的状态开始。<br />
在此模式下，surface 不会重绘。即使执行 Sakura Script（`\s[ID]`）或 dressup，显示也不会改变，但更改已生效，并会在执行 `\![leave,selectmode]` 时绘制。

在 ghost 退出前有效。

**対応:** SSP

## 記述例

```sakurascript
\![enter,selectmode,rect,head]セレクトモードを開始する。判定名headの範囲が初期選択されている。
```
