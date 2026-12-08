# `\![gamepad,keyclear]`

**カテゴリ:** 游戏手柄命令

移除此 ghost 通过 [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) 分配的所有按键。对于正在按住的键，会发生释放事件（按钮为 `OnGamepadButtonUp`，轴为归零的 `OnGamepadAxisMove`），随后发生 `OnGamepadDisconnected`。没有分配时不执行任何操作。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyclear]
```
