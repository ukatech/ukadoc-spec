# shiori.logo.file,File name

**カテゴリ:** descript.txt

The name of the image file used as the AI graph background.<br />
When multiple graphs are displayed, files with numbers appended before the extension are loaded.<br />
Example: If aigraph.png is specified, aigraph0.png, aigraph1.png, and so on are loaded.<br />
An image size of 288x288px fills the graph drawing area.<br />
In dark mode, a file with \_dark appended to its name is used instead. In the example above, this would be aigraph0_dark.png. If it does not exist, the light-mode image is always displayed.

[Can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's setting takes precedence.

**既定値:** ai.png (numbers and \_dark are appended as described above). If absent, the baseware's default image is used.

**対応:** Materia deprecated / SSP multiple files since 2.4.26, dark mode since 2.8.56
