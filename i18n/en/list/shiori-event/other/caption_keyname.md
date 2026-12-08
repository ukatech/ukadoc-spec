# Key name list

The same table is used for specifying keys by name (such as key names for [`\![gamepad,keyassign]`](../../sakura-script/gamepad/bang-gamepad-keyassign.md) and the speed-up key in SSP settings) and for the names passed in Reference0 of [OnKeyPress](OnKeyPress.md).<br />
Names are case-insensitive (Reference0 receives them in lowercase as shown here). Keys without a name in the table do not have a name in Reference0; instead, Reference0 contains the same numeric virtual key code as Reference1.<br />
Virtual key codes are Windows VK_* values (decimal). Where a virtual key code can be specified instead of a name, write it after `vk:` (example: `vk:96`).<br />
Symbol names are the characters printed on the **keycaps of a Japanese-layout keyboard**. On other layouts, keys with the same characters may be in different positions (in that case, specify the virtual key code).<br />
\[2.9.45\] The name table is also used for key names in `\![gamepad,keyassign]` (specification using `vk:` is also available from this version).

## Letters, numbers, and symbols

- **a～z**: Letter keys (virtual key codes 65～90). Reference0 is lowercase.
- **0～9**: Keys on the number row (48～57) and numbers on the numeric keypad (96～105). Both keys have the same name.
- **`-`**: `-` to the right of the number row (189) and `-` on the numeric keypad (109). They have the same name.
- **`.`**: `.` on the row below the letters (190) and `.` on the numeric keypad (110). They have the same name.
- **`/`**: `/` on the row below the letters (191) and `/` on the numeric keypad (111). They have the same name.
- **`*`**: `*` on the numeric keypad (106).
- **`+`**: `+` on the numeric keypad (107).
- **`=`**: `=` on the numeric keypad (146; numeric keypad on the NEC PC-9800 series layout).
- **`:`**: The `:` key (186).
- **`;`**: The `;` key (187).
- **`,`**: The `,` key (188).
- **`@`**: The `@` key (192).
- **`[`**: The `[` key (219).
- **`\`**: The `\` key (220; the same key as `¥` on a Japanese layout).
- **`]`**: The `]` key (221).
- **`^`**: The `^` key (222).

## Control keys

- **back**: Backspace (8)
- **tab**: Tab (9)
- **clear**: Clear (12)
- **return**: Enter (13)
- **shift**: Shift (16). No distinction between left and right.
- **control**: Ctrl (17). No distinction between left and right.
- **alt**: Alt (18). No distinction between left and right.
- **pause**: Pause (19)
- **capslock**: Caps Lock (20)
- **kana**: Kana (21)
- **kanji**: Half-width/Full-width (25)
- **escape**: Esc (27)
- **space**: Space (32)
- **pageup**: Page Up (33)
- **pagedown**: Page Down (34)
- **end**: End (35)
- **home**: Home (36)
- **left**: ← (37)
- **up**: ↑ (38)
- **right**: → (39)
- **down**: ↓ (40)
- **printscreen**: Print Screen (44)
- **insert**: Insert (45)
- **delete**: Delete (46)
- **help**: Help (47)
- **numlock**: Num Lock (144)
- **scrolllock**: Scroll Lock (145)

## Function keys

- **f1～f24**: F1～F24 (112～135)

## Names that distinguish left and right

The following names are used to specify left and right keys separately. They are not passed in Reference0 of `OnKeyPress` (`OnKeyPress` receives `shift` `control` `alt` without distinguishing left and right). They are available only on Windows NT-based operating systems.

- **shift-left**: Left Shift (160)
- **shift-right**: Right Shift (161)
- **control-left**: Left Ctrl (162)
- **control-right**: Right Ctrl (163)
- **alt-left**: Left Alt (164)
- **alt-right**: Right Alt (165)

## Keys without names

Keys such as the following have no names in the table. Reference0 contains the numeric virtual key code.

- Windows keys (91 and 92), Application key (Menu key; 93)
- Convert (28) and Non-convert (29), the `\` (`_`) key on a Japanese layout (226)
- Virtual key code indicating IME processing (229)
