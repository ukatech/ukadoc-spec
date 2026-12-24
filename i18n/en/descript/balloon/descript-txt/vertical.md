# vertical,0/1

**カテゴリ:** descript.txt

Set this to 1 to display this balloon's text in Japanese vertical writing (characters run from top to bottom, and lines run from right to left).

In vertical writing mode, coordinate specifications in descript.txt have the following meanings. Coordinates are still specified with the origin at the top-left corner of the balloon image.

- origin.x … The *right edge of the first column*. Columns proceed leftward from here. Usually omitted in favor of the validrect definition.
- origin.y … The starting position for characters (the top edge of the first character). Usually omitted in favor of the validrect definition.
- validrect … Unchanged. The area in which text may be drawn.
- Line wrapping is specified by [wordwrappoint.y](wordwrappoint.y.md). wordwrappoint.x is ignored.
- The end position for SSTP message display is specified by [sstpmessage.yb](sstpmessage.yb.md). sstpmessage.xr is ignored.
- [number.y](number.y.md) (= number.yb) … The *bottom edge* of the counter value. The value extends upward from here. [number.x](number.x.md) (= number.xr) is the position of the column containing the value.

Coordinates relative to the right edge, such as origin.x and number.x, can be written as negative values according to the rules in [\*1](../index.md#balloon設定) (for example, origin.x,-14 means 14 pixels from the right edge of the balloon image).

The vertical variant of the specified font (with @ at the beginning of the font name) is used automatically.<br />
If the specified font has no vertical variant (such as a font file placed in the balloon folder or a Western font), the vertical variant of the environment's standard Gothic font is substituted automatically.

Note that the following items operate relative to the direction of text flow rather than their orientation on screen.

- `\f[align,～]` aligns text within a column (left = top-aligned, right = bottom-aligned), while `\f[valign,～]` aligns it across the column's width (top = right-aligned, bottom = left-aligned).
- arrow0 (scroll up) and arrow1 (scroll down) scroll right and left, respectively. The balloon must provide their images and positions.
- Underlines (font.underline, `\f[underline,true]`, and anchor underlines) are drawn on the right side of the column.

As a limitation, the sender display on the SSTP marker and the network update progress display are also drawn vertically. The input box (communicatebox) remains horizontal.

This can also be specified per balloon surface in [balloon(s/k)\*s.txt](../balloonsoption/index.md), but switching between vertical and horizontal writing for surfaces within the same balloon disrupts the layout of text displayed before the switch.

If vertical writing is enabled only through [individual settings](../balloonsoption/caption_override.md), the default positions do not switch to those for vertical writing. Specify the position settings individually as well.

**既定値:** 0 (horizontal writing)

**対応:** SSP 2.8.80
