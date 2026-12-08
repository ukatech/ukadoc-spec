# XInput-specific behavior in SSP on Windows

SSP on Windows uses the XInput API to obtain gamepad input. This imposes the following restrictions.

- **Supported controllers**: XInput-compatible gamepads only, such as Xbox controllers. DirectInput-only controllers are not recognized.
- **Simultaneous connections**: Up to 4. Physical gamepad indexes range from 0 to 3 (\[2.9.45\] the [key assignment](../../sakura-script/gamepad/notes_gamepad_keyassign.md) virtual gamepad uses 4).
- **OnGamepadAxisMove Reference2 (raw value) range**: -32768 to 32767 for sticks and 0 to 255 for triggers.
