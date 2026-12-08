# `\![gamepad,keyunassign,キー名]`

**カテゴリ:** 游戏手柄命令

移除通过 [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) 分配的按键。如果该键正被按住，则会发生其分配目标的释放事件（按钮为 `OnGamepadButtonUp`，轴为归零的 `OnGamepadAxisMove`）。移除最后一个分配时，也会发生 `OnGamepadDisconnected`。<br />
对于未分配的键、无法分配的键或未知的键名，不执行任何操作。

- **键名**: 格式与 [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) 相同。当两个键的名称相同时（如数字行和数字键盘的 `0`），会移除两者的分配。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyunassign,space]
```
