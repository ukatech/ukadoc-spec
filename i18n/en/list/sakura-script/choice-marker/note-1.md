# Notes

## Specifying shapes

- **square**: Displays a rectangle.
- **underline**: Displays an underline.
- **square+underline**: Displays a rectangle and an underline.
- **none**: Displays nothing.
- **default**: Restores the balloon's default setting.

## Specifying text colors

Colors are expressed much as they are in HTML and CSS.<br />
\[2.8.93\] Values that do not match any of the following formats (such as non-numeric R,G,B values or color codes containing non-hexadecimal characters) are ignored. Previously, they were sometimes treated as black.

- **R,G,B**: Express the intensity of each primary color, red, green, and blue, as a decimal value from 0 to 255, separated by commas.<br />
  0,0,0 is black and 255,255,255 is white.
- **R%,G%,B%**: Express the intensity of each primary color, red, green, and blue, as a percentage from 0 to 100%, separated by commas.<br />
  0%,0%,0% is black and 100%,100%,100% is white.
- **Hexadecimal color code**: Express the intensity of each primary color, red, green, and blue, *in hexadecimal* after a "#" and concatenate the values, as in #07f.<br />
  Use either two digits for each of red, green, and blue, for a total of 6 digits, or one digit each, for a total of 3 digits.<br />
  Hexadecimal letters can be uppercase or lowercase.<br />
  #000000 or #000 is black, and #ffffff or #fff is white.
- **Defined keywords**: Specify a color using a color name keyword such as red, white, or black (all lowercase).<br />
  For colors whose definitions differ between X11 color and W3C color (such as green and gray), the W3C color definitions apply.<br />
  Color chart: [CSS Color Module Level 3 Extended color keywords](http://www.w3.org/TR/css3-color/#svg-color) (external link)
- **default**: Specify default in the color field to restore the specified text to its default color.<br />
  The default color is defined in the balloon's descript.txt, among other places (black if undefined).
- **disable**: Specify disable in the color field to use the color for disabled display.
- **default.anchor**: Specify default.anchor in the color field to change the specified text to the default text color for selected anchors.<br />
  \[2.5.76 - Can be used with ordinary text\]
- **default.anchornotselect**: Specify default.anchornotselect in the color field to change the specified text to the default text color for unselected anchors.<br />
  \[2.5.76 - Can be used with ordinary text\]
- **default.anchorvisited**: Specify default.anchorvisited in the color field to change the specified text to the default text color for visited anchors.<br />
  \[2.5.76 - Can be used with ordinary text\]
- **default.cursor**: *Can only be specified for choice and anchor text colors*.<br />
  Specify default.cursor in the color field to change the specified text to the default text color for selected choices.
- **default.cursornotselect**: *Can only be specified for choice and anchor text colors*.<br />
  Specify default.cursornotselect in the color field to change the specified text to the default text color for unselected choices.
- **default.plain**: *Can only be specified for choice and anchor text colors*.<br />
  Specify default.plain in the color field to change the specified text to the default color for plain text.
