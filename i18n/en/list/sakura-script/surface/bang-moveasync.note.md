# About `\![move]` and `\![moveasync]`

Moves the character's window to a specified position. The only difference between the two tags is whether they wait for movement to finish; their arguments are the same.

- **`\![move]`**: Stops the script until movement finishes (synchronous).
- **`\![moveasync]`**: Continues executing the script while moving (asynchronous). Movement can be stopped with `\![moveasync,cancel]`.

`\![move,--X=X座標,--Y=Y座標,--time=移動時間,--base=基準,--base-offset=基準の中の点,--move-offset=サーフェスの中の点,--option=オプション,--event=ID,--ease=緩急]`

All arguments are optional and can be specified in any order. Names are case-insensitive (for example, `--x=10` is valid). For syntax used before SSP 2.3.85, see [Legacy syntax](bang-moveasync.note.md#旧仕様の書き方).

## Common usage

| Goal | Syntax |
|---|---|
| Move 100 pixels right from the current position | `\![move,--X=100,--time=500,--base=me]` |
| Move to the left edge of the screen without changing height | `\![move,--X=0,--time=500]` |
| Move to the right edge of the screen without changing height | `\![move,--X=0,--time=500,--base-offset=right.top,--move-offset=right.top]` |
| Move the partner to the left of the main character without changing height | `\1\![move,--X=0,--time=500,--base=0,--base-offset=left.top,--move-offset=right.top]` |
| Move to the center of the screen | `\![move,--X=0,--Y=0,--time=500,--base-offset=center.center,--move-offset=center.center]` |

## How the position is determined

The position is determined in this order.

1. Use the point selected by `--base-offset=` within the reference selected by `--base=` as the origin.
2. Move from the origin by `--X=` and `--Y=`. Positive X is right and positive Y is down. Use negative values for left and up.
3. Align the point selected by `--move-offset=` on the surface being moved with the resulting position.

![Align the top-left corner of the surface with a point 80 pixels right and 400 pixels up from the bottom-left corner of the work area](../../../assets/image/move-position.svg)

No movement occurs along an axis if `--X=` or `--Y=` is omitted for that axis. `0` means "align with the origin" and is therefore different from omitting the argument.

!!! note "Note"
    A character attached to a screen edge by `\![set,alignmenttodesktop]` or a similar command cannot move along the attached axis (vertically if attached to the top or bottom, horizontally if attached to the left or right). The [default setting](../../../descript/shell/descript-txt/seriko.alignmenttodesktop.md) attaches the character to the bottom, so execute [`\![set,alignmenttodesktop,free]`](bang-set-alignmenttodesktop-free.md) first to move vertically.

## Arguments

| Argument | Default | Description |
|---|---|---|
| `--X=`, `--Y=` | `fix` | Distance from the origin in pixels. Negative values are allowed. A nonnumeric value such as `fix` prevents movement along that axis |
| `--time=` | `0` | Movement duration in milliseconds. `0` moves instantly |
| `--base=` | `screen` | [Reference](bang-moveasync.note.md#基準の選び方): a screen or character |
| `--base-offset=` | `left.top` | The [point](bang-moveasync.note.md#点の選び方) within the reference to use as the origin |
| `--move-offset=` | `left.top` | The [point](bang-moveasync.note.md#点の選び方) on the surface being moved to align |
| `--option=` | None | [Options](bang-moveasync.note.md#オプションの種類). Multiple options can be specified |
| `--event=` | None (no event occurs) | ID of the movement [completion event](bang-moveasync.note.md#完了イベント). `--async=` has the same effect. \[2.9.45\] |
| `--ease=` | `linear` | Movement [easing](bang-moveasync.note.md#緩急). \[2.9.45\] |

## Choosing a reference

Specify one of the following for `--base=`.

- **screen**: The work area of the monitor containing the character (excluding the taskbar and similar areas). This is the default.
- **primaryscreen**: The work area of the primary monitor.
- **me**: The current position of the character being moved. Use this to specify movement relative to the current position.
- **number**: The character in the scope specified by a number such as `0` or `1` (the number in `\0`, `\1`, `\p[2]`, and so on).
- **main character name/number**: The character in the specified scope of another ghost, identified by its main character name (the name of `\0`).
- **global**: System coordinates. The origin is always `0,0` (the top-left corner of the primary monitor on Windows), and `--base-offset=` is ignored.

![Four reference choices. Blue circles show the origin when --base-offset= is omitted (the top-left corner of the reference)](../../../assets/image/move-base.svg)

## Choosing a point

Both `--base-offset=` and `--move-offset=` select a point within a rectangle in the form `X基準.Y基準`. The surface rectangle includes transparent parts of the image.

- **X reference**: `left` (left edge), `center` (center), `right` (right edge), `base` (base position)
- **Y reference**: `top` (top edge), `center` (center), `bottom` (bottom edge), `base` (base position)

`base` is the character's base position, determined by [point.basepos](../../../descript/shell-surfaces/surface-brace/point.basepos.x.md) in surfaces.txt. When the reference is a screen (`screen` or `primaryscreen`), it is equivalent to `center`.

![The combinations of left, center, right and top, center, bottom select nine points; base selects the base position](../../../assets/image/move-point.svg)

Even with the same `--X=` and `--Y=`, the resulting position depends on `--move-offset=`.

![The surface is positioned so that the point selected by --move-offset= aligns with the same point](../../../assets/image/move-offset.svg)

## Option types

Specify these with `--option=`. To specify multiple options, repeat `--option=`.

- **ignore-sticky-window**: Ignore links configured with [`\![set,sticky-window]`](bang-set-sticky-window-ID-ID.md) and move the character independently. By default, linked characters also move.
- **force-overlap-events**: Only while this movement is in progress, trigger [OnOverlap](../../shiori-event/overlap/OnOverlap.md), [OnOffscreen](../../shiori-event/overlap/OnOffscreen.md), [OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md), and [OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md) for the ghost being moved, even if disabled by user settings (ghost.nomikire and ghost.nokasanari). Automatic playback of `#kasanari` and `#mikire` and properties follow the settings. The settings take effect again when movement ends. By default, user settings are followed. \[2.9.45\]

## Completion event

If an ID is specified with `--event=`, [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md) occurs when movement finishes. If the ID starts with `On`, that ID is used as the event name. \[2.9.45\]

This can also be used with `\![move]`; in that case, the script resumes after event handling finishes (the response script is not played).

## Easing

Specify one of the following for `--ease=`.

- **linear**: Constant speed. This is the default.
- **in**: Accelerate gradually.
- **out**: Decelerate gradually.
- **inout**: Accelerate, then decelerate.

![Four movements for --ease=: linear moves at constant speed, in accelerates, out decelerates, and inout accelerates then decelerates](../../../assets/image/move-ease.svg)

## Moving offscreen and overlapping during movement

While `\![move]` or `\![moveasync]` is moving, offscreen and overlap events (such as [OnOverlap](../../shiori-event/overlap/OnOverlap.md)) are checked approximately every 100 milliseconds (approximately every 2 seconds when not moving). Movement can be stopped with `\![moveasync,cancel]` in the response script. The stopping position may differ by up to one check interval. \[2.9.45\]

Even while a script is paused by synchronous `\![move]`, these events occur and their response scripts play as with normal events (interrupting the script currently playing). Use `\![moveasync]` to continue the script during movement.

## Legacy syntax

In SSP 2.3.84 and earlier, arguments were specified in the following order. This syntax still works in current SSP versions.

`\![move,X座標,Y座標,移動時間,基準,基準の中の点,サーフェスの中の点]`

- Arguments from the movement duration onward can be omitted from the end. Default values are the same as for named arguments.
- `--option=`, `--event=`, and `--ease=` cannot be used.
- If mixed with named arguments, all positional arguments are ignored.

The following two commands are equivalent.

```sakurascript
\![move,80,-400,2500,screen,left.bottom,left.top]
\![move,--X=80,--Y=-400,--time=2500,--base=screen,--base-offset=left.bottom,--move-offset=left.top]
```
