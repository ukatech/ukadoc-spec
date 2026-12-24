# sakura.balloon.offsetx,坐标

**カテゴリ:** descript.txt

本体侧 balloon 位置的X坐标。<br />
在 offsetx / offsety 后附加一个表示方向的字符，可以根据 balloon 的显示位置使用不同的值（仅限 SSP）。

- **offsetx / offsety**: 不指定方向。未写入下列设置时使用的默认值。
- **offsetxl / offsetyl**: 在 shell 左侧显示 balloon 时使用。
- **offsetxr / offsetyr**: 在 shell 右侧显示 balloon 时使用。
- **offsetxc / offsetyc**: 在 shell 头顶或脚下显示 balloon 时使用。两种居中位置共用。
- **offsetxb / offsetyb**: 在 shell 脚下显示 balloon 时使用。用于头顶和脚下需要不同值的情况。

未写入时使用的值如下。X坐标和Y坐标分别独立确定。

- **没有 offsetxb 时**: 按 offsetxc → offsetx 的顺序查找。
- **没有 offsetxc / offsetxl / offsetxr 时**: 使用 offsetx。

显示位置由 balloon 的 descript.txt 中的[windowposition.x](../../balloon/descript-txt/windowposition.x.md)、shell 的[sakura.balloon.alignment](sakura.balloon.alignment.md)以及 Sakura Script 的[`\![set,balloonalign,ID]`](../../../list/sakura-script/balloon-text/bang-set-balloonalign-ID.md)决定。

**注意符号。**X坐标的正方向在所有情况下都是靠近 shell 的方向：显示在左侧时向右为正，显示在右侧时**向左**为正（头顶和脚下则向右为正）。Y坐标始终向下为正。<br />
但0的位置（基准）因方向而异。左右两侧以 balloon 上端与 shell 图像上端对齐的位置为基准；头顶以 balloon 下端接触 shell 图像上端的位置为基准；脚下以 balloon 上端接触 shell 图像下端的位置为基准。

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。两边都写入时，shell 侧优先。

**既定値:** 0

**対応:** Materia / SSP / CROW
