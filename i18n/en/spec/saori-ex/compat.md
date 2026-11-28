# Compatibility modules

SSP has built-in compatibility functions for the following commonly used SAORI DLLs. When a ghost loads one of these DLLs, SSP substitutes the built-in function instead of loading the DLL (identified by file name).<br />
\[SSP 2.9.13\] These can also be called from Direct SSTP using the DLL name without `.dll` (for example, `Module: string`). Arguments and return values are the same as in the original SAORI.

`houchi` `clipcopy` `textcopy` `saori_ip` `saori_cpuid` `mciaudio` `cpuusage` `httpc` `string` `hanayu` `osuwari` (`osuwari` is available since \[SSP 2.9.33\])

\[SSP 2.9.40\] The names of compatibility modules can be queried from Direct SSTP using [ListModulesCompat](internal_system/internal_system.ListModulesCompat.md) in [internal_system](internal_system/index.md), and command names using [ListFunctions](internal_system/internal_system.ListFunctions.md).

\[SSP 2.9.40\] Unlike the others, `dsaudio` does not replace DLL loading with a built-in function. It is available only when called from Direct SSTP with `Module: dsaudio` (if the ghost has `dsaudio.dll`, the real DLL is loaded).

- Direct SSTP has no `load` / `unload`, so modules that maintain state per ghost (`mciaudio` / `httpc` / `string` / `hanayu` / `dsaudio`) are initialized on the ghost's first call and discarded when the ghost exits (including when SHIORI is reloaded). They do not share state with modules loaded as DLLs.
- In calls without a ghost, operations that depend on a ghost (fetching and saving and `bg` in `httpc`, `show` in `hanayu`, `load` / `play` / `loop` / `stop` in `mciaudio`, and `load` / `play` in `dsaudio`) return 400 (`ghost required`).
- `houchi` operates when loaded, so calling it from Direct SSTP does nothing.
- Direct SSTP requests are processed on SSP's main thread, so use `bg` when fetching with `httpc` (otherwise, the SSP interface freezes during the fetch).

## osuwari \[SSP 2.9.33\]

This is compatible with ukiya's `Osuwari.dll`. It makes a ghost's window follow the rectangle of the foreground window, a specified window, or the screen (the same operation as [`\![set,alignmenttodesktop,osuwari,…]`](../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md), where the options are also described). Arguments are positional, as in the original.

- `START`: Starting with `Argument1`, specify the HWND to control / target to follow (`ACTIVE` `FIX` `@タイトル` `#ハンドル`) / origin (`TL` `TR` `BL` `BR`) / x offset / y offset / update interval (milliseconds; 0 means 100) / (optional) options (`XMOVE` `YMOVE` `NOCLIP` `BACK`, separated by spaces; `BACK` sits immediately behind the target window and is not in the original) / (optional) placement when unable to sit (`DESKTOP` `WORKAREA` and `CENTER` `LEFT` `RIGHT` `TOP` `BOTTOM`, separated by spaces) / (optional) clipping margin (`左_上_右_下`).
  - If the seventh and subsequent arguments are omitted, their values from the previous `START` are retained, as in the original. With `\![set,alignmenttodesktop,osuwari,…]`, omitted options are reset to their defaults each time (not retained).
  - The HWND to control can only be **a character window belonging to that ghost**, as reported by the `OnHWND` event (`hwnd`). Other windows are not moved (500 if not found).
- `STOP`: Stops the sitting behavior configured by SAORI and restores the alignment to the ghost and shell default (`descript.txt`). If the default in `descript.txt` is osuwari, it sits in osuwari mode again. It does not stop behavior configured by `\![set,alignmenttodesktop,osuwari,…]`. It also stops when SAORI is unloaded (including when SHIORI is reloaded).
- Returns 204 on success, 400 if arguments are missing or cannot be parsed, and 500 (`source window is not exist`) if the HWND to control is not found.
- Differences from the original are as follows.
  - Window rectangles are measured using the visible borders.
  - The reference screen is the monitor containing the target window (clipping is determined using the combined area of all monitors).
  - The original's bug where `side` is always `TOP` when `DESKTOP` is specified is not present.
  - It does not sit on minimized or hidden windows.
  - There is no need to write `seriko.alignmenttodesktop,free` in the shell's `descript.txt`.
- Renamed DLLs (such as `osuwari0.dll`) are not covered by compatibility. The real DLL is loaded.

## dsaudio \[SSP 2.9.40\]

This is compatible with miyama's `dsaudio.dll` (1.5.1). It plays sound using the same playback mechanism as a ghost's `\![sound]`. Arguments are positional, as in the original: pass the command name in `Argument0` and the value in `Argument1`.

- `hwnd`: Accepted but otherwise ignored. Events are delivered to the ghost.
- `load`: Loads the file in `Argument1`. `Result` is `S_OK` if the file exists, or `E_FAIL` if it does not (playability is not checked). `Value0` returns the track title, `Value1` the artist name, and `Value2` the album name (read from tags such as ID3, ASF, and Vorbis comment; fields without tags are empty). In Direct SSTP, relative paths are resolved against the ghost's `master` folder (the original uses the DLL's location). The currently playing track is not stopped.
- `play`: Plays the track loaded by `load`. Calling `play` on a playing track does nothing. Calling `play` on a paused track resumes it from the paused position. Returns 204 if no track has been loaded with `load`.
- `pause`: Fades out and then pauses the loaded track.
- `stop`: Fades out and then stops the loaded track, returning it to the beginning. `OnDSAPlayFinish` does not occur when stopped.
- `loop`: Specify `enable` / `disable` in `Argument1` (default is `disable`). When enabled, playback returns to the beginning and continues at the end of the track.
- `volume`: Specify 0–10000 in `Argument1` (default is 10000). If `Argument1` is omitted, the current value is returned in `Result`. Volume is determined using the same curve as the original (approximately -29dB at 5000).
- `mvolume`: The original controls the Windows master volume, but SSP does not change OS settings, so it only stores and returns the value (volume does not change).
- `seek`: Specify 0 (beginning)–10000 (end) in `Argument1` to change the current track's playback position.
- `xfade`: Specify the crossfade speed when switching tracks as `slow` / `normal` / `fast` in `Argument1`. If not specified, the speed is slightly faster than `fast` (the original readme says "the default is `normal`", but the original's actual default is also as shown in the "Default" row of the table below).
- `sing` / `singoffset` / `singghost` / `singghost_all` / `ghostlist`: Commands related to lyrics. Not implemented. Return 204.

### Crossfade (`xfade`)

Crossfading is **not for looping**. When `play` is issued while another track is playing, the current track fades out as the new track fades in.

| Situation | New track | Current track |
|---|---|---|
| `play` (another track is playing) | Fade in at the `xfade` speed | Fade out at the `xfade` speed and stop when silent (return to the beginning) |
| `play` (no track is playing; also applies when resuming from pause) | Fade in over approximately 0.1 seconds | - |
| `pause` / `stop` | - | Fade out within approximately 0.7 seconds, then pause / stop when silent |
| Returning to the beginning on a loop | Fade in over approximately 0.1 seconds (no crossfade) | - |

The new track starts fading in at half volume. The times controlled by `xfade` are as follows.

| Setting | Time until current track fades out | Time until new track fades in fully |
|---|---|---|
| `slow` | Approximately 13 seconds | Approximately 7 seconds |
| `normal` | Approximately 5 seconds | Approximately 2.5 seconds |
| `fast` | Approximately 3 seconds | Approximately 1.4 seconds |
| Default | Approximately 2 seconds | Approximately 1 second |

- Times are approximate and assume maximum volume. Fading out from a lower volume takes proportionally less time.
- The `xfade` setting takes effect on the next `play`.
- `load` does not stop the currently playing track. Tracks are switched by `play`.

### Events

The following events are delivered to the ghost that called SAORI.

- `OnDSAPlayFinish`: The track played to the end (when `loop` is disabled). Does not occur when stopped with `stop`.<br />Reference0: File name specified by `load` (as specified; relative paths remain relative)
- `OnDSAPlayLoop`: Playback returned to the beginning of the track on a loop.<br />Reference0: File name specified by `load`

### Differences from the original

- In Direct SSTP, relative paths are resolved against the ghost's `master` folder rather than the DLL's location.
- For unknown commands, the original returns 200, but SSP returns 400.
- Lyrics-related commands are not implemented. `mvolume` only stores the value.
- Tracks are identified by file path, so calling `load` with the same file as the current track and then calling `play` does nothing if it is still playing.
