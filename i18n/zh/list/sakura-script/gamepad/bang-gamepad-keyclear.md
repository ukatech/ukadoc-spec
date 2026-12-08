# `\![gamepad,keyclear]`

**カテゴリ:** 游戏手柄命令

解除此 ghost 通过 [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) 分配的所有按键。正在按下的按键会触发释放事件（按钮为 `OnGamepadButtonUp`，轴为回零的 `OnGamepadAxisMove`），随后触发 `OnGamepadDisconnected`。没有分配时不执行任何操作。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyclear]
```
