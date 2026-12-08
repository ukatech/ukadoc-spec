# `\![gamepad,keyassign,キー名,割り当て先]`

**カテゴリ:** 游戏手柄命令

将键盘按键分配给虚拟游戏手柄（手柄索引4）的按钮或轴。所分配按键的按下和释放仅会以 `OnGamepadButtonDown` / `OnGamepadButtonUp` / `OnGamepadAxisMove` 的形式发送给此 ghost。整体机制参见[按键分配说明](notes_gamepad_keyassign.md)。<br />
仅处理 SSP 中运行的任意 ghost 处于前台（具有焦点）时，发送到 ghost 窗口的按键输入。分配后的按键不再向该 ghost 发送 `OnKeyPress`。<br />
再次指定同一按键时，会替换分配目标（如果按键正被按下，则释放原分配目标，并按下新分配目标）。<br />
分配状态仅在 ghost（SHIORI）每次启动期间有效，不会保存。SHIORI 卸载时会清除，因此需要每次在 [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md) 的响应（由于是 NOTIFY，使用 [ValueNotify 头](../../../spec/shiori3/response.md)）等位置注册。此标签也可在 NOTIFY 中执行。未经授权的 SSTP（从外部发送的脚本）无法执行此标签。<br />
指定不正确时（未知的按键名称或分配目标、无法分配的按键、方向指定不正确的轴），不执行任何操作，并在错误日志中记录警告。

- **按键名称**: 按键的名称。[按键名称列表](../../shiori-event/other/caption_keyname.md)中的名称（如 `w` `space` `return` `f5` `shift-left`，不区分大小写），或 `vk:` 后接十进制虚拟键码（`vk:96` 是小键盘的 `0`）。
  - 数字行和小键盘的 `0`～`9`、主键盘和小键盘的 `-` `.` `/` 等存在两个同名按键时，会将**两者**都分配。只想分配其中一个时，使用 `vk:` 指定。
  - `shift` / `control` 对左右两侧的按键都响应。`shift-left` / `shift-right` / `control-left` / `control-right` 只对指定侧响应。两者都已分配时，指定左右侧的分配优先。
  - 无法分配的按键参见[按键分配说明](notes_gamepad_keyassign.md#割り当てできないキー)。
- **分配目标**: 以下任意一种。不区分大小写。
  - [按钮名称](../../shiori-event/gamepad/caption_gamepad_button.md): `A` `B` `X` `Y` `LB` `RB` `LSB` `RSB` `Start` `Back` `DPadUp` `DPadDown` `DPadLeft` `DPadRight`。按键按住期间按钮处于按下状态。
  - 摇杆的轴和方向: `LeftStickX-` `LeftStickX+` `LeftStickY-` `LeftStickY+` `RightStickX-` `RightStickX+` `RightStickY-` `RightStickY+`。末尾的 `+` / `-` 表示按下该键时轴移动的方向（`-` 侧和 `+` 侧分别分配按键）。省略方向会报错。
  - 扳机轴: `LeftTrigger` `RightTrigger`（按住期间为最大值；`+` 可以附加，也可以省略，`-` 则会报错）。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]\![gamepad,keyassign,shift-left,B]
```

将 `W` `A` `S` `D` 分配给左摇杆，`Space` 分配给 `A` 按钮，左 `Shift` 分配给 `B` 按钮。如果也想将方向键分配到相同方向，可将 `up` `down` `left` `right` 添加到相同的分配目标（可以将多个按键分配给同一目标）。

```sakurascript
\![gamepad,keyassign,vk:96,X]
```

仅将小键盘的 `0` 分配给 `X` 按钮（不分配数字行的 `0`）。
