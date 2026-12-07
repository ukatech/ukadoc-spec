# 关于 `\![move]`、`\![moveasync]`

新规格：（SSP 2.3.85及以后版本）

`\![move(async),--X=X座標,--Y=Y座標,--time=移動時間,--base=移動基準,--base-offset=基準とするキャラ基準位置,--move-offset=動かすキャラ基準位置,--option=オプション,--event=ID,--ease=緩急]`

所有参数都可以省略，顺序也可以更改。参数名不区分大小写（例如也可以写成--x=10）

旧规格：

`\![move(async),X座標,Y座標,移動時間,移動基準,基準とするキャラ基準位置,動かすキャラ基準位置]`

移动时间及其后的参数可以省略。

*X坐标、Y坐标*指定目标坐标。<br />
也可以指定负值。<br />
如果省略其中一个坐标或指定为"fix"，则保持该坐标不变。<br />
省略时为"fix"

*移动时间*的单位为毫秒。<br />
省略移动时间或指定为0时，瞬间移动。<br />
省略时为0

*基准位置*是作为移动基准（相对坐标的原点）的角色等。<br />
指定方法如下。<br />
省略时为screen

- **screen**: 以当前角色窗口所在显示器的左上角为原点的坐标。默认值
- **primaryscreen**: 以主显示器（ID=1）的左上角为原点的坐标。
- **ID**: 相对于以0,1等指定的ID号scope（对应`\0`、`\1`、`\p[2]`等的编号）中的角色的坐标
- **本体名称/ID**: 相对于通过本体名称（sakura名称、`\0`名称）指定的其他ghost的ID号scope中的角色的坐标
- **me**: 相对于移动角色自身的坐标
- **primaryscreen**: 以主显示器左上角为原点的坐标
- **global**: 系统坐标系（windows中与primaryscreen相同）

*基准角色的基准位置*用于在移动基准指定为角色或screen时，指定以其哪个位置为原点。<br />
以X基准.Y基准的形式指定，分别从<br />
X基准：left,right,base,center<br />
Y基准：top,bottom,base,center<br />
各4个选项中组合，写成right.base等形式。<br />
其中base遵循surfaces.txt中的point.basepos指定。<br />
省略时为left.top

指定screen时不能使用base，指定global时不能使用right,bottom,center。

*移动角色的基准位置*的指定方式与基准角色的基准位置相同。

*选项*可以指定多次。指定方法如下。只能在新规格的格式中指定。

- **ignore-sticky-window**: 忽略通过`\![set,sticky-window]`设置的联动，单独移动
- **force-overlap-events**: 仅在此次移动期间，即使用户设置（ghost.nomikire・ghost.nokasanari）禁用了这些事件，也为正在移动的ghost触发[OnOverlap](../../shiori-event/overlap/OnOverlap.md)・[OnOffscreen](../../shiori-event/overlap/OnOffscreen.md)・[OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md)・[OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md)（`#kasanari`・`#mikire`的自动播放和属性仍遵循设置）。移动结束后恢复遵循设置。\[2.9.45\]

指定*事件ID*（`--event=ID`；`--async=ID`含义相同）后，移动结束时会触发[OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)。ID以`On`开头时，使用该ID作为事件名。不指定则不触发。也可以为`\![move]`（同步）指定，此时事件处理结束后脚本才会继续执行（不播放响应脚本）。\[2.9.45\]

*缓动*（`--ease=`）指定移动速度的变化方式。省略时为`linear`。\[2.9.45\]

- **linear**: 匀速。原有的移动方式
- **in**: 加速（逐渐变快）
- **out**: 减速（逐渐变慢）
- **inout**: 先加速再减速

*移动时的超出屏幕与重叠*：`\![move]`・`\![moveasync]`执行期间，约每100毫秒判定一次超出屏幕与重叠事件（如[OnOverlap](../../shiori-event/overlap/OnOverlap.md)；不移动时约每2秒判定一次）。可以在响应脚本中使用`\![moveasync,cancel]`停止移动。停止位置会因判定周期而产生偏差。\[2.9.45\]<br />
即使在同步的`\![move]`阻塞期间，这些事件仍会触发，响应脚本也会像普通事件一样播放（正在播放的脚本会被中断）。如果希望脚本在移动期间继续执行，请使用`\![moveasync]`。
