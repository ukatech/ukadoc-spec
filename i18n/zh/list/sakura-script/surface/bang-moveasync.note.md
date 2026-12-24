# 关于 `\![move]`、`\![moveasync]`

将角色窗口移动到指定位置。两个标签的区别仅在于是否等待移动结束，参数相同。

- **`\![move]`**: 脚本暂停，直到移动结束（同步）。
- **`\![moveasync]`**: 移动的同时继续执行脚本（异步）。可用 `\![moveasync,cancel]` 中途停止。

`\![move,--X=X座標,--Y=Y座標,--time=移動時間,--base=基準,--base-offset=基準の中の点,--move-offset=サーフェスの中の点,--option=オプション,--event=ID,--ease=緩急]`

所有参数均可省略，顺序不限。名称不区分大小写（也可以写成 `--x=10`）。SSP 2.3.85 之前的写法参见[旧规范的写法](bang-moveasync.note.md#旧仕様の書き方)。

## 常用写法

| 目的 | 写法 |
|---|---|
| 从当前位置向右移动 100 像素 | `\![move,--X=100,--time=500,--base=me]` |
| 移动到屏幕左端（高度不变） | `\![move,--X=0,--time=500]` |
| 移动到屏幕右端（高度不变） | `\![move,--X=0,--time=500,--base-offset=right.top,--move-offset=right.top]` |
| 将搭档侧移动到本体侧的左边（高度不变） | `\1\![move,--X=0,--time=500,--base=0,--base-offset=left.top,--move-offset=right.top]` |
| 移动到屏幕中央 | `\![move,--X=0,--Y=0,--time=500,--base-offset=center.center,--move-offset=center.center]` |

## 位置的确定方式

按以下顺序确定。

1. 将 `--base=` 选定的基准中，`--base-offset=` 选定的点作为原点。
2. 从原点移动 `--X=`、`--Y=` 指定的距离。X 向右、Y 向下为正，向左和向上使用负值。
3. 将要移动的 surface 中 `--move-offset=` 选定的点与移动后的点对齐。

![将 surface 的左上角与从工作区域左下角向右 80 像素、向上 400 像素的点对齐](../../../assets/image/move-position.svg)

省略 `--X=`、`--Y=` 的方向不会移动。`0` 表示“与原点对齐”，因此与省略不同。

!!! note "注"
    通过 `\![set,alignmenttodesktop]` 等方式吸附在屏幕边缘的角色，不会沿吸附方向移动（吸附在上方或下方时为垂直方向，吸附在左侧或右侧时为水平方向）。[默认设置](../../../descript/shell/descript-txt/seriko.alignmenttodesktop.md)为吸附在下方，因此需要垂直移动时，应先执行 [`\![set,alignmenttodesktop,free]`](bang-set-alignmenttodesktop-free.md)。

## 参数

| 参数 | 省略时 | 内容 |
|---|---|---|
| `--X=`、`--Y=` | `fix` | 距原点的距离（像素）。也可使用负值。如果是 `fix` 等非数值，则不沿该方向移动 |
| `--time=` | `0` | 移动所需时间（毫秒）。`0` 表示瞬间移动 |
| `--base=` | `screen` | [基准](bang-moveasync.note.md#基準の選び方)。屏幕或角色 |
| `--base-offset=` | `left.top` | 基准中作为原点的[点](bang-moveasync.note.md#点の選び方) |
| `--move-offset=` | `left.top` | 要移动的 surface 中用于对齐的[点](bang-moveasync.note.md#点の選び方) |
| `--option=` | 无 | [选项](bang-moveasync.note.md#オプションの種類)。可指定多个 |
| `--event=` | 无（不触发事件） | 移动[完成事件](bang-moveasync.note.md#完了イベント)的 ID。`--async=` 的作用相同。\[2.9.45\] |
| `--ease=` | `linear` | 移动的[缓动方式](bang-moveasync.note.md#緩急)。\[2.9.45\] |

## 基准的选择方式

在 `--base=` 中填写以下任一值。

- **screen**: 角色当前所在显示器的工作区域（不含任务栏等的部分）。省略时使用此值。
- **primaryscreen**: 主显示器的工作区域。
- **me**: 要移动的角色自身的当前位置。需要按相对当前位置的移动量指定时使用。
- **编号**: 以 `0`、`1` 等编号指定的 scope（`\0`、`\1`、`\p[2]` 等的编号）中的角色。
- **本体侧名称/编号**: 以本体侧名称（`\0` 的名称）指定的其他 ghost 中，该编号的 scope 内的角色。
- **global**: 系统坐标。原点始终为 `0,0`（在 Windows 中为主显示器的左上角），不使用 `--base-offset=` 的指定值。

![基准的 4 种指定方式。蓝色圆点表示省略 --base-offset= 时的原点（基准的左上角）](../../../assets/image/move-base.svg)

## 点的选择方式

`--base-offset=` 和 `--move-offset=` 均以 `X基準.Y基準` 的形式选择矩形中的点。surface 的矩形也包括图像的透明部分。

- **X 基准**: `left`（左端）、`center`（中央）、`right`（右端）、`base`（基准位置）
- **Y 基准**: `top`（上端）、`center`（中央）、`bottom`（下端）、`base`（基准位置）

`base` 是由 surfaces.txt 的 [point.basepos](../../../descript/shell-surfaces/surface-brace/point.basepos.x.md) 确定的角色基准位置。以屏幕为基准时（`screen`、`primaryscreen`），与 `center` 相同。

![通过 left、center、right 与 top、center、bottom 的组合可选择 9 个点，通过 base 可选择基准位置](../../../assets/image/move-point.svg)

即使 `--X=`、`--Y=` 相同，放置位置也会因 `--move-offset=` 而改变。

![放置时，--move-offset= 选定的 surface 中的点与同一个点重合](../../../assets/image/move-offset.svg)

## 选项的种类

在 `--option=` 中填写。指定多个选项时，重复使用 `--option=`。

- **ignore-sticky-window**: 忽略通过 [`\![set,sticky-window]`](bang-set-sticky-window-ID-ID.md) 设置的联动，单独移动。省略时，联动的角色也会一起移动。
- **force-overlap-events**: 仅在此次移动期间，即使用户设置（ghost.nomikire、ghost.nokasanari）禁止了事件，也会对正在移动的 ghost 触发 [OnOverlap](../../shiori-event/overlap/OnOverlap.md)、[OnOffscreen](../../shiori-event/overlap/OnOffscreen.md)、[OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md)、[OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md)（`#kasanari`、`#mikire` 的自动播放和属性仍遵循设置）。移动结束后恢复为遵循设置。省略时，遵循用户设置。\[2.9.45\]

## 完成事件

通过 `--event=` 指定 ID 后，移动结束时会触发 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)。如果 ID 以 `On` 开头，则以该 ID 作为事件名。\[2.9.45\]

也可以为 `\![move]` 指定，此时脚本会在事件处理结束后恢复执行（不会播放响应脚本）。

## 缓动方式

在 `--ease=` 中填写以下任一值。

- **linear**: 匀速。省略时使用此值。
- **in**: 加速（逐渐变快）。
- **out**: 减速（逐渐变慢）。
- **inout**: 先加速后减速。

![--ease= 的 4 种运动方式。linear 为匀速，in 为加速，out 为减速，inout 为先加速后减速](../../../assets/image/move-ease.svg)

## 移动中的超出屏幕和重叠

`\![move]`、`\![moveasync]` 执行期间，约每 100 毫秒判定一次超出屏幕和重叠事件（如 [OnOverlap](../../shiori-event/overlap/OnOverlap.md)）（未移动时约每 2 秒判定一次）。可通过响应脚本中的 `\![moveasync,cancel]` 停止移动。停止位置会因判定周期而产生偏差。\[2.9.45\]

即使脚本因同步的 `\![move]` 而暂停，这些事件仍会触发，响应脚本也会像普通事件一样播放（正在播放的脚本会被中断）。需要在移动期间继续执行脚本时，请使用 `\![moveasync]`。

## 旧规范的写法

SSP 2.3.84 及以前的版本按以下顺序排列参数。当前版本的 SSP 仍然支持。

`\![move,X座標,Y座標,移動時間,基準,基準の中の点,サーフェスの中の点]`

- 从移动时间开始的参数可从后往前依次省略。省略时的值与具名参数写法相同。
- 不能使用 `--option=`、`--event=`、`--ease=`。
- 与具名参数混用时，按顺序指定的参数会全部被忽略。

以下两种写法含义相同。

```sakurascript
\![move,80,-400,2500,screen,left.bottom,left.top]
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]
```
