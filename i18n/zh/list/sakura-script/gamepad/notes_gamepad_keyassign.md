# 关于按键映射

将键盘按键映射到游戏手柄的按钮或轴，并以[游戏手柄事件](../../shiori-event/gamepad/index.md)接收按下和释放的机制。<br />
[OnKeyPress](../../shiori-event/other/OnKeyPress.md) 只在按下的瞬间通知，无法得知按键已释放，还会混入持续按住时的自动重复。使用按键映射时，按下（`OnGamepadButtonDown`）和释放（`OnGamepadButtonUp`）总是成对送达，持续按住时不会重复，也可以获取多个按键同时按下的状态。可以用与实际游戏手柄相同的处理程序实现键盘实时操作。<br />
\[2.9.45\] 引入。

## 虚拟游戏手柄

映射的按键操作作为手柄索引 `4` 的**虚拟游戏手柄**操作送达（实际手柄为0～3）。各事件末尾的Reference中，输入源为 `keyboard`（实际手柄为 `xinput`）。

- `OnGamepadConnected` / `OnGamepadDisconnected`: Reference0 = `4`、Reference1 = `keyboard`
- `OnGamepadButtonDown` / `OnGamepadButtonUp`: Reference0 = `4`、Reference1 = [按钮名称](../../shiori-event/gamepad/caption_gamepad_button.md)、Reference2 = `keyboard`
- `OnGamepadAxisMove`: Reference0 = `4`、Reference1 = [轴名称](../../shiori-event/gamepad/caption_gamepad_axis.md)、Reference2 = 原始值、Reference3 = 归一化值、Reference4 = `keyboard`

`OnGamepadConnected` 在该ghost映射第一个按键时触发。`OnGamepadDisconnected` 在移除最后一个映射时（使用 [`\![gamepad,keyunassign]`](bang-gamepad-keyunassign.md) 或 [`\![gamepad,keyclear]`](bang-gamepad-keyclear.md)）触发。两者都不是在标签执行期间触发，而是在执行后稍有延迟才触发。

## 用法

由ghost注册映射。**只有注册了映射的ghost**会收到按键事件。未注册的ghost保持原有行为，不受影响（仍会收到 `OnKeyPress`）。<br />
建议在 [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md)（每次加载SHIORI时触发，重新加载时也会触发）的响应中注册。`OnInitialize` 是 NOTIFY，因此不会播放 `Value`，但 `\![gamepad,keyassign]` 等标签在 NOTIFY 中也可以执行，通过 [ValueNotify头](../../../spec/shiori3/response.md)返回即可执行。也可以写在 `OnBoot` 等普通事件的响应脚本中，但重新加载SHIORI时不会触发 `OnBoot`，因此若要在重新加载后也重新注册，应在 `OnInitialize` 中注册。

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]
```

在YAYA中，在 `OnInitialize` 中赋值给变量 `res_valuenotify`，即可作为ValueNotify头返回（其他SHIORI的返回方式请参阅各自的规范）。

```
OnInitialize
{
	res_valuenotify = "\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,space,A]"
}
```

- 映射是ghost（SHIORI）每次启动时的状态，不会保存。卸载SHIORI（ghost退出、切换或重新加载SHIORI）时会全部清除，因此每次启动和重新加载时都要重新注册。
- 切换shell或balloon，以及执行 `\![reload,shell]` 时不会清除。
- 从外部发送的脚本（如未授权的SSTP）中的 `\![gamepad,...]` 会被忽略。
- ghost加载过程中（如 `OnInitialize` 中）注册映射所产生的 `OnGamepadConnected`，会在ghost可用后稍作等待再送达（最长约5秒）。
- 设置界面等供用户选择按键的界面由ghost自行提供。SSP不会更改映射。

## 送达范围

- 输入源仅限于SSP中运行的任意ghost处于前台（拥有焦点）时，送达ghost窗口的按键输入。使用其他应用时的按键不会送达（SSP不会持续监视键盘）。
- 映射了按键的ghost，**无论按键所在的窗口属于哪个ghost**，都会各自按照自己的映射接收事件（不限于接收按键输入的窗口所属的ghost）。如果多个ghost映射了同一个按键，所有ghost都会收到事件。
- 实际游戏手柄的事件仍会像以往一样送达所有ghost。

### 需要焦点的原因

实际游戏手柄的事件即使在SSP不处于前台时也会送达。键盘按键映射只在按键输入送达前台的SSP ghost窗口时生效，使用其他应用时不会生效。这是有意的设计，既不能通过ghost设置，也不能通过用户设置更改。

!!! note "设计思路"
    - 与游戏手柄不同，键盘是所有应用共享的输入设备。如果SSP能够捕获在其他应用中输入的按键，就与键盘记录器无异，SSP的ghost将能够看到输入的密码和消息。
    - ghost是第三方制作的程序，也可以进行通信。在允许ghost通过标签决定按键映射的机制下，如果允许无焦点输入，只需映射所有英文字母键，就能将输入内容传输到外部。仅凭ghost的声明无法保证安全。
    - 即使能够捕获，按键也会送达前台应用。即使在后台捕获 `W` `A` `S` `D`，这些字符也会输入到前台应用，因此用字符键进行后台操作并不实用。
    - 因此，SSP不监视键盘（不使用OS钩子或持续读取按键状态），只使用送达SSP窗口的按键输入。只要任意ghost窗口拥有焦点，映射了按键的ghost就能收到在任何ghost窗口中按下的按键。

    如果需要在后台操作，请使用实际游戏手柄。

## 按下与释放

- 持续按住时，不会因自动重复而反复触发按下事件。
- 将多个按键映射到同一个按钮时，只要其中一个按键被按下，就视为按下；全部释放时才视为释放。轴的同一侧有多个按键时也作相同处理。
- 按键按下期间，如果SSP无法收到按键释放，SSP会将其视为释放，并触发 `OnGamepadButtonUp` / `OnGamepadAxisMove`（归零）。包括以下情况：
  - SSP变为非活动状态（切换到其他应用）。
  - 焦点转移到SSP的另一个窗口（如不接收按键输入的设置界面），并在那里释放了按住的按键。
  - 移除了按下中的按键的映射。
  - ghost进入缓存（映射保留）。
- 但卸载SHIORI时，会直接丢弃，不触发释放事件或 `OnGamepadDisconnected`。

## 轴

- 摇杆的 `-` 侧和 `+` 侧按键分别映射。值只有 `-32767` / `0` / `32767` 三种（归一化值为 `-1.0` / `0.0` / `1.0`），不会平滑变化。同时按下两侧按键时为 `0`。
- 扳机按住时为 `255`（归一化值为 `1.0`），释放时为 `0`。
- 只有值改变时才触发 `OnGamepadAxisMove`（包括归零）。不会对斜向输入进行归一化（`W`+`D` 时长度变为1.41倍），如有需要应由ghost处理。

## 与OnKeyPress的关系

- **ghost自己映射的按键，不再向该ghost送达 `OnKeyPress`。** 这是为了避免重复响应；移除映射后会恢复原状。
- 映射的按键优先于SSP的其他按键操作。映射 `Enter` 或方向键后，在该ghost中，这些按键将不再用于balloon选项的按键操作（`Enter`、`Ctrl`+方向键）。映射 `Shift` 后，区域选择模式中的 `Shift` 将不再生效。
- 映射了与加速键（设置项 `Talk.SpeedUpKey`，默认为 `Ctrl`）重叠的按键时，该ghost脚本的快进功能不生效。映射 `control` 时，左右 `Ctrl` 都会成为对象；即使只映射 `control-left`，如果加速键是不区分左右的 `Ctrl`，快进功能也会停止生效。

## 无法映射的按键

以下按键无法映射（指定这些按键的标签会被忽略。`keyassign` 会在错误日志中记录警告）。

- `alt`、`alt-left`、`alt-right`（与系统菜单冲突）
- `f10`、`f11`（`f11` 用于切换全屏）
- `printscreen`
- Windows键、应用程序键（菜单键）等未在[按键名称列表](../../shiori-event/other/caption_keyname.md)中列出名称的按键

`escape` 可以映射，但在全屏显示时用于退出全屏，不会送达映射。

## 注意

- **日语输入法（IME）开启时，字符键输入不会成为游戏手柄事件。** 因为IME会先接收字符键，应用只能收到虚拟键码229（`VK_PROCESSKEY`），所以即使映射了 `W` `A` `S` `D` 等字符键也不会生效（`OnKeyPress` 也一样）。对于希望用户像玩游戏一样使用字符键操作的ghost，建议提示用户关闭IME后再操作。功能键、方向键、`Space`、`Shift` 等不输入字符的按键，在IME开启时也可能送达。
- 能够正确识别的同时按下的按键数量取决于键盘规格（有些型号在特定组合下会漏掉按键）。
- 按键操作期间，如果出现Windows的“粘滞键功能”（按 `Shift` 5次）等辅助功能提示，前台窗口会发生切换，按住的按键会被视为释放。
- 同时支持实际游戏手柄时，可以通过Reference0（实际手柄为0～3，虚拟手柄为4）或末尾的Reference（`xinput` 或 `keyboard`）区分输入源。
