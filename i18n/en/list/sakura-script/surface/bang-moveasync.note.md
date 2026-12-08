# About `\![move]` and `\![moveasync]`

New syntax: (SSP 2.3.85 and later)

`\![move(async),--X=X座標,--Y=Y座標,--time=移動時間,--base=移動基準,--base-offset=基準とするキャラ基準位置,--move-offset=動かすキャラ基準位置,--option=オプション,--event=ID,--ease=緩急]`

All parameters are optional and may be specified in any order. Parameter names are case-insensitive (for example, --x=10 is also valid).

Old syntax:

`\![move(async),X座標,Y座標,移動時間,移動基準,基準とするキャラ基準位置,動かすキャラ基準位置]`

The movement time and subsequent parameters are optional.

*X coordinate and Y coordinate* specify the destination coordinates.<br />
Negative values are allowed.<br />
If either coordinate is omitted or specified as "fix", its current value is retained.<br />
Default: "fix"

*Movement time* is specified in milliseconds.<br />
If omitted or set to 0, movement is instantaneous.<br />
Default: 0

*Movement reference* specifies the character or other reference used as the origin for relative coordinates.<br />
The available values are:<br />
Default: screen

- **screen**: Coordinates relative to the upper-left corner of the monitor containing the character window. Default.
- **primaryscreen**: Coordinates relative to the upper-left corner of the main monitor (ID=1).
- **ID**: Coordinates relative to the character in the scope identified by an ID such as 0 or 1 (corresponding to the numbers in `\0`, `\1`, `\p[2]`, etc.).
- **Main character name/ID**: Coordinates relative to the character in the ID scope of another ghost, specified by its main character name (sakura name, `\0` name).
- **me**: Coordinates relative to the character being moved.
- **primaryscreen**: Coordinates relative to the upper-left corner of the primary monitor.
- **global**: System coordinates (the same as primaryscreen on Windows).

*Reference character anchor* specifies which point to use as the origin when a character or screen is specified as the movement reference.<br />
Specify it in the form X anchor.Y anchor, using the following values:<br />
X anchor: left,right,base,center<br />
Y anchor: top,bottom,base,center<br />
Combine one of the four values for each axis, as in right.base.<br />
The base value follows the point.basepos setting in surfaces.txt.<br />
Default: left.top

For screen, base is unavailable; for global, right,bottom,center are unavailable.

*Moving character anchor* is specified in the same way as the reference character anchor.

*Options* can be specified multiple times. The available values are listed below. They can only be specified using the new syntax.

- **ignore-sticky-window**: Move independently, ignoring the linkage configured by `\![set,sticky-window]`.
- **force-overlap-events**: While this movement is active, generate [OnOverlap](../../shiori-event/overlap/OnOverlap.md), [OnOffscreen](../../shiori-event/overlap/OnOffscreen.md), [OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md), and [OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md) for the moving ghost only, even if disabled by user settings (ghost.nomikire and ghost.nokasanari). Auto-play and properties for `#kasanari` and `#mikire` still follow the settings. When movement ends, the settings take effect again. \[2.9.45\]

When an *event ID* (`--event=ID`; `--async=ID` has the same meaning) is specified, [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md) occurs when movement ends. If the ID starts with `On`, that ID is used as the event name. No event occurs if it is omitted. It can also be specified for `\![move]` (synchronous); in that case, the script resumes after event processing finishes (the response script is not played). \[2.9.45\]

*Easing* (`--ease=`) controls the acceleration and deceleration of movement. The default is `linear`. \[2.9.45\]

- **linear**: Constant speed. The conventional behavior.
- **in**: Acceleration (gradually faster).
- **out**: Deceleration (gradually slower).
- **inout**: Acceleration followed by deceleration.

*Offscreen and overlap during movement*: While `\![move]` or `\![moveasync]` is active, offscreen and overlap conditions for events such as [OnOverlap](../../shiori-event/overlap/OnOverlap.md) are checked approximately every 100 milliseconds (approximately every 2 seconds when not moving). Movement can be stopped with `\![moveasync,cancel]` in the response script. The stopping position may differ by up to one check interval. \[2.9.45\]<br />
These events also occur while the script is paused by synchronous `\![move]`, and their response scripts are played as with ordinary events (interrupting the currently playing script). Use `\![moveasync]` to continue the script during movement.
