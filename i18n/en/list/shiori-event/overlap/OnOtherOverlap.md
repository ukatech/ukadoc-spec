# OnOtherOverlap

**カテゴリ:** Clipping and overlap events

Occurs when the windows of any running characters (surfaces), including those of other ghosts, overlap. This is the global version of OnOverlap.<br />
The event is sent whenever the overlap state changes, so it can also be used to detect when windows stop overlapping.<br />
Note that information about the ghost itself is also included.

- **Reference0**: Sakura name/ID-Sakura name/ID \[`\1`\] Sakura name/ID-Sakura name/ID \[`\1`\] Sakura name/ID-Sakura name/ID ...<br />
  \[`\1`\] is byte value 1<br />
  Example: Emily/0-マリ/1 \[`\1`\] マリ/0-所長たん/1
- **Reference1**: The state before the change, in the same format as Reference0 (that is, Reference0 from the previous occurrence of the event).
- **Reference2**: Characters moving via `\![move]` or `\![moveasync]` that appear in Reference0 or Reference1 (Sakura name/ID; multiple entries are separated by \[`\1`\]; includes movement by other ghosts). Empty for changes that do not involve moving characters. \[2.9.45\]
- **Reference3**: For each character in Reference2 that is being moved by the receiving ghost itself, the ID specified by `--event=` for that movement (in the same order as Reference2; empty elements for other ghosts' characters or movements without an ID). \[2.9.45\]

While `\![move]` or `\![moveasync]` is active, overlap is checked approximately every 100 milliseconds (approximately every 2 seconds otherwise). Overlap or clipping can be detected during movement, and the movement can be stopped with `\![moveasync,cancel]` in the response script. \[2.9.45\]<br />
The event does not occur when disabled by user settings (ghost.nomikire or ghost.nokasanari), but adding `--option=force-overlap-events` to `\![move]` or `\![moveasync]` causes it to occur only for the ghost performing the movement and only while that movement is active (automatic playback and properties for `#kasanari` and `#mikire` still follow the settings). \[2.9.45\]

**対応:** SSP / Ninix
