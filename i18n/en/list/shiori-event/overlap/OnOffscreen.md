# OnOffscreen

**カテゴリ:** offscreen and overlap events

Occurs when a character's surface window extends partially or fully outside the monitor's work area.<br />
Changes in the offscreen state are reported as they occur, so it is also possible to detect when a character is no longer offscreen.

- **Reference0**: ID \[`\1`\] ID \[`\1`\] ID ...<br />
  \[`\1`\] is the byte value 1.<br />
  Example: 1 \[`\1`\] 2 indicates that windows 1 and 2 are offscreen.
- **Reference1**: The state before the change, in the same format as Reference0 (the Reference0 value from the previous event).
- **Reference2**: IDs of characters moving with `\![move]` or `\![moveasync]` that appear in Reference0 or Reference1 (separated by \[`\1`\] if there are multiple). Empty for changes that do not involve a moving character, including a partner linked by `\![set,sticky-window]` (such as dragging, `\![set,position]`, or a surface change).\[2.9.45\]
- **Reference3**: The `--event=` ID of this ghost's movement for each character in Reference2, in the same order as Reference2. Movements without an ID have empty elements. Use this to determine which movement to stop with `\![moveasync,cancel]`.\[2.9.45\]

While `\![move]` or `\![moveasync]` is in progress, detection is performed approximately every 100 milliseconds (approximately every 2 seconds when not moving). Overlap and offscreen states can be detected during movement, and movement can be stopped with `\![moveasync,cancel]` in the response script.\[2.9.45\]<br />
This event does not occur when disabled by user settings (ghost.nomikire and ghost.nokasanari). However, adding `--option=force-overlap-events` to `\![move]` or `\![moveasync]` enables it for the moving ghost only, while that movement is in progress. Automatic playback and properties for `#kasanari` and `#mikire` follow the settings.\[2.9.45\]

**対応:** SSP / Ninix
