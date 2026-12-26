# 兼容模块

SSP 内置了以下常用 SAORI DLL 的兼容功能。当 ghost load 这些 DLL 时，SSP 不会读取 DLL，而是将其替换为内置功能（通过文件名判定）。<br />
\[SSP 2.9.13\] 也可以从 Direct SSTP 使用去掉 DLL 名中`.dll`的名称（如`Module: string`）调用这些模块。参数和返回值与原版 SAORI 相同。

`houchi` `clipcopy` `textcopy` `saori_ip` `saori_cpuid` `mciaudio` `cpuusage` `httpc` `string` `hanayu` `osuwari` `freeze` `bln`（`osuwari`为 \[SSP 2.9.33\]，`freeze`和`bln`为 \[SSP 2.9.53\]）

\[SSP 2.9.40\] 可以从 Direct SSTP 通过 [internal_system](internal_system/index.md) 的 [ListModulesCompat](internal_system/internal_system.ListModulesCompat.md) 查询兼容模块的名称，通过 [ListFunctions](internal_system/internal_system.ListFunctions.md) 查询命令名称。

\[SSP 2.9.40\] `dsaudio`与上述模块不同，不会将 DLL 的 load 替换为内置功能。仅在从 Direct SSTP 使用`Module: dsaudio`调用时可用（如果 ghost 自带`dsaudio.dll`，则会读取真正的 DLL）。

- 由于 Direct SSTP 没有`load` / `unload`，为每个 ghost 分别维护状态的模块（`mciaudio` / `httpc` / `string` / `hanayu` / `dsaudio` / `freeze` / `bln`）会在该 ghost 首次调用时初始化，并在 ghost 结束时（包括重新加载 SHIORI）销毁。其状态不与作为 DLL load 的模块共享。
- 不指定 ghost 调用时，依赖 ghost 的操作（`httpc`的获取、保存和`bg`，`hanayu`的`show`，`mciaudio`的`load` / `play` / `loop` / `stop`，`dsaudio`的`load` / `play`，`bln`的显示）会返回400（`ghost required`）。
- `houchi`在 load 时生效，因此从 Direct SSTP 调用不会产生任何效果。
- 由于 Direct SSTP 的请求由 SSP 主线程处理，请在使用`httpc`获取数据时附加`bg`（否则获取期间 SSP 的界面会停止响应）。

## osuwari \[SSP 2.9.33\]

这是 ukiya 的`Osuwari.dll`的兼容实现。使 ghost 窗口跟随前台窗口、指定窗口或屏幕的矩形区域（与[`\![set,alignmenttodesktop,osuwari,…]`](../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md)的处理相同，选项的含义也在该页面中说明）。参数与原版一样是位置参数。

- `START`: 从`Argument1`起依次为控制对象的 HWND / 跟随对象（`ACTIVE` `FIX` `@タイトル` `#ハンドル`） / 原点（`TL` `TR` `BL` `BR`） / x 偏移 / y 偏移 / 更新间隔（毫秒，0表示100） / （可省略）选项（`XMOVE` `YMOVE` `NOCLIP` `BACK`，以空格分隔。`BACK`使窗口位于目标窗口的正后方，原版没有此选项） / （可省略）无法放置时的设置（`DESKTOP` `WORKAREA`以及`CENTER` `LEFT` `RIGHT` `TOP` `BOTTOM`，以空格分隔） / （可省略）超出屏幕边缘的容差（`左_上_右_下`）。
  - 省略第7个及之后的参数时，会沿用上次`START`的值。这与原版行为相同。`\![set,alignmenttodesktop,osuwari,…]`则每次都将省略的选项设为默认值（不沿用）。
  - 控制对象的 HWND 只能指定由`OnHWND`事件（`hwnd`）通知的**该 ghost 的角色窗口**。不会移动其他窗口（找不到时返回500）。
- `STOP`: 停止由 SAORI 设置的贴靠，并将对齐方式恢复为 ghost、shell 的默认值（`descript.txt`）。如果`descript.txt`中的默认值为 osuwari，则重新以 osuwari 方式贴靠。不会停止通过`\![set,alignmenttodesktop,osuwari,…]`设置的贴靠。卸载 SAORI 时（包括重新加载 SHIORI）也会停止。
- 成功时返回204，参数不足或无法解析时返回400，找不到控制对象的 HWND 时返回500（`source window is not exist`）。
- 与原版的区别如下。
  - 窗口矩形按可见边框测量。
  - 基准屏幕是目标窗口所在的显示器（是否超出屏幕边缘则在所有显示器合并的区域内判定）。
  - 不存在原版中指定`DESKTOP`时`side`始终变为`TOP`的问题。
  - 不会贴靠到最小化或隐藏的窗口。
  - 无需在 shell 的`descript.txt`中写入`seriko.alignmenttodesktop,free`。
- 改名后的 DLL（如`osuwari0.dll`）不在兼容范围内。会读取真正的 DLL。

## freeze \[SSP 2.9.53\]

这是`freeze.dll`的兼容实现。当其他应用程序无响应时，会触发`OnApplicationFreeze`事件。只需 load 即可生效，没有参数。<br />
在 Direct SSTP 中，通过`EXECUTE`调用一次`Module: freeze`即可开始工作，并在 ghost 结束或重新加载 SHIORI 时停止。

- `OnApplicationFreeze`: 其他应用程序已无响应。<br />Reference0: 无响应窗口的标题<br />Reference1: 窗口的 HWND（十进制）<br />Reference2: 进程 ID（十进制）

与原版的区别如下。

- 原版从 load 所在线程的窗口中查找 SSP 窗口，因此如果 SHIORI 不在 SSP 主线程中运行，就不会触发事件。内置功能没有此限制。
- 是否无响应遵循 Windows 的判定（约5秒）。原版约为1秒。
- 每个进程触发一次事件。恢复响应后再次变为无响应时，会再次触发。原版对每个窗口只触发一次，不会再次触发。
- 播放对话等期间会等待，结束时如果仍无响应则触发事件。
- 原版向`Argument0`传入`freeze`时不会返回，而内置功能不执行任何操作并返回200。

## bln（easyballoon） \[SSP 2.9.53\]

兼容 easyballoon 的 `bln.dll`（1.0 fix1）。在 ghost 的 balloon 之外，显示带有图片和文字的小 balloon。balloon 的种类写在 `bln.txt` 中。

### 参数

- `Argument0`: 写在 `bln.txt` 中的 balloon 名称。若为 `clear`，则清除所有显示中的 balloon（`life,orusuban` 的 balloon 除外）。
- `Argument1`: 要显示的脚本。省略或留空时，清除与 `Argument0` 和 `Argument4` 匹配的 balloon。若为 `noscript`，则只显示图片。
- `Argument2`: （可省略）x 偏移量。加到 `offset.x` 上。
- `Argument3`: （可省略）y 偏移量。加到 `offset.y` 上。
- `Argument4`: （可省略）识别 ID。用于同时显示多个同名 balloon。如果名称和 ID 相同的 balloon 已经显示，则将其清除并重新显示。
- `Argument5`: （可省略）名称和 ID 相同的 balloon 已经显示时的操作。`1` 表示保持显示并替换脚本，`2` 表示保持显示并将内容追加到脚本末尾。省略时重新显示。

成功时返回 204，名称不在 `bln.txt` 中或缺少 `Argument0` 时返回 400。最多可同时显示 64 个。

### 脚本

每 50 毫秒显示 1 个字符。只能使用以下标签，其他标签会原样作为文字显示。

- `\n`: 换行。
- `\w数字`: 等待数字×50 毫秒。数字为 1 位（省略时为 1）。
- `\_q`: 一次显示到下一个 `\_q` 之前的内容（若没有则显示到末尾）。期间只有 `\n` 生效，本列表中的其他标签均被忽略。
- `\b数字`: 向前删除指定数量的字符。数字为 1 位（省略时为 1）。
- `\c`: 清除所有已显示的文字。
- `\l`: 返回脚本开头并重复执行。已显示的文字不会清除，需要时可在开头写 `\c`。

### bln.txt

放在与 DLL 相同的文件夹中。通过 Direct SSTP 调用时，放在 ghost 的 `master` 文件夹中。字符编码为 Shift_JIS 或 UTF-8。

从 `[名前]` 行到下一个 `[名前]` 行之前，是一种 balloon 的设置。每行写一组 `キー,値`。行首或空白字符后的 `//` 到行尾为注释。长度单位是图片原始大小下的点。

| 键 | 值 | 省略时 |
|---|---|---|
| `position` | 显示位置（见下表） | `sakura` |
| `skin` | 图片文件名。相对路径以 `bln.txt` 所在的文件夹为基准 | 无（没有图片时不显示 balloon） |
| `skin.left` `skin.right` | 显示在角色左侧和右侧时使用的图片。只写其中一项时，另一侧也使用该图片。`position` 不是 `sakura` 或 `kero` 时使用 `skin.left` | `skin` 的图片 |
| `offset.x` `offset.y` | 位置偏移量。`sakura` 和 `kero` 的 `offset.x` 以远离角色的方向为正 | 0 |
| `offset.random` | 位置随机偏移的范围。向左上方偏移，最大偏移量为此值（`sakura` 和 `kero` 的水平方向为靠近角色的方向） | 0 |
| `disparea.left` `disparea.top` `disparea.right` `disparea.bottom` | 文字显示范围。坐标以图片左上角为原点 | 图片边缘 |
| `life` | 文字显示完毕到消失的时间（毫秒）。`auto` 为 16000，`infinitely` 和 0 表示不自动消失。`orusuban` 见下文 | `auto` |
| `nooverlap` | 为 1 时，在 ghost 的下一次对话开始时消失 | 0 |
| `startdelay` | 图片显示后到开始显示文字的时间（毫秒） | 0 |
| `font.face` | 字体名称 | `ＭＳ ゴシック` |
| `font.size` | 文字大小 | 12 |
| `font.color` | 文字颜色。`#RRGGBB` | `#000000` |
| `font.bold` | 为 1 时使用粗体 | 0 |
| `clickerase` | 为 1 时，点击后消失 | 1 |
| `dragmove.horizontal` `dragmove.vertical` | 为 1 时，可分别通过拖动水平、垂直移动。仅在 `clickerase` 为 0 时生效 | 0 |
| `slide.vx` `slide.vy` | 每 50 毫秒的移动量。`sakura` 和 `kero` 的 `slide.vx` 以远离角色的方向为正 | 0 |
| `slide.autostop` | 停止 `slide` 移动所需的时间（毫秒）。0 表示不停止 | 0 |
| `action.method` | 摇动方式。`sinwave`（平滑往复）或 `vibrate`（不规则振动） | 无（不摇动） |
| `action.reference0`～`action.reference3` | `action.method` 的设置（见下表） | 0 |

`position` 的值如下。

| 值 | 位置 |
|---|---|
| `sakura` `kero` | `\0` / `\1` 角色的旁边。角色位于屏幕右半部分时显示在左侧，位于左半部分时显示在右侧 |
| `sakurab` `kerob` | `\0` / `\1` 的 balloon 的左上角 |
| `lefttop` `centertop` `righttop` | 屏幕上端的左、中、右 |
| `leftcenter` `center` `rightcenter` | 屏幕垂直居中位置的左、中、右 |
| `leftbottom` `centerbottom` `rightbottom` | 屏幕下端的左、中、右 |

`action.reference0`～`action.reference3` 的含义如下。

| 键 | `sinwave` | `vibrate` |
|---|---|---|
| `action.reference0` | 方向。0 为水平，其他值为垂直 | 水平摇动幅度 |
| `action.reference1` | 摇动幅度 | 垂直摇动幅度 |
| `action.reference2` | 一次往复的时间（毫秒）。0 表示不摇动 | 摇动间隔（毫秒） |
| `action.reference3` | 摇动时间（毫秒）。0 表示不停止 | 摇动时间（毫秒）。0 表示不停止 |

`life,orusuban` 是仅在切换 ghost 期间显示的 balloon。切换开始时显示，结束时消失。调用 SAORI 后 30 秒内未开始切换时，不会显示。`position` 不能使用 `sakura` `kero` `sakurab` `kerob`。

```
[news]
position,sakura
skin,news.png
disparea.left,10
disparea.top,8
disparea.right,150
disparea.bottom,60
offset.y,40
font.color,#404040
life,5000 // 5秒で消える
```

### 事件

调用 SAORI 的 ghost 会收到以下事件。`life,orusuban` 的 balloon 不会触发这些事件。

- `OnEBMouseClick`: balloon 被点击。<br />Reference0: balloon 的名称<br />Reference1: x 坐标<br />Reference2: y 坐标<br />Reference3: 识别 ID<br />Reference4: 左键点击为 0，右键点击为 1
- `OnEBMouseDoubleClick`: balloon 被双击。在第二次点击时触发，代替 `OnEBMouseClick`。<br />Reference0～3: 与 `OnEBMouseClick` 相同
- `OnEBMouseMove`: 鼠标在 balloon 上移动。最多约每 0.5 秒触发一次。<br />Reference0～3: 与 `OnEBMouseClick` 相同

坐标以图像左上角为原点，以原始大小的点数表示。

### 与原版的区别

- 原版通过标题查找 SSP 窗口，因此在窗口模式或非日语环境下，角色旁边的 balloon 不会显示。内置功能则可以显示。
- 大小和位置的偏差会随 shell 和 balloon 的缩放比例而变化。
- 不会始终显示在最前面，而是显示在 ghost 窗口的正前方。
- 半透明图像会保持半透明显示。不透明图像与原版一样，左上角的颜色会变为透明。
- 原版在 SSP 中无法显示的 `sakurab` `kerob` 也可以显示。
- `bln.txt` 每次显示 balloon 时都会重新读取。原版只在 load 时读取一次。

## dsaudio \[SSP 2.9.40\]

兼容 miyama 的 `dsaudio.dll`（1.5.1）。使用与 ghost 的 `\![sound]` 相同的播放机制播放声音。参数与原版一样是位置参数，在 `Argument0` 中传递命令名，在 `Argument1` 中传递值。

- `hwnd`: 仅接受此参数。事件会发送给该 ghost。
- `load`: 读取 `Argument1` 指定的文件。文件存在时 `Result` 为 `S_OK`，不存在时为 `E_FAIL`（不会检查文件是否可以播放）。`Value0` 返回曲名，`Value1` 返回艺术家名，`Value2` 返回专辑名（从 ID3、ASF、Vorbis comment 等标签中读取。没有标签的项目为空）。在 Direct SSTP 中，相对路径以 ghost 的 `master` 文件夹为基准（原版以 DLL 所在位置为基准）。正在播放的曲目不会停止。
- `play`: 播放通过 `load` 读取的曲目。对正在播放的曲目执行 `play` 不会产生任何操作。对暂停中的曲目执行 `play` 会从暂停位置恢复播放。如果尚未执行 `load`，则返回 204。
- `pause`: 将已读取的曲目淡出后暂停。
- `stop`: 将已读取的曲目淡出后停止，并返回开头。通过此命令停止时不会触发 `OnDSAPlayFinish`。
- `loop`: 在 `Argument1` 中指定 `enable` / `disable`（默认为 `disable`）。启用后，曲目结束时会返回开头继续播放。
- `volume`: 在 `Argument1` 中指定 0～10000（默认为 10000）。省略 `Argument1` 时，通过 `Result` 返回当前值。音量按与原版相同的曲线确定（5000 时约为 -29dB）。
- `mvolume`: 原版会操作 Windows 的主音量，但 SSP 不会修改 OS 设置，因此只会记住并返回该值（音量不会改变）。
- `seek`: 在 `Argument1` 中指定 0（开头）～10000（末尾），以调整当前曲目的播放位置。
- `xfade`: 在 `Argument1` 中使用 `slow` / `normal` / `fast` 指定切换曲目时的交叉淡化速度。未指定时的速度比 `fast` 略快（原版 readme 写着“默认为 `normal`”，但原版的实际默认值也如下表的“默认”行所示）。
- `sing` / `singoffset` / `singghost` / `singghost_all` / `ghostlist`: 与歌词相关的命令。尚未实现。返回 204。

### 交叉淡化（`xfade`）

交叉淡化**不是用于循环播放的**。执行 `play` 时，如果另一首曲目正在播放，则会将原曲目淡出的同时淡入新曲目。

| 场景 | 新曲目 | 原播放曲目 |
|---|---|---|
| `play`（另一首曲目正在播放） | 以 `xfade` 的速度淡入 | 以 `xfade` 的速度淡出，完全消失后停止（返回开头） |
| `play`（没有正在播放的曲目。从暂停状态恢复播放时也相同） | 在约 0.1 秒内淡入 | - |
| `pause` / `stop` | - | 在约 0.7 秒内淡出，完全消失后暂停 / 停止 |
| 循环返回开头时 | 在约 0.1 秒内淡入（不进行交叉淡化） | - |

新曲目从一半音量开始淡入。`xfade` 改变的时间如下。

| 设置 | 原播放曲目完全淡出所需时间 | 新曲目完全淡入所需时间 |
|---|---|---|
| `slow` | 约 13 秒 | 约 7 秒 |
| `normal` | 约 5 秒 | 约 2.5 秒 |
| `fast` | 约 3 秒 | 约 1.4 秒 |
| 默认 | 约 2 秒 | 约 1 秒 |

- 时间是在最大音量时的参考值。从较低音量开始淡出时，所需时间会相应缩短。
- `xfade` 的设置从下一次 `play` 开始生效。
- `load` 不会停止正在播放的曲目。曲目切换由 `play` 触发。

### 事件

调用 SAORI 的 ghost 会收到以下事件。

- `OnDSAPlayFinish`: 曲目播放至结尾（`loop` 禁用时）。通过 `stop` 停止时不会触发。<br />Reference0: `load` 指定的文件名（保持指定时的原样。相对路径仍为相对路径）
- `OnDSAPlayLoop`: 循环播放时返回曲目开头。<br />Reference0: `load` 指定的文件名

### 与原作的区别

- 相对路径的基准不是 DLL 所在的位置，在 Direct SSTP 中为 ghost 的 `master` 文件夹。
- 对于未知命令，原作返回 200，而 SSP 返回 400。
- 未实现与歌词相关的命令。`mvolume`只会记住数值。
- 由于使用文件路径识别曲目，即使`load`与正在播放的曲目相同的文件后再执行`play`，只要曲目仍在播放，就不会执行任何操作。
