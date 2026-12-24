# windowposition.x,coordinate

**カテゴリ:** descript.txt

Adjusts the position along the x-coordinate axis relative to the balloon's base position.<br />
Specify a number in pixels or a keyword.<br />
When a number is specified, **right is always positive, regardless of which side the balloon is displayed on**. Unlike the shell's [balloon.offsetx](../../shell/descript-txt/sakura.balloon.offsetx.md), the sign is not reversed when displayed on the right.<br />
center (or top, with SSP only) fixes the balloon at the top center of the shell.<br />
bottom (SSP only) fixes the balloon at the bottom center of the shell.<br />
Other strings (such as left, right, and free) are not accepted and are treated as 0. SSP issues a warning in the error log.<br />
In SSP only, this can also be written in descript.txt.

If center, top, or bottom is written in descript.txt, specifying a number in [individual settings](../balloonsoption/caption_override.md) does not cancel the centered position.

**既定値:** 0

**対応:** Materia / SSP / CROW
