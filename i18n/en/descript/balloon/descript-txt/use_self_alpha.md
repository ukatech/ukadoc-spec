# use_self_alpha,Value

**カテゴリ:** descript.txt

If 1 or true is specified, surfaces with transparency-enabled images (PNGs with an alpha channel) or a .pna use the alpha channel for transparency. If neither an alpha channel nor a .pna exists, the conventional behavior applies, using the color at the top left of the image as the key color.<br />
If full is specified, in addition to the above, all surfaces without an alpha channel are treated as opaque (the key color at the top left is not made transparent).<br />
Note that input-box balloons cannot be made translucent unless use_input_alpha is also set to 1.<br />
This setting applies only to the balloon as a whole and cannot be overridden by [individual settings](../balloonsoption/caption_override.md).

**既定値:** 0

**対応:** SSP
