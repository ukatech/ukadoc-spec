# Key assignments

This mechanism assigns keyboard keys to gamepad buttons and axes and reports presses and releases as [gamepad events](../../shiori-event/gamepad/index.md).<br />
[OnKeyPress](../../shiori-event/other/OnKeyPress.md) only reports the instant a key is pressed, does not report its release, and includes auto-repeat while the key is held. With key assignments, presses (`OnGamepadButtonDown`) and releases (`OnGamepadButtonUp`) always arrive in pairs, holding a key does not repeat the event, and multiple simultaneous key presses can be tracked as state. This allows real-time keyboard controls to use the same handlers as a physical gamepad.<br />
Introduced in \[2.9.45\].

## Virtual gamepad

Assigned key operations arrive as operations on a **virtual gamepad** with pad index `4` (physical devices use 0–3). The final Reference of each event contains `keyboard` as the input source (physical devices use `xinput`).

- `OnGamepadConnected` / `OnGamepadDisconnected`: Reference0 = `4`, Reference1 = `keyboard`
- `OnGamepadButtonDown` / `OnGamepadButtonUp`: Reference0 = `4`, Reference1 = [button name](../../shiori-event/gamepad/caption_gamepad_button.md), Reference2 = `keyboard`
- `OnGamepadAxisMove`: Reference0 = `4`, Reference1 = [axis name](../../shiori-event/gamepad/caption_gamepad_axis.md), Reference2 = raw value, Reference3 = normalized value, Reference4 = `keyboard`

`OnGamepadConnected` occurs when the first key is assigned by that ghost. `OnGamepadDisconnected` occurs when the last assignment is removed (using [`\![gamepad,keyunassign]`](bang-gamepad-keyunassign.md) or [`\![gamepad,keyclear]`](bang-gamepad-keyclear.md)). Both occur shortly after the tag is executed, not during its execution.

## Usage

The ghost registers the assignments. Key events are delivered **only to the ghost that registered the assignments**. Nothing changes for ghosts that have not registered assignments (`OnKeyPress` is still delivered as before).<br />
It is best to register assignments in the response to [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md) (which occurs whenever SHIORI is loaded, including on reload). Since `OnInitialize` is a NOTIFY, `Value` is not played, but tags such as `\![gamepad,keyassign]` can be executed in a NOTIFY, so they are executed if returned in the [ValueNotify header](../../../spec/shiori3/response.md). They can also be written in the response script for a normal event such as `OnBoot`, but `OnBoot` does not occur when SHIORI is reloaded, so register them in `OnInitialize` if they must be registered again after a reload.

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]
```

In YAYA, assigning the script to the variable `res_valuenotify` in `OnInitialize` returns it as the ValueNotify header (for other SHIORI implementations, see their respective specifications).

```
OnInitialize
{
	res_valuenotify = "\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,space,A]"
}
```

- Assignments are state associated with each ghost (SHIORI) session and are not saved. All assignments are cleared when SHIORI is unloaded (when the ghost closes or is switched, or when SHIORI is reloaded), so register them again on each startup and reload.
- Switching shells or balloons, or using `\![reload,shell]`, does not clear them.
- `\![gamepad,...]` in externally sent scripts (such as unauthorized SSTP) is ignored.
- An `OnGamepadConnected` event caused by registration during ghost loading (such as in `OnInitialize`) is delivered after the ghost becomes available, with a short delay (up to about 5 seconds).
- The ghost itself must provide any interface for users to choose keys, such as a settings screen. SSP does not change assignments.

## Delivery scope

- Input is limited to key input delivered to a ghost window while any ghost running in SSP is in the foreground (has focus). Keys pressed while using another application are not delivered (SSP does not continuously monitor the keyboard).
- Each ghost that assigned a key receives events according to its own assignments, **regardless of which ghost owns the window where the key was pressed** (not just the ghost whose window received the input). If multiple ghosts have assigned the same key, all of them receive it.
- Physical gamepad events are still delivered to all ghosts as before.

### Why focus is required

Physical gamepad events are delivered even when SSP is not in the foreground. Keyboard key assignments work only when key input reaches a foreground SSP ghost window; they do not work while another application is in use. This is intentional and cannot be changed by ghost or user settings.

!!! note "Design rationale"
    - Unlike a gamepad, a keyboard is an input device shared by all applications. If SSP could capture keys typed in other applications, it would be equivalent to a keylogger, allowing SSP ghosts to see passwords and messages being entered.
    - Ghosts are programs created by third parties and can communicate over a network. With a mechanism that lets ghost tags determine key assignments, allowing input without focus would let a ghost send entered text elsewhere simply by assigning all letter keys. A ghost's declarations alone cannot make this safe.
    - Even if the keys could be captured, they would also reach the foreground application. Capturing `W` `A` `S` `D` in the background would also type those characters into the foreground application, making background control with character keys impractical.
    - For these reasons, SSP does not monitor the keyboard (through OS hooks or continuous key-state polling) and uses only key input delivered to SSP windows. If any ghost window has focus, ghosts that assigned a key receive it regardless of which ghost window received the key press.

    To control a ghost in the background, use a physical gamepad.

## Press and release

- Auto-repeat does not cause repeated press events while a key is held.
- When multiple keys are assigned to the same button, the button remains pressed as long as any one of them is held and is released when all are released. Axes are handled similarly when multiple keys are assigned to the same side.
- If a key release becomes undeliverable to SSP while the key is held, SSP treats it as a release and generates `OnGamepadButtonUp` / `OnGamepadAxisMove` (return to zero). This occurs in the following cases:
  - SSP becomes inactive (the user switches to another application).
  - Focus moves to another SSP window (such as a settings screen that does not receive key input), and the held key is released there.
  - The assignment for a held key is removed.
  - The ghost enters the cache (assignments remain).
- However, when SHIORI is unloaded, assignments are discarded without generating release events or `OnGamepadDisconnected`.

## Axes

- For sticks, assign separate keys to the `-` and `+` sides. Values are limited to `-32767` / `0` / `32767` (normalized values `-1.0` / `0.0` / `1.0`) and do not change gradually. The value is `0` when keys for both sides are pressed simultaneously.
- For triggers, the value is `255` (normalized value `1.0`) while the key is held and `0` when released.
- `OnGamepadAxisMove` occurs only when the value changes (including a return to zero). Diagonal input is not normalized (`W`+`D` produces a length of 1.41 times the normal length), so the ghost must do this if needed.

## Relationship to OnKeyPress

- **Keys assigned by a ghost no longer generate `OnKeyPress` for that ghost.** This prevents duplicate reactions; removing the assignment restores the original behavior.
- Assigned keys take priority over other SSP key operations. If `Enter` or arrow keys are assigned, they no longer operate balloon choices (`Enter` or `Ctrl`+arrow) for that ghost. If `Shift` is assigned, `Shift` no longer works for region selection mode.
- While a key that overlaps with the speed-up key (`Talk.SpeedUpKey` in settings; default is `Ctrl`) is assigned, fast-forwarding that ghost's script does not work. Assigning `control` affects both left and right `Ctrl`; even if only `control-left` is assigned, fast-forwarding stops if the speed-up key is set to `Ctrl` without distinguishing left from right.

## Keys that cannot be assigned

The following keys cannot be assigned (tags specifying them are ignored; `keyassign` records a warning in the error log).

- `alt`, `alt-left`, `alt-right` (interfere with the system menu)
- `f10`, `f11` (`f11` is used to toggle full-screen mode)
- `printscreen`
- Windows key, application key (menu key), and other keys without names in the [key name list](../../shiori-event/other/caption_keyname.md)

`escape` can be assigned, but in full-screen mode it is used to exit full-screen mode and is not delivered to the assignment.

## Notes

- **While Japanese input (IME) is on, character key input does not generate gamepad events.** The IME receives character keys first, and the application receives them only as virtual key code 229 (`VK_PROCESSKEY`), so assigned character keys such as `W` `A` `S` `D` do not work (`OnKeyPress` behaves the same way). Ghosts that use character keys for game-like controls should instruct users to turn off the IME while using those controls. Non-character keys such as function keys, arrow keys, `Space`, and `Shift` may still be delivered while the IME is on.
- The number of simultaneous key presses that can be detected correctly depends on the keyboard (some models miss certain combinations).
- If a Windows accessibility prompt such as Sticky Keys (pressing `Shift` 5 times) appears during key operations, the foreground window changes and held keys are treated as released.
- When supporting both physical gamepads and keyboard input, the input source can be distinguished by Reference0 (0–3 for physical devices, 4 for virtual) or the final Reference (`xinput` or `keyboard`).
