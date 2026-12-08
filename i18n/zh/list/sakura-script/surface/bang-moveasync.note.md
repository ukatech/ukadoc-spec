# 关于 `\![move]`、`\![moveasync]`

新规格：（SSP 2.3.85 及更高版本）

`\![move(async),--X=X座標,--Y=Y座標,--time=移動時間,--base=移動基準,--base-offset=基準とするキャラ基準位置,--move-offset=動かすキャラ基準位置,--option=オプション,--event=ID,--ease=緩急]`

所有参数均可省略，也可以改变顺序。参数名不区分大小写（例如也可以写成 --x=10）。

旧规格：

`\![move(async),X座標,Y座標,移動時間,移動基準,基準とするキャラ基準位置,動かすキャラ基準位置]`

移动时间及之后的参数可以省略。

*X 坐标、Y 坐标*用于指定目标坐标。<br />
也可以指定负值。<br />
省略其中一个坐标或将其指定为 "fix" 时，保持该坐标不变。<br />
省略时为 "fix"

*移动时间*的单位为毫秒。<br />
省略移动时间或指定为 0 时，瞬间移动。<br />
省略时为 0

*基准位置*是作为移动基准（相对坐标原点）的角色等。<br />
指定方法如下。<br />
省略时为 screen

- **screen**: 以角色窗口当前所在显示器的左上角为原点的坐标。默认值
- **primaryscreen**: 以主显示器（ID=1）的左上角为原点的坐标。
- **ID**: 相对于以 0、1 等指定的 ID 号 scope（对应 `\0`、`\1`、`\p[2]` 等的数字）中的角色的坐标
- **本体侧名称/ID**: 相对于以本体侧名称（sakura 名称、`\0` 名称）指定的其他 ghost 的 ID 号 scope 中的角色的坐标
- **me**: 相对于移动角色自身的坐标
- **primaryscreen**: 以主显示器左上角为原点的坐标
- **global**: 系统坐标系（在 Windows 中与 primaryscreen 相同）

*基准角色的基准位置*用于在移动基准指定为角色或 screen 时，指定以其哪个位置为原点。<br />
以 X 基准.Y 基准的形式指定，分别为<br />
X 基准：left,right,base,center<br />
Y 基准：top,bottom,base,center<br />
组合各自的 4 个可选值，写成 right.base 等形式。<br />
其中 base 遵循 surfaces.txt 中的 point.basepos 设置。<br />
省略时为 left.top

指定 screen 时不能使用 base，指定 global 时不能使用 right、bottom、center。

*移动角色的基准位置*的指定方法与基准角色的基准位置相同。

*选项*可以指定多次。指定方法如下。只能在新规格格式中指定。

- **ignore-sticky-window**: 忽略 `\![set,sticky-window]` 的联动设置，单独移动
- **force-overlap-events**: 仅在此次移动期间，即使用户设置（ghost.nomikire、ghost.nokasanari）禁用了这些事件，也让 [OnOverlap](../../shiori-event/overlap/OnOverlap.md)、[OnOffscreen](../../shiori-event/overlap/OnOffscreen.md)、[OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md)、[OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md) 仅对正在移动的 ghost 触发（`#kasanari`、`#mikire` 的自动播放及属性仍遵循设置）。移动结束后恢复按设置运行。\[2.9.45\]

指定*事件 ID*（`--event=ID`，`--async=ID` 含义相同）后，移动结束时会触发 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)。如果 ID 以 `On` 开头，则使用该 ID 作为事件名。不指定则不会触发。也可以为 `\![move]`（同步）指定，此时事件处理结束后脚本才会继续（响应脚本不会播放）。\[2.9.45\]

*缓动*（`--ease=`）用于指定移动的速度变化。省略时为 `linear`。\[2.9.45\]

- **linear**: 匀速，传统的移动方式
- **in**: 加速（逐渐变快）
- **out**: 减速（逐渐变慢）
- **inout**: 先加速再减速

*移动时的画面外与重叠*：在 `\![move]`、`\![moveasync]` 运行期间，画面外和重叠事件（如 [OnOverlap](../../shiori-event/overlap/OnOverlap.md)）约每 100 毫秒判定一次（未移动时约每 2 秒判定一次）。可以在响应脚本中使用 `\![moveasync,cancel]` 停止移动。停止位置会因判定周期而有所偏差。\[2.9.45\]<br />
即使在同步的 `\![move]` 等待期间，这些事件也会触发，响应脚本会像普通事件一样播放（正在播放的脚本会被中断）。如果希望脚本在移动期间继续执行，请使用 `\![moveasync]`。
