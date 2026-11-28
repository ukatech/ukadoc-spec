# 兼容模块

SSP内置了以下常用SAORI DLL的兼容功能。当ghost加载这些DLL时，SSP不会读取DLL，而是替换为内置功能（通过文件名判断）。<br />
\[SSP 2.9.13\] 这些功能也可以通过Direct SSTP调用，名称为DLL名去掉`.dll`后的名称（如`Module: string`）。参数和返回值与原版SAORI相同。

`houchi` `clipcopy` `textcopy` `saori_ip` `saori_cpuid` `mciaudio` `cpuusage` `httpc` `string` `hanayu` `osuwari`（`osuwari`自 \[SSP 2.9.33\] 起支持）

\[SSP 2.9.40\] 可以通过Direct SSTP使用[internal_system](internal_system/index.md)的[ListModulesCompat](internal_system/internal_system.ListModulesCompat.md)查询兼容模块名称，使用[ListFunctions](internal_system/internal_system.ListFunctions.md)查询命令名称。

\[SSP 2.9.40\] `dsaudio`与上述模块不同，不会将DLL的加载替换为内置功能。只有通过Direct SSTP以`Module: dsaudio`调用时才能使用（如果ghost持有`dsaudio.dll`，则会读取真正的DLL）。

- 由于Direct SSTP没有`load` / `unload`，具有各ghost独立状态的模块（`mciaudio` / `httpc` / `string` / `hanayu` / `dsaudio`）会在该ghost首次调用时初始化，并在ghost结束时（包括重新加载SHIORI）丢弃。其状态与作为DLL加载的模块不共享。
- 在没有ghost的情况下调用时，依赖ghost的操作（`httpc`的获取、保存和`bg`，`hanayu`的`show`，`mciaudio`的`load` / `play` / `loop` / `stop`，`dsaudio`的`load` / `play`）会返回400（`ghost required`）。
- `houchi`在加载时发挥作用，因此通过Direct SSTP调用不会产生任何效果。
- Direct SSTP的请求由SSP主线程处理，因此请使用`bg`进行`httpc`的获取（否则获取期间SSP界面会停止响应）。

## osuwari \[SSP 2.9.33\]

兼容ukiya的`Osuwari.dll`。使ghost的窗口跟随前台窗口、指定窗口或屏幕的矩形区域（与[`\![set,alignmenttodesktop,osuwari,…]`](../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md)的处理相同，选项的含义也在该页面说明）。参数与原版相同，均为位置参数。

- `START`: 从`Argument1`开始依次为控制对象的HWND / 跟随对象（`ACTIVE` `FIX` `@タイトル` `#ハンドル`） / 原点（`TL` `TR` `BL` `BR`） / x偏移 / y偏移 / 更新间隔（毫秒，0表示100） / （可省略）选项（`XMOVE` `YMOVE` `NOCLIP` `BACK`，以空格分隔。`BACK`使窗口置于目标窗口的正后方，原版没有此选项） / （可省略）无法停靠时的设置（`DESKTOP` `WORKAREA`以及`CENTER` `LEFT` `RIGHT` `TOP` `BOTTOM`，以空格分隔） / （可省略）超出屏幕边缘的容许边距（`左_上_右_下`）。
  - 省略第7个及之后的参数时，会沿用上一次`START`的值。此行为与原版相同。`\![set,alignmenttodesktop,osuwari,…]`则每次将省略的选项设为默认值（不沿用）。
  - 控制对象的HWND只能指定通过`OnHWND`事件（`hwnd`）通知的**该ghost的角色窗口**。不会移动其他窗口（找不到时返回500）。
- `STOP`: 停止SAORI设置的停靠，并将对齐方式恢复为ghost、shell的默认设置（`descript.txt`）。如果`descript.txt`的默认设置为osuwari，则重新以osuwari停靠。不会停止通过`\![set,alignmenttodesktop,osuwari,…]`设置的停靠。卸载SAORI时（包括重新加载SHIORI）也会停止。
- 成功时返回204，参数不足或无法解析时返回400，找不到控制对象的HWND时返回500（`source window is not exist`）。
- 与原版的区别如下。
  - 窗口矩形按可见边框测量。
  - 基准屏幕为目标窗口所在的显示器（超出屏幕边缘的判断使用所有显示器合并后的区域）。
  - 不存在原版指定`DESKTOP`时`side`始终为`TOP`的问题。
  - 不会停靠在最小化或隐藏的窗口上。
  - 无需在shell的`descript.txt`中写入`seriko.alignmenttodesktop,free`。
- 重命名的DLL（如`osuwari0.dll`）不属于兼容对象，会读取真正的DLL。

## dsaudio \[SSP 2.9.40\]

兼容miyama的`dsaudio.dll`（1.5.1）。使用与ghost的`\![sound]`相同的播放机制播放声音。参数与原版相同，均为位置参数，在`Argument0`中传入命令名，在`Argument1`中传入值。

- `hwnd`: 仅接受此参数。事件会发送给该ghost。
- `load`: 读取`Argument1`指定的文件。文件存在时`Result`为`S_OK`，不存在时为`E_FAIL`（不会检查是否可以播放）。`Value0`返回曲名，`Value1`返回艺术家名，`Value2`返回专辑名（从ID3、ASF、Vorbis comment等标签读取。没有标签的项目为空）。在Direct SSTP中，相对路径以ghost的`master`文件夹为基准（原版以DLL所在位置为基准）。正在播放的曲目不会停止。
- `play`: 播放通过`load`加载的曲目。对正在播放的曲目执行`play`不会产生任何效果。对已暂停的曲目执行`play`会从暂停位置继续播放。未执行`load`时返回204。
- `pause`: 将已加载的曲目淡出后暂停。
- `stop`: 将已加载的曲目淡出后停止，并返回开头。通过此命令停止时不会触发`OnDSAPlayFinish`。
- `loop`: 在`Argument1`中指定`enable` / `disable`（默认为`disable`）。启用后，曲目播放结束时会返回开头继续播放。
- `volume`: 在`Argument1`中指定0～10000（默认为10000）。省略`Argument1`时，在`Result`中返回当前值。音量按与原版相同的曲线确定（5000时约为-29dB）。
- `mvolume`: 原版操作Windows的主音量，但SSP不修改OS设置，因此只记住并返回该值（音量不变）。
- `seek`: 在`Argument1`中指定0（开头）～10000（末尾），调整当前曲目的播放位置。
- `xfade`: 在`Argument1`中以`slow` / `normal` / `fast`指定切换曲目时的交叉淡化速度。未指定时的速度比`fast`稍快（原版readme写的是“默认为`normal`”，但原版实际的默认值也如下表的“默认”行所示）。
- `sing` / `singoffset` / `singghost` / `singghost_all` / `ghostlist`: 与歌词有关的命令。未实现，返回204。

### 交叉淡化（`xfade`）

交叉淡化**不是为循环播放设计的**。执行`play`时，如果另一首曲目正在播放，则会将原曲目淡出的同时淡入新曲目。

| 场景 | 新曲目 | 原曲目 |
|---|---|---|
| `play`（另一首曲目正在播放） | 以`xfade`的速度淡入 | 以`xfade`的速度淡出，静音后停止（返回开头） |
| `play`（没有正在播放的曲目；从暂停状态恢复时也相同） | 约0.1秒内淡入 | - |
| `pause` / `stop` | - | 约0.7秒内淡出，静音后暂停 / 停止 |
| 循环返回开头时 | 约0.1秒内淡入（不进行交叉淡化） | - |

新曲目从音量一半的位置开始淡入。`xfade`改变的时间如下。

| 设置 | 原曲目淡出所需时间 | 新曲目完全淡入所需时间 |
|---|---|---|
| `slow` | 约13秒 | 约7秒 |
| `normal` | 约5秒 | 约2.5秒 |
| `fast` | 约3秒 | 约1.4秒 |
| 默认 | 约2秒 | 约1秒 |

- 时间是音量最大时的估计值。从较低音量开始淡出时，时间会相应缩短。
- `xfade`的设置从下一次`play`开始生效。
- `load`不会停止正在播放的曲目。曲目切换在执行`play`时发生。

### 事件

以下事件会发送给调用SAORI的ghost。

- `OnDSAPlayFinish`: 曲目播放完毕（`loop`无效时）。通过`stop`停止时不会触发。<br />Reference0: `load`指定的文件名（保持指定时的形式，相对路径仍为相对路径）
- `OnDSAPlayLoop`: 循环播放时返回曲目开头。<br />Reference0: `load`指定的文件名

### 与原版的区别

- 在Direct SSTP中，相对路径以ghost的`master`文件夹为基准，而不是以DLL所在位置为基准。
- 对于未知命令，原版返回200，而SSP返回400。
- 未实现与歌词有关的命令。`mvolume`只记住值。
- 由于曲目通过文件路径识别，即使`load`了与正在播放的曲目相同的文件后再执行`play`，只要该曲目仍在播放，就不会产生任何效果。
