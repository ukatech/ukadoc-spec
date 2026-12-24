# char\*.seriko.alignmenttodesktop,position information

**カテゴリ:** descript.txt

The default [display position information](note-1.md#サーフェスの位置情報) for the second and subsequent characters.<br />
This takes precedence over the shell-wide setting ([seriko.alignmenttodesktop](seriko.alignmenttodesktop.md)). In other words, it has the highest priority among all alignmenttodesktop settings.<br />
Priority: ghost-wide setting < ghost scope-specific setting < shell-wide setting < this setting

[This can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's value takes precedence.

**既定値:** The value of [seriko.alignmenttodesktop](seriko.alignmenttodesktop.md), or bottom if not specified

**対応:** SSP
