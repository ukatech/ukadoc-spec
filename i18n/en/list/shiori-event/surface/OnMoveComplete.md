# OnMoveComplete

**カテゴリ:** Surface events

Occurs when a movement initiated by `\![move]` or `\![moveasync]` (or SSTP `EXECUTE MoveAsync`) ends, if an ID was assigned using `--event=` or `--async=` (which have the same meaning).<br />
The event does not occur if no ID was assigned.<br />
If the ID does not start with `On`, `OnMoveComplete` occurs and the ID is placed in Reference0. If the ID starts with `On`, an event with that ID as its name occurs instead (the ID is also placed in Reference0).<br />
The same event occurs whether the destination is reached or the movement is stopped early; Reference2 distinguishes the results.

- **Reference0**: The ID specified by `--event=` or `--async=`.
- **Reference1**: The scope number of the character that was moved.
- **Reference2**: The result: `complete` (the destination was reached, including movements with no displacement or instantaneous movements) or `canceled` (stopped by `\![moveasync,cancel]`, replaced by another movement of the same type, or the character's window does not exist).
- **Reference3**: The X position at the end of the movement. This is the left edge of the bounding box of the moved character's surface image, in the same coordinate system as `--base=global`. Empty if the window does not exist.
- **Reference4**: The Y position at the end of the movement (the top edge). Empty if the window does not exist.
- **Reference5**: The remaining X distance (in pixels, signed: "original target − actual position"). 0 for `complete`. Empty if the window does not exist.
- **Reference6**: The remaining Y distance.
- **Reference7**: Milliseconds elapsed since the movement started.

For `\![move]` (synchronous), the paused script resumes after this event has been processed. The resumed script can read results recorded in variables by the event handler. However, because the event is sent as a notification in synchronous mode, its response script is not played.<br />
For `\![moveasync]`, the response script is played as with a normal event (the character can speak on arrival).<br />
The event does not occur if the movement is discarded because the ghost exits or the shell is switched.

A subsequent movement can be specified with `--base=me` (coordinates relative to the character being moved). To continue for the remaining distance from the stopped position, put Reference5 and Reference6 in `--X=` and `--Y=`. To slide along a wall, set `--X=0` and move vertically only.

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
