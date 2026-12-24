# balloons\*s.txt/balloonk\*s.txt

## Overview

A configuration file for individual balloon surfaces (balloons0.png, balloonk0.png, ...) and input boxes.<br />
The settings in descript.txt serve as defaults. If the same items are set here, only those items are overridden. For precedence and exceptions, see [Overrides by individual configuration](caption_override.md).

One file can be provided for each surface (for example, balloons0s.txt for balloons0.png; note the s at the end of the filename).

Most items can be configured, but balloon-wide settings such as name and dpi are [not used in individual configurations](caption_override.md#個別指定では使われない項目).<br />
The windowposition.x and windowposition.y settings are also available for adjusting the display position relative to the shell surface (SSP also allows them in descript.txt).

For balloonc5.png (SSP 2.9.10), the multiline input box, communicatebox.x/y/width/height in balloonc5s.txt define the combined area of the input field and the row of buttons below it.<br />
This area does not inherit values from descript.txt (which are intended for a single-line input box). If not specified in balloonc5s.txt, it defaults to the area 8 pixels inside each edge of the image.<br />
The font size follows font.height in balloonc5s.txt (or font.height in descript.txt if omitted); the font face and colors follow communicatebox.font.name/font.color/background.color.

**対応:** Materia / SSP / CROW
