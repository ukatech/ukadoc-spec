# OnMoveComplete

**カテゴリ:** surface 事件

使用 `--event=` 或 `--async=`（含义相同）为 `\![move]`、`\![moveasync]`（SSTP 的 `EXECUTE MoveAsync` 也一样）指定 ID 时，在移动结束时触发。<br />
不指定 ID 则不会触发。<br />
事件会传递移动结束状态（完成或中断）、结束时的位置、剩余移动量和经过时间。<br />
ID 不以 `On` 开头时，触发此 `OnMoveComplete`，ID 填入 Reference0。ID 以 `On` 开头时，以该 ID 为事件名触发事件（ID 填入 Reference0）。<br />
无论到达目的地还是中途被停止，都只触发一次事件，通过 Reference2 区分结果。

- **Reference0**: 通过 `--event=`、`--async=` 指定的 ID。
- **Reference1**: 被移动角色的 scope 编号。
- **Reference2**: 结果。`complete`（已到达目的地；没有位移的移动和即时移动也属于此情况）或 `canceled`（被 `\![moveasync,cancel]` 停止、被相同的移动替换、角色窗口不存在，三者之一）。
- **Reference3**: 结束时的 X 坐标。为被移动角色的 surface 图像外接框左边缘，使用与 `--base=global` 相同的坐标系。窗口不存在时为空。
- **Reference4**: 结束时的 Y 坐标（同样为上边缘）。窗口不存在时为空。
- **Reference5**: X 方向剩余移动量（像素，带符号，“原目标位置 − 实际位置”）。`complete` 时为 0。窗口不存在时为空。
- **Reference6**: Y 方向剩余移动量。
- **Reference7**: 从开始移动起经过的毫秒数。

对于 `\![move]`（同步），此事件处理结束后，暂停的脚本才会继续执行。继续执行的脚本可以读取事件处理中记录到变量的结果。但同步时事件以通知形式发送，因此不会播放响应脚本。<br />
对于 `\![moveasync]`，响应脚本会像普通事件一样播放（可以在到达后让角色说话）。<br />
ghost 结束或切换 shell 导致移动被丢弃时，不会触发事件。

后续移动可以使用 `--base=me`（相对于被移动角色自身的坐标）编写。要从停止位置继续移动剩余距离，可将 Reference5、Reference6 填入 `--X=`、`--Y=`。要沿墙滑动，可设为 `--X=0`，只沿纵向移动。

**対応:** SSP 2.9.45

## 記述例

```sakurascript
\0\![moveasync,--X=1000,--Y=300,--base=global,--time=3000,--event=MV1]歩いて行く。
```

```
OnMoveComplete
{
	if reference0 == 'MV1' && reference2 == 'canceled' {
		'\0\![moveasync,--base=me,--X=' + reference5 + ',--Y=' + reference6 + ',--time=1000,--event=MV1]'
	}
}
```
