# Key assignments

This mechanism assigns keyboard keys to gamepad buttons and axes and delivers presses and releases as [gamepad events](../../shiori-event/gamepad/index.md).<br />
[OnKeyPress](../../shiori-event/other/OnKeyPress.md) only reports the instant a key is pressed, does not report its release, and includes auto-repeat events while the key is held. With key assignments, presses (`OnGamepadButtonDown`) and releases (`OnGamepadButtonUp`) are always delivered in pairs, holding a key does not cause repeats, and simultaneous presses of multiple keys can be tracked as state. The same handlers used for physical gamepads can be used for real-time keyboard control.<br />
Introduced in \[2.9.45\].

## Virtual gamepad

Assigned key operations are delivered as operations on a **virtual gamepad** with pad index `4` (physical devices use 0–3). The last Reference of each event identifies the input source as `keyboard` (physical devices use `xinput`).

- `OnGamepadConnected` / `OnGamepadDisconnected`: Reference0 = `4`, Reference1 = `keyboard`
- `OnGamepadButtonDown` / `OnGamepadButtonUp`: Reference0 = `4`, Reference1 = [button name](../../shiori-event/gamepad/caption_gamepad_button.md), Reference2 = `keyboard`
- `OnGamepadAxisMove`: Reference0 = `4`, Reference1 = [axis name](../../shiori-event/gamepad/caption_gamepad_axis.md), Reference2 = raw value, Reference3 = normalized value, Reference4 = `keyboard`

`OnGamepadConnected` occurs when the first key is assigned for that ghost. `OnGamepadDisconnected` occurs when the last assignment is removed (using [`\![gamepad,keyunassign]`](bang-gamepad-keyunassign.md) or [`\![gamepad,keyclear]`](bang-gamepad-keyclear.md)). Both occur shortly after the tag finishes executing, not during execution.

## Usage

The ghost registers assignments. Key events are delivered **only to the ghost that registered the assignments**. Unregistered ghosts are unaffected (`OnKeyPress` is still delivered as before).<br />
It is recommended to register assignments in the response to [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md), which occurs each time SHIORI is loaded, including on reload. Because `OnInitialize` is a NOTIFY, `Value` is not played, but tags such as `\![gamepad,keyassign]` can execute even in a NOTIFY, so they are executed when returned in the [ValueNotify header](../../../spec/shiori3/response.md). They can also be written in the response script for a normal event such as `OnBoot`, but `OnBoot` does not occur when SHIORI is reloaded, so use `OnInitialize` to register them again after a reload.

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]
```

In YAYA, assigning to the variable `res_valuenotify` inside `OnInitialize` returns it as the ValueNotify header (for other SHIORI implementations, see their respective specifications).

```
OnInitialize
{
	res_valuenotify = "\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,space,A]"
}
```

- Assignments are per-run state for the ghost (SHIORI) and are not saved. They are all cleared when SHIORI is unloaded (when the ghost is closed or switched, or SHIORI is reloaded), so register them again on each start and reload.
- Switching shells or balloons or using `\![reload,shell]` does not clear them.
- `\![gamepad,...]` in scripts sent from external sources, such as unauthorized SSTP, is ignored.
- `OnGamepadConnected` registered during ghost loading (such as in `OnInitialize`) is delivered after the ghost becomes available, following a short delay of up to about 5 seconds.
- The ghost itself provides screens where users select keys, such as a settings screen. SSP does not change assignments.

## Delivery scope

- The only input source is keyboard input while SSP is in the foreground. Keys pressed while using another application are not delivered; SSP does not continuously monitor the keyboard.
- Each ghost that has assigned a key receives events according to its own assignments, **regardless of which ghost owns the window in which the key was pressed**. Delivery is not limited to the ghost whose window received the input. If multiple ghosts assign the same key, all of them receive it.
- Physical gamepad events are delivered to all ghosts as before.

### Why focus is required

Physical gamepad events are delivered even when SSP is not in the foreground. Keyboard key assignments work only when keyboard input is delivered to a foreground SSP ghost window, and do not work while another application is in use. This is intentional and cannot be changed through ghost or user settings.

!!! note "Design rationale"
    - Unlike a gamepad, the keyboard is an input device shared by all applications. If SSP could capture keys typed in other applications, it would be equivalent to a keylogger, allowing SSP ghosts to see passwords and messages as they are typed.
    - Ghosts are third-party programs that can communicate over a network. In a system where a ghost's tags determine key assignments, allowing input without focus would let a ghost capture and transmit typed content simply by assigning every letter key. A ghost's declarations alone cannot make this safe.
    - Even if the keys could be captured, they would also be delivered to the foreground application. Capturing `W` `A` `S` `D` in the background would still type those characters into the foreground application, making background control with character keys impractical.
    - For this reason, SSP does not monitor the keyboard using OS hooks or continuous key-state reads; it uses only keyboard input delivered to SSP windows. If any ghost window has focus, ghosts that assigned a key receive it regardless of which ghost window it was pressed in.

    Use a physical gamepad for background control.

## Presses and releases

- Auto-repeat does not generate repeated presses while a key is held.
- When multiple keys are assigned to the same button, the button remains pressed while any one of them is held and is released when all are released. Axes are handled similarly when multiple keys are assigned to the same side.
- If SSP cannot receive a key release while the key is held, it treats the key as released and generates `OnGamepadButtonUp` / `OnGamepadAxisMove` (return to zero). This occurs in the following cases:
  - SSP becomes inactive (the user switches to another application).
  - Focus moves to another SSP window that does not receive keyboard input, such as a settings screen, and the held key is released there.
  - The assignment of a held key is removed.
  - The ghost enters the cache (assignments remain).
- However, when SHIORI is unloaded, the state is silently discarded without generating release events or `OnGamepadDisconnected`.

## Axes

- For sticks, assign keys separately to the `-` and `+` sides. The value has three possible states: `-32767` / `0` / `32767` (normalized values `-1.0` / `0.0` / `1.0`); it does not change gradually. The value is `0` when keys on both sides are held simultaneously.
- For triggers, the value is `255` (normalized value `1.0`) while held and `0` when released.
- `OnGamepadAxisMove` occurs only when the value changes, including a return to zero. Diagonal input is not normalized (`W`+`D` has a length of 1.41 times), so the ghost must normalize it if needed.

## Relationship with OnKeyPress

- **Keys assigned by a ghost no longer generate `OnKeyPress` for that ghost.** This prevents double responses; removing the assignment restores the original behavior.
- Assigned keys take priority over other SSP key operations. Assigning `Enter` or arrow keys prevents them from operating balloon choices in that ghost (`Enter` or `Ctrl`+arrow). Assigning `Shift` prevents `Shift` from working in region selection mode.
- While a key that overlaps the speed-up key (the `Talk.SpeedUpKey` setting, defaulting to `Ctrl`) is assigned, fast-forwarding that ghost's script does not work. Assigning `control` affects both left and right `Ctrl`; even if only `control-left` is assigned, fast-forwarding stops when the speed-up key is `Ctrl` without a left/right distinction.

## Keys that cannot be assigned

The following keys cannot be assigned; tags specifying them are ignored, and `keyassign` records a warning in the error log.

- `alt`, `alt-left`, `alt-right` (interfere with the system menu)
- `f10`, `f11` (`f11` is used to toggle full-screen mode)
- `printscreen`
- Keys without names in the [key name list](../../shiori-event/other/caption_keyname.md), such as the Windows key and application key (menu key)

`escape` can be assigned, but in full-screen mode it is used to exit full-screen mode and is not delivered to the assignment.

## Notes

- **While Japanese input (IME) is on, character key input does not generate gamepad events.** The IME receives character keys first and delivers them to the application only as virtual key code 229 (`VK_PROCESSKEY`), so assigned character keys such as `W` `A` `S` `D` do not work (the same applies to `OnKeyPress`). Ghosts that use character keys for game-like controls should instruct users to turn off the IME. Non-character keys such as function keys, arrow keys, `Space`, and `Shift` may still be delivered while the IME is on.
- The number of simultaneous key presses that can be detected correctly depends on the keyboard; some models miss certain combinations.
- If a Windows accessibility prompt, such as Sticky Keys (pressing `Shift` five times), appears during keyboard operation, the foreground window changes and held keys are treated as released.
- When supporting both physical gamepads and the virtual gamepad, distinguish the input source using Reference0 (0–3 for physical devices, 4 for the virtual device) or the last Reference (`xinput` or `keyboard`).
