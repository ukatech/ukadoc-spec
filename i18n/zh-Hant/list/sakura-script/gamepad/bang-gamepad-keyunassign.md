# `\![gamepad,keyunassign,キー名]`

**カテゴリ:** 遊戲控制器指令

移除透過 [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) 指派的按鍵。若該按鍵正被按下，會觸發其指派目標的放開事件（按鈕為 `OnGamepadButtonUp`，軸為歸零的 `OnGamepadAxisMove`）。移除最後一個指派時，也會觸發 `OnGamepadDisconnected`。<br />
對於未指派的按鍵、無法指派的按鍵或未知的按鍵名稱，不會執行任何動作。

- **按鍵名稱**: 格式與 [`\![gamepad,keyassign]`](bang-gamepad-keyassign.md) 相同。當兩個按鍵具有相同名稱時（例如數字列與數字鍵盤的 `0`），會同時移除兩者的指派。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyunassign,space]
```
