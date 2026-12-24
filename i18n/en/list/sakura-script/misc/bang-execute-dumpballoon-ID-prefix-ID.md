# `\![execute,dumpballoon,ディレクトリ,スコープID,prefix,イベントID]`

**カテゴリ:** Uncategorized command

Outputs the current rendered contents of the specified scope's balloon as an image in the specified directory.<br />
Unlike a surface, the balloon cannot be redrawn with a specified state; its currently drawn contents are output as is. The image is at its original scale, before scaling and transparency (including fades) are applied.<br />
Even if the balloon is hidden, its contents are output if they remain rendered.<br />
The output file name is prefix+scope ID+.png (for example, balloon0.png).<br />
Scope ID: Specify the same ID used with the `\s` tag.<br />
prefix: (Optional) A string to prepend to the output file name. Defaults to balloon.<br />
Event ID: (Optional) Triggers the specified event when output is complete. Reference0 contains the number of files successfully output (0 or 1).<br />
The output location restrictions are the same as for `\![execute,dumpsurface]`. If the location is outside the permitted range, nothing is output and an error is logged.

\[2.9.08\] The following format can also be used. Arguments starting with -- can appear in any order and can be mixed with the positional arguments above (arguments not starting with -- are treated as directory, scope ID, prefix, and event ID, in the order they appear).<br />
All arguments except the directory can be omitted; the scope ID defaults to 0.

- **--dir=directory**: Output directory.
- **--scope=scope ID**: Scope ID. Defaults to 0.
- **--prefix=prefix**: String to prepend to the output file name. Defaults to balloon.
- **--event=event ID**: Event ID. --async= is equivalent. If omitted, no event occurs.
- **--hide=item**: Outputs a redrawn image without the specified items. If omitted, the displayed contents are output as is. This does not affect the displayed balloon. To specify multiple items, separate them with commas and enclose the entire argument in double quotes, as in "--hide=balloonmarker,balloonnum".<br />
  balloonmarker: SSTP marker (the display set by `\![set,balloonmarker]` and the sender display for scripts received via SSTP)<br />
  balloonnum: The display set by `\![set,balloonnum]`<br />
  When this option is specified, the output is redrawn from the current state rather than taken from the current rendered contents (even during `\![lock,balloonrepaint]`).

**対応:** SSP 2.9.02

## 記述例

```sakurascript
SSTPマーカーとballoonnumを除いて、\0のバルーンをdumpフォルダに出力する。\![execute,dumpballoon,--dir=dump,--scope=0,"--hide=balloonmarker,balloonnum"]
```
