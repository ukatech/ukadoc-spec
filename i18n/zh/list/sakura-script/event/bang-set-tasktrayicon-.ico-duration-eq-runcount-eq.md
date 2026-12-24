# `\![set,tasktrayicon,ファイル名.ico,テキスト(,--duration=待機時間(,--runcount=繰り返し回数)(,--interval=再生間隔))]`

**カテゴリ:** 事件命令

将指定的图标文件应用为通知区域（任务托盘）的图标。<br />
文件名可以使用相对于\[执行该命令的 ghost 的文件夹\]或\[执行该命令的 ghost 的文件夹\]/ghost/master 的路径。<br />
文本为鼠标悬停在图标上时显示的内容。省略时为「SSP/Emily/Phase4.5」等，即 SSP/\[正在运行的 ghost 名称\]。<br />
指定 --duration=等待时间(ms) 可使图标显示动画。此时指定 ファイル名.ico，会按末尾数字顺序加载 ファイル名00.ico、ファイル名01.ico…等多个文件，并按指定的等待时间（毫秒）逐帧显示。省略时，.ico 不显示动画。 \[SSP 2.5.58～\]<br />
进一步指定 --runcount 可以设置动画的重复次数。不指定时无限重复。 \[SSP 2.5.59～\]

## 指定动画图像

除 .ico 外，还可以将动画图像（ANI、GIF、APNG、WebP）或静态图像（PNG 等）指定为文件名。无需准备连续编号的 .ico，仅用一个图像文件即可显示动画。 \[SSP 2.9.40～\]

- 动画图像按文件中各帧的等待时间和循环次数播放，无需指定 --duration。
- 指定 --duration=等待时间(ms) 时，会用该值覆盖所有帧的等待时间（限制在 50～10000 毫秒之间）。
- 帧图像会缩小到通知区域图标的大小后使用（显示缩放为 100% 时为 16px 见方，150% 时为 24px 见方，200% 时为 32px 见方。显示缩放改变时会按新大小重新生成）。非正方形图像会保持比例并居中放置。
- .ico（包括连续编号的文件）与以往一样，只有指定 --duration 时才显示动画。
- 此功能仅 SSP 支持。其他 baseware 只能读取 .ico。

## 播放方式

使用 --interval=播放间隔 可以指定动画的播放时机（仅 SSP）。取值与 surfaces.txt 的[动画间隔](../../../descript/shell-surfaces/surface-brace/h-animationinterval/introduction_animationinterval.md)相同。 \[SSP 2.9.40～\]

| 播放间隔 | 行为 |
| --- | --- |
| always | 不停止地无限重复，忽略文件中的循环次数。 |
| runonce | 播放 1 次后停止。 |
| runcount,N | 播放 N 次后停止，与 --runcount=N 相同。 |
| never | 不播放，停在第 1 帧。 |
| rarely | 每秒以四分之一的概率播放 1 次。 |
| sometimes | 每秒以二分之一的概率播放 1 次。 |
| random,N | 每秒以 N 分之一的概率播放 1 次。省略 N 时为 2。 |
| periodic,N | 播放结束后每隔 N 秒播放 1 次。省略 N 时为 1。 |

- 所有方式在播放结束后都停在最后一帧（与 surfaces.txt 的动画相同）。random、periodic、rarely、sometimes 初始时停在第 1 帧，每次播放都从第 1 帧开始。如果希望播放后恢复为第一帧图像，请将最后一帧设为与第一帧相同的图像。
- 不指定 --interval 时，如果指定了 --runcount，则遵循该值；否则遵循文件中的循环次数（ANI 为无限循环；GIF 如果没有 NETSCAPE 扩展，则播放 1 次后停止）。连续编号的 .ico 为无限循环。
- 同时指定 --interval 和 --runcount 时，--interval 优先。但对于 random、periodic、rarely、sometimes，--runcount 用作每次播放的重复次数（不指定时为 1 次）。
- 可以像 `--interval=random,5` 一样用逗号分隔（也可以写成 `--interval=random:5`）。
- 指定的 --duration、--runcount、--interval 在 ghost 最小化及恢复后仍会保留。要将图标恢复为默认值，请将文件名留空并执行 `\![set,tasktrayicon,]`（文本不会恢复）。要连同文本一起恢复，请使用下方的 `--reset`。

## 取消所有指定（--reset）

像 `\![set,tasktrayicon,--reset]` 一样，用 --reset 代替文件名，可以取消通过此标签指定的所有内容，恢复为 descript.txt 中的设置。 \[SSP 2.9.40～\]

- 文件名、文本、--duration、--runcount、--interval 的指定都会被取消。
- 图标恢复为 descript.txt 中的 [icon](../../../descript/ghost/descript-txt/icon.md)（最小化时为 [icon.minimize](../../../descript/ghost/descript-txt/icon.minimize.md)），文本恢复为默认的「SSP/\[正在运行的 ghost 名称\]」（最小化时为「SSP\[Minimize\]/\[正在运行的 ghost 名称\]」）。
- --reset 之后的参数会被忽略。
- 文件名留空的 `\![set,tasktrayicon,]` 只恢复图标，通过此标签指定的文本保持不变。

通过 descript.txt 的 [icon](../../../descript/ghost/descript-txt/icon.md) 和 [icon.minimize](../../../descript/ghost/descript-txt/icon.minimize.md) 指定的图标也可以同样显示动画（播放方式通过 [icon.interval](../../../descript/ghost/descript-txt/icon.interval.md) 和 [icon.minimize.interval](../../../descript/ghost/descript-txt/icon.minimize.interval.md) 指定）。

**対応:** SSP

## 記述例

```sakurascript
\![set,tasktrayicon,normal.ico,ゴースト/通常モード]アイコンを[実行したゴーストのフォルダ]/ghost/masterにあるnormal.icoにし、マウスオン時のメッセージを「ゴースト/通常モード」に変更する。
```

```sakurascript
\![set,tasktrayicon,alert.gif,通知あり,--interval=periodic,10]アイコンを alert.gif のアニメーションにし、再生が終わるたびに10秒待ってからもう一度再生する。
```

```sakurascript
\![set,tasktrayicon,--reset]このタグで指定したアイコンとテキストをすべて取り消して、descript.txtの指定に戻す。
```
