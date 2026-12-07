# OnOtherOffscreen

**カテゴリ:** offscreen and overlap events

Occurs when a character's surface window, including those of other ghosts, extends partially or fully outside the monitor's work area. This is the global version of OnOffscreen.<br />
Changes in the offscreen state are reported as they occur, so it is also possible to detect when a character is no longer offscreen.<br />
Note that information about this ghost is also reported.

- **Reference0**: Sakura name/ID \[`\1`\] Sakura name/ID \[`\1`\] Sakura name/ID ...<br />
  \[`\1`\] is the byte value 1.<br />
  Example: Emily/1 \[`\1`\] 所長たん/0
- **Reference1**: The state before the change, in the same format as Reference0 (the Reference0 value from the previous event).
- **Reference2**: Characters moving with `\![move]` or `\![moveasync]` that appear in Reference0 or Reference1, as Sakura name/ID pairs (separated by \[`\1`\] if there are multiple; includes movements by other ghosts). Empty for changes that do not involve a moving character.\[2.9.45\]
- **Reference3**: For each character in Reference2, the `--event=` ID of its movement if it is being moved by the receiving ghost, in the same order as Reference2. Characters belonging to other ghosts and movements without an ID have empty elements.\[2.9.45\]

While `\![move]` or `\![moveasync]` is in progress, detection is performed approximately every 100 milliseconds (approximately every 2 seconds when not moving). Overlap and offscreen states can be detected during movement, and movement can be stopped with `\![moveasync,cancel]` in the response script.\[2.9.45\]<br />
This event does not occur when disabled by user settings (ghost.nomikire and ghost.nokasanari). However, adding `--option=force-overlap-events` to `\![move]` or `\![moveasync]` enables it for the moving ghost only, while that movement is in progress. Automatic playback and properties for `#kasanari` and `#mikire` follow the settings.\[2.9.45\]

**対応:** SSP / Ninix
