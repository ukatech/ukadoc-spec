# OnMoveComplete

**カテゴリ:** Surface event

Occurs when a move finishes after an ID has been assigned to `\![move]` or `\![moveasync]` (also applies to `EXECUTE MoveAsync` in SSTP) using `--event=` or `--async=` (which have the same meaning).<br />
It does not occur if no ID is assigned.<br />
The event provides the end state of the move (completion or interruption), the final position, the remaining movement, and the elapsed time.<br />
If the ID does not begin with `On`, this `OnMoveComplete` event occurs and the ID is passed in Reference0. If the ID begins with `On`, the event occurs with that ID as its name (and the ID is passed in Reference0).<br />
Whether the move arrives or is stopped midway, only one event occurs, and Reference2 distinguishes the result.

- **Reference0**: The ID specified with `--event=` or `--async=`.
- **Reference1**: The scope number of the character that was moved.
- **Reference2**: The result. Either `complete` (arrived at the destination; also applies to moves with no movement and immediate moves) or `canceled` (stopped by `\![moveasync,cancel]`, replaced by another move for the same character, or the character has no window).
- **Reference3**: The final X position. The left edge of the bounding box of the moved character's surface image, in the same coordinate system as `--base=global`. Empty if there is no window.
- **Reference4**: The final Y position (similarly, the top edge). Empty if there is no window.
- **Reference5**: The remaining X movement (pixels, signed; "original target − actual position"). 0 for `complete`. Empty if there is no window.
- **Reference6**: The remaining Y movement.
- **Reference7**: Milliseconds elapsed since the move started.

With `\![move]` (synchronous), the paused script resumes after this event has been handled. The resumed script can read results recorded in variables by the event handler. However, in the synchronous case, the event is sent as a notification, so the response script is not played.<br />
With `\![moveasync]`, the response script is played as with a normal event (allowing the character to speak upon arrival).<br />
The event does not occur when a move is discarded because the ghost exits or the shell is switched.

A subsequent move can be written using `--base=me` (coordinates relative to the character being moved). To continue the remaining distance from the stopped position, put Reference5 and Reference6 in `--X=` and `--Y=`. To slide along a wall, set `--X=0` and move only vertically.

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
