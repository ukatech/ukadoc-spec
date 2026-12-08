# 关于按键分配

将键盘按键分配给游戏手柄的按钮或轴，并以[游戏手柄事件](../../shiori-event/gamepad/index.md)接收按下和释放的机制。<br />
[OnKeyPress](../../shiori-event/other/OnKeyPress.md) 只在按下瞬间通知，无法获知释放，还会混入持续按住时的自动重复。使用按键分配时，按下（`OnGamepadButtonDown`）和释放（`OnGamepadButtonUp`）一定成对到达，持续按住不会重复，也能获取多个按键同时按下的状态。可以使用与实体游戏手柄相同的处理程序实现键盘实时操作。<br />
\[2.9.45\] 引入。

## 虚拟游戏手柄

分配的按键操作以手柄索引 `4` 的**虚拟游戏手柄**操作形式到达（实体手柄为0～3）。每个事件末尾的Reference以 `keyboard` 表示输入来源（实体手柄为 `xinput`）。

- `OnGamepadConnected` / `OnGamepadDisconnected`: Reference0 = `4`、Reference1 = `keyboard`
- `OnGamepadButtonDown` / `OnGamepadButtonUp`: Reference0 = `4`、Reference1 = [按钮名](../../shiori-event/gamepad/caption_gamepad_button.md)、Reference2 = `keyboard`
- `OnGamepadAxisMove`: Reference0 = `4`、Reference1 = [轴名](../../shiori-event/gamepad/caption_gamepad_axis.md)、Reference2 = 原始值、Reference3 = 归一化值、Reference4 = `keyboard`

`OnGamepadConnected` 在该ghost分配第一个按键时触发。`OnGamepadDisconnected` 在移除最后一个分配时触发（通过[`\![gamepad,keyunassign]`](bang-gamepad-keyunassign.md) 或 [`\![gamepad,keyclear]`](bang-gamepad-keyclear.md)）。两者都不是在标签执行期间触发，而是在执行后稍有延迟才触发。

## 用法

由ghost注册分配。按键事件**只会发送给注册了分配的ghost**。未注册的ghost仍与以往一样，不受影响（`OnKeyPress` 也照常接收）。<br />
建议在 [OnInitialize](../../shiori-event/boot-close-change/OnInitialize.md) 的响应中注册（每次加载SHIORI时触发，重新加载时也会触发）。`OnInitialize` 是 NOTIFY，因此 `Value` 不会被播放，但 `\![gamepad,keyassign]` 等标签即使在 NOTIFY 中也能执行，因此通过 [ValueNotify头](../../../spec/shiori3/response.md)返回即可执行。也可以写在 `OnBoot` 等普通事件的响应脚本中，但重新加载SHIORI时不会触发 `OnBoot`，因此若要在重新加载后也重新注册，应在 `OnInitialize` 中注册。

```sakurascript
\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,s,LeftStickY-]\![gamepad,keyassign,a,LeftStickX-]\![gamepad,keyassign,d,LeftStickX+]\![gamepad,keyassign,space,A]
```

在YAYA中，在 `OnInitialize` 内赋值给变量 `res_valuenotify` 后，会作为ValueNotify头返回（其他SHIORI的返回方式请参阅各SHIORI的规范）。

```
OnInitialize
{
	res_valuenotify = "\![gamepad,keyassign,w,LeftStickY+]\![gamepad,keyassign,space,A]"
}
```

- 分配是每次启动ghost（SHIORI）时的状态，不会保存。SHIORI卸载时（ghost结束或切换、SHIORI重新加载）会全部清除，因此每次启动和重新加载时都要重新注册。
- 切换shell或balloon以及执行 `\![reload,shell]` 时不会清除。
- 从外部发送的脚本（如未经授权的SSTP）中的 `\![gamepad,...]` 会被忽略。
- 在加载ghost期间（如 `OnInitialize` 中）注册分配所触发的 `OnGamepadConnected`，会在ghost可用后稍作等待才送达（最多约5秒）。
- 供用户选择按键的设置界面等由ghost自身提供。SSP不会更改分配。

## 接收范围

- 输入来源仅限SSP位于前台时的按键输入。使用其他应用时的按键不会送达（SSP不会持续监视键盘）。
- 分配了按键的ghost，**无论按键所在的窗口属于哪个ghost**，都会各自按照自己的分配接收事件（不限于接收按键输入的窗口所属的ghost）。如果多个ghost分配了同一按键，所有ghost都会收到。
- 实体游戏手柄的事件仍会像以往一样发送给所有ghost。

### 为什么需要焦点

即使SSP不在前台，也能收到实体游戏手柄的输入。键盘按键分配仅在前台SSP的ghost窗口收到按键输入时生效，使用其他应用时不生效。这是有意的设计，无法通过ghost设置或用户设置更改。

!!! note "设计思路"
    - 与游戏手柄不同，键盘是所有应用共享的输入设备。如果SSP能够获取在其他应用中输入的按键，就与键盘记录器无异，SSP的ghost将能够看到密码和消息的输入内容。
    - ghost是第三方制作的程序，也能进行通信。在允许通过ghost标签决定按键分配的机制下，如果允许无焦点输入，只需分配所有字母键，就能将输入内容传到外部。仅靠ghost的声明无法保证安全。
    - 即使能够获取按键，按键也会发送给前台应用。即使在后台获取 `W` `A` `S` `D`，这些字符也会输入到前台应用中，因此使用字符键进行后台操作并不实用。
    - 因此，SSP不会监视键盘（使用操作系统钩子或持续读取按键状态），只使用发送到SSP窗口的按键输入。只要任一ghost窗口拥有焦点，分配了按键的ghost就能收到在任何ghost窗口中按下的按键。

    如果希望在后台操作，请使用实体游戏手柄。

## 按下和释放

- 持续按住时不会因自动重复而重复触发按下。
- 将多个按键分配给同一按钮时，只要其中任意一个按键被按下，就视为按下中；全部松开时才视为释放。轴同一侧有多个按键时也按相同方式处理。
- 按键按下期间，如果SSP无法收到按键释放，SSP会将其视为释放，并触发 `OnGamepadButtonUp` / `OnGamepadAxisMove`（归零）。有以下情况。
  - SSP变为非活动状态（切换到其他应用）。
  - 焦点移至SSP的另一个窗口（如不接收按键输入的设置界面），并在那里松开了按住的按键。
  - 移除了按下中按键的分配。
  - ghost进入缓存（分配保留）。
- 但在SHIORI卸载时，不会触发释放事件或 `OnGamepadDisconnected`，而是直接丢弃。

## 轴

- 摇杆的 `-` 侧按键和 `+` 侧按键分别分配。值只有 `-32767` / `0` / `32767` 三种（归一化值为 `-1.0` / `0.0` / `1.0`），不会平滑变化。同时按下两侧的按键时为 `0`。
- 扳机按住时为 `255`（归一化值为 `1.0`），松开时为 `0`。
- 只有值变化时才触发 `OnGamepadAxisMove`（包括归零）。不会对斜向输入进行归一化（`W`+`D` 的长度变为1.41倍），如有需要，由ghost自行处理。

## 与OnKeyPress的关系

- **ghost自行分配的按键不再向该ghost发送 `OnKeyPress`。** 这是为了避免重复响应；移除分配后会恢复原状。
- 分配的按键优先于SSP的其他按键操作。分配 `Enter` 或方向键后，该ghost中balloon选项的按键操作（`Enter`、`Ctrl`+方向键）将不再生效。分配 `Shift` 后，区域选择模式的 `Shift` 将不再生效。
- 分配了与加速键（设置中的 `Talk.SpeedUpKey`，默认为 `Ctrl`）相同的按键时，该ghost的脚本快进将不生效。分配 `control` 时，左右 `Ctrl` 都会被占用；即使只分配了 `control-left`，如果加速键是左右不加区分的 `Ctrl`，快进也会停止。

## 无法分配的按键

以下按键无法分配（指定这些按键的标签会被忽略；`keyassign` 会在错误日志中记录警告）。

- `alt`、`alt-left`、`alt-right`（与系统菜单冲突）
- `f10`、`f11`（`f11` 用于切换全屏）
- `printscreen`
- Windows键、应用程序键（菜单键）等[按键名列表](../../shiori-event/other/caption_keyname.md)中没有名称的按键

`escape` 可以分配，但全屏显示时会用于退出全屏，不会作为已分配的按键送达。

## 注意

- **日语输入法（IME）开启时，字符键的输入不会成为游戏手柄事件。** 由于IME会先接收字符键，应用只能收到虚拟键码229（`VK_PROCESSKEY`），因此即使分配了 `W` `A` `S` `D` 等字符键也不会生效（`OnKeyPress` 也是如此）。希望用户像玩游戏一样使用字符键操作的ghost，最好提示用户关闭IME后再操作。功能键、方向键、`Space`、`Shift` 等不输入字符的按键，即使IME开启也可能送达。
- 能正确识别多少个同时按下的按键取决于键盘规格（某些型号在特定组合下会漏检）。
- 如果按键操作期间出现Windows“粘滞键”（按5次 `Shift`）等辅助功能提示，前台窗口会发生切换，按住的按键会被视为释放。
- 同时支持实体游戏手柄时，可以通过Reference0（实体为0～3，虚拟为4）或末尾的Reference（`xinput` 或 `keyboard`）区分输入来源。
