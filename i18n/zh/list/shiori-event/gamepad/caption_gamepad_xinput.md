# Windows 上的 SSP 中 XInput 特有的规格

Windows 上的 SSP 使用 XInput API 获取游戏手柄输入，因此有以下限制。

- **支持的控制器**: 仅支持兼容 XInput 的游戏手柄（如 Xbox 系列控制器）。仅支持 DirectInput 的控制器无法识别。
- **同时连接数量**: 最多 4 台。实体手柄的索引范围为 0～3（\[2.9.45\] [按键分配](../../sakura-script/gamepad/notes_gamepad_keyassign.md)的虚拟游戏手柄为 4）。
- **OnGamepadAxisMove 的 Reference2（原始值）范围**: 摇杆为 -32768～32767，扳机为 0～255。
