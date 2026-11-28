# Compatibility modules

SSP has built-in compatibility functions for the following commonly used SAORI DLLs. When a ghost loads one of these DLLs, SSP substitutes its built-in function without reading the DLL (based on the file name).<br />
\[SSP 2.9.13\] These can also be called from Direct SSTP using the DLL name without `.dll` (such as `Module: string`). The arguments and return values remain the same as in the original SAORI.

`houchi` `clipcopy` `textcopy` `saori_ip` `saori_cpuid` `mciaudio` `cpuusage` `httpc` `string` `hanayu` `osuwari` (`osuwari` is available in \[SSP 2.9.33\])

\[SSP 2.9.40\] Unlike the others, `dsaudio` does not replace DLL loading with a built-in function. It is available only when called from Direct SSTP as `Module: dsaudio` (if the ghost has `dsaudio.dll`, the actual DLL is loaded).

- Direct SSTP has no `load` / `unload`, so modules that maintain per-ghost state (`mciaudio` / `httpc` / `string` / `hanayu` / `dsaudio`) are initialized on the ghost's first call and discarded when the ghost exits (including when SHIORI is reloaded). They do not share state with instances loaded as DLLs.
- For calls without a ghost, operations that depend on a ghost (`httpc` retrieval, saving, and `bg`; `hanayu` `show`; `mciaudio` `load` / `play` / `loop` / `stop`; and `dsaudio` `load` / `play`) return 400 (`ghost required`).
- Since `houchi` operates when loaded, calling it from Direct SSTP does nothing.
- Direct SSTP requests are processed on SSP's main thread, so use `bg` when retrieving with `httpc` (otherwise, the SSP UI freezes during retrieval).

## osuwari \[SSP 2.9.33\]

Compatible with ukiya's `Osuwari.dll`. It makes the ghost's window follow the foreground window, a specified window, or the screen rectangle (the same operation as [``\![set,alignmenttodesktop,osuwari,…]``](../../list/sakura-script/surface/bang-set-alignmenttodesktop.note.md), where the options are also explained). The positional arguments are the same as in the original.

- `START`: Starting with `Argument1`, the arguments are the HWND to control / target to follow (`ACTIVE` `FIX` `@タイトル` `#ハンドル`) / origin (`TL` `TR` `BL` `BR`) / x offset / y offset / update interval (milliseconds; 0 means 100) / (optional) options (`XMOVE` `YMOVE` `NOCLIP` `BACK`, separated by spaces; `BACK` places the window immediately behind the target window and is not in the original) / (optional) fallback when the window cannot sit (`DESKTOP` `WORKAREA` and `CENTER` `LEFT` `RIGHT` `TOP` `BOTTOM`, separated by spaces) / (optional) clipping margin (`左_上_右_下`).
  - If the seventh and subsequent arguments are omitted, their values are inherited from the previous `START`, as in the original. With `\![set,alignmenttodesktop,osuwari,…]`, omitted options use their defaults each time instead.
  - The HWND to control can only be **a character window belonging to that ghost**, as reported by the `OnHWND` event (`hwnd`). Other windows are not moved (returns 500 if not found).
- `STOP`: Stops the sitting alignment set by the SAORI and restores the ghost or shell default alignment (`descript.txt`). If the `descript.txt` default is osuwari, it sits using osuwari again. It does not stop alignment set by `\![set,alignmenttodesktop,osuwari,…]`. It also stops when the SAORI is unloaded (including when SHIORI is reloaded).
- Returns 204 on success, 400 if arguments are missing or cannot be parsed, and 500 (`source window is not exist`) if the HWND to control is not found.
- The differences from the original are as follows.
  - Window rectangles are measured using their visible frames.
  - The reference screen is the monitor containing the target window (clipping is determined using the combined area of all monitors).
  - The original's bug where `side` is always `TOP` when `DESKTOP` is specified does not occur.
  - It does not sit on minimized or hidden windows.
  - There is no need to write `seriko.alignmenttodesktop,free` in the shell's `descript.txt`.
- Renamed DLLs (such as `osuwari0.dll`) are not covered by compatibility support. The actual DLL is loaded.

## dsaudio \[SSP 2.9.40\]

Compatible with miyama's `dsaudio.dll` (1.5.1). It plays audio using the same playback mechanism as the ghost's `\![sound]`. The positional arguments are the same as in the original: pass the command name in `Argument0` and the value in `Argument1`.

- `hwnd`: Accepted but otherwise ignored. Events are delivered to the ghost.
- `load`: Loads the file in `Argument1`. `Result` is `S_OK` if the file exists, or `E_FAIL` otherwise (it does not check whether the file can be played). The track title is returned in `Value0`, the artist name in `Value1`, and the album name in `Value2` (read from tags such as ID3, ASF, and Vorbis comments; fields without tags are empty). For Direct SSTP, relative paths are resolved against the ghost's `master` folder (the original uses the DLL's location). The currently playing track is not stopped.
- `play`: Plays the track loaded by `load`. Calling `play` on a track that is already playing does nothing. Calling `play` on a paused track resumes it from the paused position. Returns 204 if no track has been loaded with `load`.
- `pause`: Fades out and then pauses the loaded track.
- `stop`: Fades out and then stops the loaded track, returning it to the beginning. `OnDSAPlayFinish` does not occur when the track is stopped.
- `loop`: Specify `enable` / `disable` in `Argument1` (default: `disable`). When enabled, playback returns to the beginning at the end of the track and continues.
- `volume`: Specify 0–10000 in `Argument1` (default: 10000). If `Argument1` is omitted, the current value is returned in `Result`. Volume follows the same curve as the original (approximately -29dB at 5000).
- `mvolume`: The original controls the Windows master volume, but SSP does not change OS settings, so it only remembers and returns the value (the volume does not change).
- `seek`: Specify 0 (beginning)–10000 (end) in `Argument1` to change the playback position of the current track.
- `xfade`: Specify the crossfade speed when switching tracks in `Argument1` as `slow` / `normal` / `fast`. If unspecified, the speed is slightly faster than `fast` (the original readme says "default is `normal`", but the original's actual default is also as shown in the "Default" row of the table below).
- `sing` / `singoffset` / `singghost` / `singghost_all` / `ghostlist`: Commands related to lyrics. They are not implemented and return 204.

### Crossfade (`xfade`)

Crossfading is **not used for looping**. When `play` is issued while another track is playing, the old track fades out while the new track fades in.

| Situation | New track | Previous track |
|---|---|---|
| `play` (another track is playing) | Fades in at the `xfade` speed | Fades out at the `xfade` speed, then stops (returns to the beginning) |
| `play` (no track is playing; also applies when resuming from pause) | Fades in over approximately 0.1 seconds | - |
| `pause` / `stop` | - | Fades out within approximately 0.7 seconds, then pauses / stops |
| Returning to the beginning on a loop | Fades in over approximately 0.1 seconds (no crossfade) | - |

The new track starts fading in from half volume. The times controlled by `xfade` are as follows.

| Setting | Until the previous track fades out | Until the new track reaches full volume |
|---|---|---|
| `slow` | Approximately 13 seconds | Approximately 7 seconds |
| `normal` | Approximately 5 seconds | Approximately 2.5 seconds |
| `fast` | Approximately 3 seconds | Approximately 1.4 seconds |
| Default | Approximately 2 seconds | Approximately 1 second |

- These times are approximate for maximum volume. Fading out from a lower volume takes proportionally less time.
- An `xfade` setting takes effect on the next `play`.
- `load` does not stop the currently playing track. Tracks are switched by `play`.

### Events

The following events are delivered to the ghost that called the SAORI.

- `OnDSAPlayFinish`: The track played to the end (when `loop` is disabled). This does not occur when stopped by `stop`.<br />Reference0: The file name specified by `load` (as specified; relative paths remain relative)
- `OnDSAPlayLoop`: Playback returned to the beginning of the track on a loop.<br />Reference0: The file name specified by `load`

### Differences from the original

- For Direct SSTP, relative paths are resolved against the ghost's `master` folder rather than the DLL's location.
- The original returns 200 for unknown commands, while SSP returns 400.
- Lyrics-related commands are not implemented. `mvolume` only remembers the value.
- Tracks are identified by file path, so if the same file as the currently playing track is loaded with `load` and then played with `play`, nothing happens while it is playing.
