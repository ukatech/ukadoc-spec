# OnOverlap

**カテゴリ:** Clipping and overlap events

Occurs when character (surface) windows overlap.<br />
The event is sent whenever the overlap state changes, so it can also be used to detect when windows stop overlapping.

- **Reference0**: ID-ID \[`\1`\] ID-ID \[`\1`\] ID-ID ...<br />
  \[`\1`\] is byte value 1<br />
  Example: 0-1 \[`\1`\] 0-2 indicates that windows 0 and 1 overlap, and windows 0 and 2 overlap.
- **Reference1**: The state before the change, in the same format as Reference0 (that is, Reference0 from the previous occurrence of the event).
- **Reference2**: IDs of characters moving via `\![move]` or `\![moveasync]` that appear in Reference0 or Reference1 (multiple entries are separated by \[`\1`\]). Empty for changes that do not involve moving characters (including partners linked by `\![set,sticky-window]`), such as dragging, `\![set,position]`, or surface changes. \[2.9.45\]
- **Reference3**: For each character in Reference2, the ID specified by `--event=` for the movement performed by this ghost (in the same order as Reference2; empty elements for movements without an ID). Use this to determine which movement to stop with `\![moveasync,cancel]`. \[2.9.45\]

While `\![move]` or `\![moveasync]` is active, overlap is checked approximately every 100 milliseconds (approximately every 2 seconds otherwise). Overlap or clipping can be detected during movement, and the movement can be stopped with `\![moveasync,cancel]` in the response script. \[2.9.45\]<br />
The event does not occur when disabled by user settings (ghost.nomikire or ghost.nokasanari), but adding `--option=force-overlap-events` to `\![move]` or `\![moveasync]` causes it to occur only for the ghost performing the movement and only while that movement is active (automatic playback and properties for `#kasanari` and `#mikire` still follow the settings). \[2.9.45\]

**対応:** SSP / Ninix
