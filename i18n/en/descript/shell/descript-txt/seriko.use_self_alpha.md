# seriko.use_self_alpha,value

**カテゴリ:** descript.txt

If set to 1 or true, uses the alpha channel for transparency in images with transparency (PNGs with an alpha channel) and images with a .pna. If neither an alpha channel nor a .pna exists, the traditional behavior is used, with the color at the top-left corner of the image as the key color.<br />
If set to full, in addition to the above, all images without an alpha channel are treated as opaque (the top-left key color is not made transparent).

[This can also be specified in the ghost's descript.txt](caption_override.md). If specified in both, the shell's setting takes precedence.

**既定値:** 0

**対応:** SSP
