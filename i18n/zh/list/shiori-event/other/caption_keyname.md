# 键名列表

按名称指定按键的场景（如 [`\![gamepad,keyassign]`](../../sakura-script/gamepad/bang-gamepad-keyassign.md) 的键名、SSP 设置中的加速键等）与 [OnKeyPress](OnKeyPress.md) 的 Reference0 中的名称使用同一张表。<br />
名称不区分大小写（Reference0 中收到的是此处列出的小写名称）。表中没有名称的按键，Reference0 中不会填入名称，而是填入与 Reference1 相同的虚拟键码数值。<br />
虚拟键码是 Windows 的 VK_* 值（十进制）。在可以用虚拟键码代替名称的场景中，将其写在 `vk:` 后面（例如：`vk:96`）。<br />
符号的名称是**日文布局键盘的键帽**上标注的字符。在其他布局中，相同字符的按键位置可能不同（此时使用虚拟键码指定）。<br />
\[2.9.45\] 名称表也用于 `\![gamepad,keyassign]` 的键名（使用 `vk:` 指定也从同一版本开始支持）。

## 字母、数字和符号

- **a～z**: 英文字母键（虚拟键码 65～90）。Reference0 为小写。
- **0～9**: 数字行的按键（48～57）和数字键盘的数字键（96～105）。两个按键使用相同名称。
- **`-`**: 数字行右侧的 `-`（189）和数字键盘的 `-`（109）。使用相同名称。
- **`.`**: 字母区下排的 `.`（190）和数字键盘的 `.`（110）。使用相同名称。
- **`/`**: 字母区下排的 `/`（191）和数字键盘的 `/`（111）。使用相同名称。
- **`*`**: 数字键盘的 `*`（106）。
- **`+`**: 数字键盘的 `+`（107）。
- **`=`**: 数字键盘的 `=`（146。NEC PC-9800 系列布局的数字键盘）。
- **`:`**: `:` 键（186）。
- **`;`**: `;` 键（187）。
- **`,`**: `,` 键（188）。
- **`@`**: `@` 键（192）。
- **`[`**: `[` 键（219）。
- **`\`**: `\` 键（220。与日文布局的 `¥` 是同一个键）。
- **`]`**: `]` 键（221）。
- **`^`**: `^` 键（222）。

## 操作键

- **back**: Backspace（8）
- **tab**: Tab（9）
- **clear**: Clear（12）
- **return**: Enter（13）
- **shift**: Shift（16）。不区分左右。
- **control**: Ctrl（17）。不区分左右。
- **alt**: Alt（18）。不区分左右。
- **pause**: Pause（19）
- **capslock**: Caps Lock（20）
- **kana**: 假名键（21）
- **kanji**: 半角/全角键（25）
- **escape**: Esc（27）
- **space**: 空格键（32）
- **pageup**: Page Up（33）
- **pagedown**: Page Down（34）
- **end**: End（35）
- **home**: Home（36）
- **left**: ←（37）
- **up**: ↑（38）
- **right**: →（39）
- **down**: ↓（40）
- **printscreen**: Print Screen（44）
- **insert**: Insert（45）
- **delete**: Delete（46）
- **help**: Help（47）
- **numlock**: Num Lock（144）
- **scrolllock**: Scroll Lock（145）

## 功能键

- **f1～f24**: F1～F24（112～135）

## 区分左右的名称

以下名称用于区分左右按键进行指定。它们不会出现在 `OnKeyPress` 的 Reference0 中（`OnKeyPress` 收到的是不区分左右的 `shift` `control` `alt`）。仅可在 Windows NT 系列操作系统中使用。

- **shift-left**: 左 Shift（160）
- **shift-right**: 右 Shift（161）
- **control-left**: 左 Ctrl（162）
- **control-right**: 右 Ctrl（163）
- **alt-left**: 左 Alt（164）
- **alt-right**: 右 Alt（165）

## 没有名称的按键

以下按键在表中没有名称。Reference0 中填入虚拟键码数值。

- Windows 键（91・92）、应用程序键（菜单键。93）
- 转换键（28）・无转换键（29）、日文布局的 `\`（`_`）键（226）
- 表示 IME 正在处理的虚拟键码（229）
