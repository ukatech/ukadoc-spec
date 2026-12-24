# `\![set,wallpaper,ファイル名,オプション]`

**カテゴリ:** Event command

Sets the specified file as the wallpaper.<br />
The filename can be an absolute or relative path. Relative paths are searched in order in \[the executing ghost's folder\]/ghost/master, \[the executing ghost's folder\], and the SSP folder.<br />
If the path starts with !, it is treated as relative to the SSP folder; if it starts with \\ or /, it is treated as relative to the root of the drive containing SSP.<br />
If the filename is omitted or empty, the wallpaper setting is cleared, leaving only the background color.<br />
The options are as follows.

- **center**: Center the image (default when omitted).
- **tile**: Tile the image.
- **stretch**: Stretch the image to fill the monitor, ignoring its aspect ratio.
- **stretch-x**: Scale the image to the full width of the monitor while preserving its aspect ratio. Windows 7 or later only.
- **stretch-y**: Scale the image to the full height of the monitor while preserving its aspect ratio. Windows 7 or later only.
- **fit**: Scale the image to fit entirely within the monitor while preserving its aspect ratio. The background color is displayed in any remaining space.
- **fill**: Scale the image to cover the entire monitor while preserving its aspect ratio. Any parts that extend beyond the monitor are not displayed.
- **span**: Stretch the image across all monitors in a multi-monitor environment. Windows 10 or later only.

\[2.8.93\] The following format is also supported. Arguments beginning with -- can appear in any order and can be mixed with the filename and option arguments above (arguments not beginning with -- are treated as the filename and option in the order they appear).

- **--file=ファイル名**: The file to use as wallpaper. Same as the filename above.
- **--position=配置**: The image position. Specify the same values as the options above. Defaults to center if omitted.
- **--color=色指定**: The background color, used for space around the image or as a solid background when no image is specified. Of the formats in [Text color specification](../choice-marker/note-1.md#文字色指定の方法), R,G,B, R%,G%,B%, hexadecimal color codes, and predefined keywords are supported.<br />
  For formats containing commas, such as R,G,B, enclose the entire argument in double quotes, as in "--color=255,128,0".<br />
  If the value cannot be interpreted as a color, this tag does nothing.

\[2.8.93\] The behavior depends on whether a filename and --color are specified, as follows.

- **Filename only**: Set the image as wallpaper. The background color is not changed.
- **Filename and --color**: Set the image as wallpaper and change the background color.
- **--color only**: Use a solid background of the specified color without an image.
- **Neither**: Clear the wallpaper setting, removing the wallpaper and leaving only the background color. The background color is not changed.

\[2.8.93\] In window mode, this changes the background of the window displaying the ghost instead of the OS wallpaper. If all ghosts share one window, the background changes for all ghosts.<br />
The background is treated as a "Background - Image" setting and persists after SSP exits.<br />
The span position is treated the same as fill. If --color is omitted, the background color is the image's dominant color.<br />
If neither a filename nor --color is specified, the background is restored to "Background - Desktop", which reproduces the OS wallpaper.<br />
Changing the wallpaper by dragging and dropping an image file likewise changes the window mode background.

**対応:** SSP / Ninix

## 記述例

```sakurascript
Emily/Phase4.5のサムネイルを壁紙にする。\![set,wallpaper,ghost/emily4/thumbnail.png]
```

```sakurascript
画像全体が収まるように表示し、余白を紺色にする。\![set,wallpaper,--file=ghost/emily4/thumbnail.png,--position=fit,--color=navy]
```

```sakurascript
画像なしの単色背景にする。\![set,wallpaper,"--color=32,64,96"]
```
