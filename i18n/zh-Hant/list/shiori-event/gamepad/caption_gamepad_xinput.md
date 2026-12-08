# Windows 上的 SSP 特有的 XInput 規格

Windows 上的 SSP 使用 XInput API 取得遊戲手把輸入，因此有以下限制。

- **支援的控制器**: 僅支援 XInput 相容遊戲手把（Xbox 系列控制器等）。無法辨識僅支援 DirectInput 的控制器。
- **同時連接數**: 最多 4 支。實體手把索引範圍為 0～3（\[2.9.45\] [按鍵指派](../../sakura-script/gamepad/notes_gamepad_keyassign.md)的虛擬遊戲手把為 4）。
- **OnGamepadAxisMove 的 Reference2（原始值）範圍**: 搖桿為 -32768～32767，扳機為 0～255。
