# Compatibility modules

SSP has built-in equivalents of the following commonly used SAORI DLLs. When a ghost loads one of these DLLs, SSP substitutes the built-in functionality instead of reading the DLL, based on its file name.<br />
\[SSP 2.9.13\] These can also be called from Direct SSTP using the DLL name without `.dll` (such as `Module: string`). Arguments and return values are the same as in the original SAORI modules.

`houchi` `clipcopy` `textcopy` `saori_ip` `saori_cpuid` `mciaudio` `cpuusage` `httpc` `string` `hanayu` `osuwari` `freeze` `bln` (`osuwari` since \[SSP 2.9.33\]; `freeze` and `bln` since \[SSP 2.9.53\])

\[SSP 2.9.40\] The names of compatibility modules can be queried from Direct SSTP using [ListModulesCompat](internal_system/internal_system.ListModulesCompat.md) in [internal_system](internal_system/index.md), and their command names using [ListFunctions](internal_system/internal_system.ListFunctions.md).

\[SSP 2.9.40\] Unlike the others, `dsaudio` does not replace DLL loading with built-in functionality. It is available only when called from Direct SSTP using `Module: dsaudio` (if the ghost has `dsaudio.dll`, the actual DLL is loaded).

- Direct SSTP has no `load` / `unload`, so modules that maintain state per ghost (`mciaudio` / `httpc` / `string` / `hanayu` / `dsaudio` / `freeze` / `bln`) are initialized on the ghost's first call and discarded when the ghost exits, including when SHIORI is reloaded. They do not share state with modules loaded as DLLs.
- For calls without a ghost, operations that depend on a ghost (fetching, saving, and `bg` in `httpc`; `show` in `hanayu`; `load` / `play` / `loop` / `stop` in `mciaudio`; `load` / `play` in `dsaudio`; and display in `bln`) return 400 (`ghost required`).
- `houchi` takes effect when loaded, so calling it from Direct SSTP does nothing.
- Direct SSTP requests are processed on SSP's main thread, so use `bg` for `httpc` fetching (otherwise, SSP's screen will freeze during the fetch).

## osuwari \[SSP 2.9.33\]

A compatibility implementation of ukiya's `Osuwari.dll`. It makes a ghost's window track the rectangle of the foreground window, a specified window, or the screen (it uses the same processing as [`\![set,alignmenttodesktop,osuwari,…]`](../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md), where the options are also explained). Arguments are positional, as in the original.

- `START`: Starting with `Argument1`, in order: HWND of the window to control / tracking target (`ACTIVE` `FIX` `@タイトル` `#ハンドル`) / origin (`TL` `TR` `BL` `BR`) / x offset / y offset / update interval (milliseconds; 0 means 100) / (optional) options (`XMOVE` `YMOVE` `NOCLIP` `BACK`, space-separated; `BACK` places the window immediately behind the target window and is not available in the original) / (optional) fallback when the window cannot sit (`DESKTOP` or `WORKAREA`, and `CENTER` `LEFT` `RIGHT` `TOP` `BOTTOM`, space-separated) / (optional) clipping margin (`左_上_右_下`).
  - If the seventh and subsequent arguments are omitted, their values are inherited from the previous `START`, as in the original. In contrast, `\![set,alignmenttodesktop,osuwari,…]` resets omitted options to their defaults each time.
  - The HWND of the window to control must be **a character window belonging to that ghost**, as reported by the `OnHWND` event (`hwnd`). Other windows are not moved (500 is returned if the window is not found).
- `STOP`: Stops the sitting behavior set by SAORI and restores the ghost and shell's default alignment (`descript.txt`). If the default in `descript.txt` is osuwari, it sits in osuwari mode again. This does not stop behavior set by `\![set,alignmenttodesktop,osuwari,…]`. The behavior also stops when the SAORI is unloaded, including when SHIORI is reloaded.
- Returns 204 on success, 400 if arguments are missing or cannot be parsed, and 500 (`source window is not exist`) if the HWND of the window to control is not found.
- The differences from the original are as follows.
  - Window rectangles are measured using their visible borders.
  - The reference screen is the monitor containing the target window (clipping is determined using the combined area of all monitors).
  - The original's bug where `side` is always `TOP` when `DESKTOP` is specified does not occur.
  - It does not sit on minimized or hidden windows.
  - There is no need to write `seriko.alignmenttodesktop,free` in the shell's `descript.txt`.
- Renamed DLLs (such as `osuwari0.dll`) are not covered by compatibility substitution. The actual DLL is loaded.

## freeze \[SSP 2.9.53\]

A compatibility implementation of `freeze.dll`. The `OnApplicationFreeze` event occurs when another application stops responding. It takes effect simply by loading it and has no arguments.<br />
In Direct SSTP, calling `Module: freeze` once with `EXECUTE` starts it, and it stops when the ghost exits or SHIORI is reloaded.

- `OnApplicationFreeze`: Another application has stopped responding.<br />Reference0: Title of the unresponsive window<br />Reference1: Window HWND (decimal)<br />Reference2: Process ID (decimal)

The differences from the original are as follows.

- The original searches for SSP's window among the windows of the thread that loaded it, so the event does not occur unless SHIORI runs on SSP's main thread. The built-in functionality has no such limitation.
- Unresponsiveness is determined according to Windows' criteria (approximately 5 seconds). The original uses approximately 1 second.
- The event occurs once per process. If the process becomes responsive and then stops responding again, the event occurs again. The original fires only once per window and does not fire a second time.
- It waits while a talk is playing, for example, and fires the event when it ends if the application is still unresponsive.
- The original does not return if `freeze` is passed in `Argument0`, but the built-in functionality does nothing and returns 200.

## bln (easyballoon) \[SSP 2.9.53\]

Compatible with easyballoon's `bln.dll` (1.0 fix1). It displays small balloons containing images and text, separate from the ghost's balloon. Balloon types are defined in `bln.txt`.

### Arguments

- `Argument0`: The name of a balloon defined in `bln.txt`. If `clear`, removes all displayed balloons (except those with `life,orusuban`).
- `Argument1`: The script to display. If omitted or empty, removes the balloon whose `Argument0` and `Argument4` match. If `noscript`, displays only the image.
- `Argument2`: (Optional) x offset. Added to `offset.x`.
- `Argument3`: (Optional) y offset. Added to `offset.y`.
- `Argument4`: (Optional) Identification ID. Specify this when displaying multiple balloons with the same name simultaneously. If a balloon with the same name and ID is already displayed, it is removed and displayed again.
- `Argument5`: (Optional) Action when a balloon with the same name and ID is already displayed. `1` replaces the script without removing the balloon, and `2` appends to the end of the script without removing it. If omitted, the balloon is displayed again.

The result is 204 on success, or 400 if the name is not in `bln.txt` or `Argument0` is missing. Up to 64 balloons can be displayed simultaneously.

### Script

One character is displayed every 50 milliseconds. Only the following tags are supported; other tags are displayed as literal text.

- `\n`: Insert a line break.
- `\w数字`: Wait for the specified digit × 50 milliseconds. The digit is one digit long (defaults to 1).
- `\_q`: Display everything up to the next `\_q` (or the end if absent) at once. Only `\n` works within this range; the other tags in this list are ignored.
- `\b数字`: Erase the specified number of preceding characters. The digit is one digit long (defaults to 1).
- `\c`: Erase all displayed characters.
- `\l`: Return to the beginning of the script and repeat. Displayed characters are not erased, so add `\c` at the beginning if needed.

### bln.txt

Place it in the same folder as the DLL. When calling via Direct SSTP, place it in the ghost's `master` folder. The character encoding is Shift_JIS or UTF-8.

The lines from a `[名前]` line up to the next `[名前]` line define one balloon type. Write one `キー,値` entry per line. A `//` at the beginning of a line or after whitespace starts a comment that extends to the end of the line. Lengths are measured in dots at the image's original scale.

| Key | Value | Default |
|---|---|---|
| `position` | Display location (see table below) | `sakura` |
| `skin` | Image file name. Relative paths are based on the folder containing `bln.txt` | None (the balloon is not displayed without an image) |
| `skin.left` `skin.right` | Images used when displayed to the left or right of the character. If only one is specified, it is also used for the other side. If `position` is neither `sakura` nor `kero`, `skin.left` is used | The `skin` image |
| `offset.x` `offset.y` | Position offset. For `sakura` and `kero`, a positive `offset.x` points away from the character | 0 |
| `offset.random` | Maximum random position offset. The position shifts by up to this value toward the upper left (for `sakura` and `kero`, the horizontal direction is toward the character) | 0 |
| `disparea.left` `disparea.top` `disparea.right` `disparea.bottom` | Text display area, in coordinates relative to the upper-left corner of the image | Image edges |
| `life` | Time from completion of text display until removal (milliseconds). `auto` is 16000; `infinitely` and 0 disable automatic removal. See below for `orusuban` | `auto` |
| `nooverlap` | If 1, the balloon disappears when the ghost's next talk begins | 0 |
| `startdelay` | Time from image display until text display begins (milliseconds) | 0 |
| `font.face` | Font name | `ＭＳ ゴシック` |
| `font.size` | Text size | 12 |
| `font.color` | Text color. `#RRGGBB` | `#000000` |
| `font.bold` | If 1, use bold text | 0 |
| `clickerase` | If 1, clicking removes the balloon | 1 |
| `dragmove.horizontal` `dragmove.vertical` | If 1, the balloon can be dragged horizontally or vertically. Works only when `clickerase` is 0 | 0 |
| `slide.vx` `slide.vy` | Distance moved every 50 milliseconds. For `sakura` and `kero`, a positive `slide.vx` points away from the character | 0 |
| `slide.autostop` | Time until `slide` movement stops (milliseconds). 0 means it does not stop | 0 |
| `action.method` | Oscillation method. Either `sinwave` (smooth back-and-forth motion) or `vibrate` (irregular vibration) | None (no oscillation) |
| `action.reference0`–`action.reference3` | `action.method` settings (see table below) | 0 |

The values of `position` are as follows.

| Value | Location |
|---|---|
| `sakura` `kero` | Beside the `\0` / `\1` character. On the left if the character is in the right half of the screen, or on the right if in the left half |
| `sakurab` `kerob` | Upper-left corner of the `\0` / `\1` balloon |
| `lefttop` `centertop` `righttop` | Left, center, or right of the top edge of the screen |
| `leftcenter` `center` `rightcenter` | Left, center, or right at the vertical center of the screen |
| `leftbottom` `centerbottom` `rightbottom` | Left, center, or right of the bottom edge of the screen |

The meanings of `action.reference0`–`action.reference3` are as follows.

| Key | `sinwave` | `vibrate` |
|---|---|---|
| `action.reference0` | Direction. 0 is horizontal; any other value is vertical | Horizontal oscillation amplitude |
| `action.reference1` | Oscillation amplitude | Vertical oscillation amplitude |
| `action.reference2` | Time for one cycle (milliseconds). 0 disables oscillation | Oscillation interval (milliseconds) |
| `action.reference3` | Oscillation duration (milliseconds). 0 means it does not stop | Oscillation duration (milliseconds). 0 means it does not stop |

`life,orusuban` is for a balloon displayed only during a ghost switch. It appears when the switch begins and disappears when it ends. It does not appear if the switch does not begin within 30 seconds of calling SAORI. `sakura` `kero` `sakurab` `kerob` cannot be used for `position`.

```
[news]
position,sakura
skin,news.png
disparea.left,10
disparea.top,8
disparea.right,150
disparea.bottom,60
offset.y,40
font.color,#404040
life,5000 // 5秒で消える
```

### Events

The following events are sent to the ghost that called the SAORI. They do not occur for `life,orusuban` balloons.

- `OnEBMouseClick`: The balloon was clicked.<br />Reference0: Balloon name<br />Reference1: x coordinate<br />Reference2: y coordinate<br />Reference3: Identification ID<br />Reference4: 0 for left click, 1 for right click
- `OnEBMouseDoubleClick`: The balloon was double-clicked. Occurs on the second click instead of `OnEBMouseClick`.<br />Reference0–3: Same as `OnEBMouseClick`
- `OnEBMouseMove`: The mouse moved over the balloon. Occurs at most once every approximately 0.5 seconds.<br />Reference0–3: Same as `OnEBMouseClick`

Coordinates are in pixels at the original scale, with the origin at the upper-left corner of the image.

### Differences from the original

- The original looks for the SSP window by title, so balloons do not appear beside characters in windowed mode or in non-Japanese environments. The built-in functionality displays them.
- The size and position offsets vary with the shell and balloon scaling factors.
- Balloons appear immediately in front of the ghost window rather than always on top.
- Semi-transparent images remain semi-transparent. For opaque images, the upper-left color becomes transparent, as in the original.
- `sakurab` and `kerob`, which did not appear in SSP with the original, are also displayed.
- `bln.txt` is reloaded each time a balloon is displayed. The original reads it only once at load time.

## dsaudio \[SSP 2.9.40\]

Compatible with miyama's `dsaudio.dll` (1.5.1). It plays sound using the same playback mechanism as a ghost's `\![sound]`. The arguments are positional, as in the original: pass the command name in `Argument0` and the value in `Argument1`.

- `hwnd`: Accepted but otherwise ignored. Events are sent to that ghost.
- `load`: Loads the file in `Argument1`. `Result` is `S_OK` if the file exists, or `E_FAIL` if it does not (it does not check whether the file can be played). `Value0` returns the track name, `Value1` the artist name, and `Value2` the album name (read from tags such as ID3, ASF, and Vorbis comment; fields without tags are empty). For Direct SSTP, relative paths are resolved against the ghost's `master` folder (the original uses the DLL's location). The currently playing track is not stopped.
- `play`: Plays the track loaded with `load`. Calling `play` on a playing track does nothing. Calling `play` on a paused track resumes it from the paused position. Returns 204 if no track has been loaded with `load`.
- `pause`: Fades out and pauses the loaded track.
- `stop`: Fades out and stops the loaded track, then returns it to the beginning. `OnDSAPlayFinish` does not occur when the track is stopped.
- `loop`: Specify `enable` / `disable` in `Argument1` (default: `disable`). When enabled, playback returns to the beginning and continues at the end of the track.
- `volume`: Specify 0–10000 in `Argument1` (default: 10000). If `Argument1` is omitted, the current value is returned in `Result`. The volume follows the same curve as the original (approximately -29dB at 5000).
- `mvolume`: The original controls the Windows master volume, but SSP does not change OS settings, so it only stores and returns the value (the volume does not change).
- `seek`: Specify 0 (beginning) to 10000 (end) in `Argument1` to change the playback position of the current track.
- `xfade`: Specify `slow` / `normal` / `fast` in `Argument1` to set the crossfade speed when switching tracks. If omitted, the speed is set slightly faster than `fast` (the original readme says "the default is `normal`", but the actual default in the original is also as shown in the "Default" row of the table below).
- `sing` / `singoffset` / `singghost` / `singghost_all` / `ghostlist`: Commands related to lyrics. Not implemented. Return 204.

### Crossfade (`xfade`)

Crossfade is **not for looping**. When `play` is issued while another track is playing, the current track fades out while the new track fades in.

| Situation | New track | Currently playing track |
|---|---|---|
| `play` (another track is playing) | Fade in at the `xfade` speed | Fade out at the `xfade` speed, then stop when silent (return to the beginning) |
| `play` (no track is playing; also applies when resuming from pause) | Fade in over approximately 0.1 seconds | - |
| `pause` / `stop` | - | Fade out within approximately 0.7 seconds, then pause / stop when silent |
| Returning to the beginning on a loop | Fade in over approximately 0.1 seconds (no crossfade) | - |

The new track starts fading in from half volume. The times controlled by `xfade` are as follows.

| Setting | Time until the current track fades out | Time until the new track reaches full volume |
|---|---|---|
| `slow` | Approximately 13 seconds | Approximately 7 seconds |
| `normal` | Approximately 5 seconds | Approximately 2.5 seconds |
| `fast` | Approximately 3 seconds | Approximately 1.4 seconds |
| Default | Approximately 2 seconds | Approximately 1 second |

- Times are approximate values at maximum volume. They are shorter when fading out from a lower volume.
- The `xfade` setting takes effect on the next `play`.
- `load` does not stop the playing track. Tracks are switched by `play`.

### Events

The following events are sent to the ghost that called the SAORI.

- `OnDSAPlayFinish`: The track played to the end (when `loop` is disabled). Does not occur when stopped with `stop`.<br />Reference0: The file name specified with `load` (as specified; relative paths remain relative)
- `OnDSAPlayLoop`: Playback returned to the beginning of the track on a loop.<br />Reference0: The file name specified with `load`

### Differences from the original

- In Direct SSTP, relative paths are resolved from the ghost's `master` folder rather than the DLL's location.
- For unknown commands, the original returns 200, while SSP returns 400.
- Commands related to lyrics are not implemented. `mvolume` only stores the value.
- Tracks are identified by file path, so calling `load` and then `play` on the same file as the currently playing track does nothing while it is playing.
