# `\![execute,dumpsurface,ディレクトリ,スコープID,サーフェスリスト,prefix,イベントID,ゼロ位置切り出し,アニメーションID]`

**カテゴリ:** Uncategorized command

Outputs composited surface images to the specified directory.<br />
If no event ID is specified, script execution stops until processing is complete.<br />
Scope ID: Specify the same ID used with the `\s` tag. This determines scope-dependent processing, such as the dressup state.<br />
Surface list: Specify the same format as [surface ID specification](../../../descript/shell-surfaces/surface-brace/caption_surfacebraceid.md), or one of the following.<br />
\_\_system_surface_all\_\_ : Output all surfaces valid for the shell.<br />
\_\_system_surface_defined\_\_ : Output only all surfaces defined in surfaces.txt.<br />
Note: To specify a comma within a Sakura Script bracket parameter, enclose it in " ".<br />
prefix: (Optional) A string to prepend to output file names. Defaults to surface.<br />
Event ID: (Optional) If specified, output continues while the rest of the Sakura Script executes, and the specified event is raised when output is complete. Reference0 contains the number of files successfully output.<br />
Crop from zero position: (Optional) Defaults to 0. If set to 1, dumps always start at 0,0, ignoring negative coordinates regardless of animation definitions.<br />
Animation ID: (Optional) If specified, after outputting each surface's normal image (prefix+surface number.png), plays the animation as with `\i[ID]` and outputs an image each time the pattern advances, using sequential four-digit numbers starting at 0, beginning with prefix+surface number\_0000.png. Only one ID can be specified. For details, see the --dump-animation startup option. The event's Reference0 contains the file count, including sequentially numbered images. \[2.9.05\]<br />
For security reasons, output is restricted to folders managed by SSP (locations specified in the "Folders" settings, such as the ghost and balloon folders) and their subfolders.<br />
This restriction may be tightened as needed, so it is safest to restrict output to the folder containing the ghost's own data and its subfolders.<br />
If the output destination is outside the permitted range, nothing is output and an entry is recorded in the error log.

\[2.9.08\] The following format can also be used. Arguments beginning with -- can appear in any order and can be mixed with the positional arguments above (arguments not beginning with -- are interpreted in order as directory, scope ID, surface list, prefix, event ID, crop from zero position, and animation ID).<br />
All arguments except the directory and surface list can be omitted. The scope ID defaults to 0. If the surface list is omitted, nothing is output.

- **--dir=directory**: The output directory.
- **--scope=scope ID**: The scope ID. Defaults to 0.
- **--surface=surface list**: The surface list. Cannot be omitted. If it contains a comma, enclose the entire argument in double quotes, as in "--surface=0,10".
- **--prefix=prefix**: A string to prepend to output file names. Defaults to surface.
- **--event=event ID**: The event ID. --async= has the same effect. If omitted, script execution stops until processing is complete.
- **--fromzero=boolean**: Crop from zero position. Defaults to 0.
- **--animation=animation ID**: The animation ID. Defaults to none.

**対応:** SSP \[2.5.98\]

## 記述例

```sakurascript
\0のサーフェス0～9をdumpフォルダに出力する。\![execute,dumpsurface,--dir=dump,--scope=0,"--surface=0-9"]
```
