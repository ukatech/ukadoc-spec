# About `\![move]` and `\![moveasync]`

New specification: (SSP 2.3.85 and later)

`\![move(async),--X=X座標,--Y=Y座標,--time=移動時間,--base=移動基準,--base-offset=基準とするキャラ基準位置,--move-offset=動かすキャラ基準位置,--option=オプション,--event=ID,--ease=緩急]`

All parameters are optional and may be specified in any order. Parameter names are case-insensitive (for example, --x=10 is also valid).

Old specification:

`\![move(async),X座標,Y座標,移動時間,移動基準,基準とするキャラ基準位置,動かすキャラ基準位置]`

The movement time and subsequent parameters are optional.

*X coordinate and Y coordinate* specify the destination coordinates.<br />
Negative values are also allowed.<br />
If either is omitted or specified as "fix", that coordinate is retained.<br />
The default is "fix".

*Movement time* is in milliseconds.<br />
If omitted or set to 0, movement is instantaneous.<br />
The default is 0.

*Reference position* specifies the character or other object used as the movement reference (the origin for relative coordinates).<br />
Specify it as follows.<br />
The default is screen.

- **screen**: Coordinates relative to the upper-left corner of the monitor containing the character window. This is the default.
- **primaryscreen**: Coordinates relative to the upper-left corner of the main monitor (ID=1).
- **ID**: Coordinates relative to the character in the scope specified by an ID such as 0 or 1 (corresponding to the numbers in `\0`, `\1`, `\p[2]`, etc.).
- **main character name/ID**: Coordinates relative to the character in the specified ID scope of another ghost, identified by its main character name (sakura name, `\0` name).
- **me**: Coordinates relative to the moving character itself.
- **primaryscreen**: Coordinates relative to the upper-left corner of the primary monitor.
- **global**: System coordinates (the same as primaryscreen on Windows).

*Reference character anchor position* specifies which point to use as the origin when a character or screen is specified as the movement reference.<br />
Specify it in the form X anchor.Y anchor, combining one of the four values for each axis:<br />
X anchor: left,right,base,center<br />
Y anchor: top,bottom,base,center<br />
For example, write right.base.<br />
The base value follows the point.basepos setting in surfaces.txt.<br />
The default is left.top.

When screen is specified, base cannot be used; when global is specified, right, bottom, and center cannot be used.

*Moving character anchor position* is specified in the same way as the reference character anchor position.

*Options* can be specified multiple times, as follows. They can only be specified using the new syntax.

- **ignore-sticky-window**: Ignore the linkage configured with `\![set,sticky-window]` and move independently.
- **force-overlap-events**: While this movement is in progress, trigger [OnOverlap](../../shiori-event/overlap/OnOverlap.md), [OnOffscreen](../../shiori-event/overlap/OnOffscreen.md), [OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md), and [OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md) for the moving ghost only, even if disabled by user settings (ghost.nomikire and ghost.nokasanari). Automatic playback of `#kasanari` and `#mikire` and properties still follow the settings. When movement ends, the settings take effect again. \[2.9.45\]

If an *event ID* (`--event=ID`; `--async=ID` has the same meaning) is specified, [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md) occurs when movement ends. If the ID starts with `On`, that ID is used as the event name. No event occurs if it is omitted. It can also be specified for synchronous `\![move]`, in which case the script resumes after event processing finishes (the response script is not played). \[2.9.45\]

*Easing* (`--ease=`) controls how the movement speed changes. The default is `linear`. \[2.9.45\]

- **linear**: Constant speed; the traditional behavior.
- **in**: Acceleration (gradually speeds up).
- **out**: Deceleration (gradually slows down).
- **inout**: Accelerates, then decelerates.

*Offscreen and overlap during movement*: While `\![move]` or `\![moveasync]` is running, offscreen and overlap events (such as [OnOverlap](../../shiori-event/overlap/OnOverlap.md)) are checked approximately every 100 milliseconds (approximately every 2 seconds when not moving). Movement can be stopped with `\![moveasync,cancel]` in the response script. The stopping position may be offset by up to one check interval. \[2.9.45\]<br />
These events occur even while a script is paused by synchronous `\![move]`, and their response scripts are played as with normal events (interrupting the currently playing script). Use `\![moveasync]` to let the script continue during movement.
