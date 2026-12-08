# About pad indexes

Reference0 contains the pad index for every event.<br />
If only one gamepad is expected, Reference0 can be ignored (it is normally 0).<br />
\[2.9.45\] Ghosts that use [key assignment](../../sakura-script/gamepad/notes_gamepad_keyassign.md) receive events from a keyboard-controlled virtual gamepad (**4**) in addition to physical gamepads (0–3). To distinguish physical gamepads from the keyboard, check Reference0 or the last Reference of each event (`xinput` for physical gamepads, `keyboard` for the virtual gamepad). 5–7 are reserved for future use.
