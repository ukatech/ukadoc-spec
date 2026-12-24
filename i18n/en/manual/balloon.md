# Balloon

The files in a balloon folder are as follows.

```filetree
+-(myballoon)
　　+-descript.txt
　　+-readme.txt
　　+-balloons*.png
　　+-balloons*.pna （MATERIA不可）
　　+-balloons*s.txt
　　+-balloonk*.png
　　+-balloonk*.pna （MATERIA不可）
　　+-balloonk*s.txt
　　+-balloonp*def*.png  (SSP 2.5.51～)
　　+-balloonp*def*.pna  (SSP 2.5.51～)
　　+-balloonp*def*s.txt
　　+-balloonc*.png
　　+-balloonc*.pna  (SSP 2.5.37～)
　　+-balloonc*s.txt  (SSP 2.5.37～)
　　+-online*.png
　　+-onlinek*.png  (SSP 2.5.51～)
　　+-onlinep*def*.png  (SSP 2.5.51～)
　　+-sstp.png
　　+-arrow0.png
　　+-arrow1.png
　　+-arrows0.png  (SSP 2.4.78～)
　　+-arrows1.png  (SSP 2.4.78～)
　　+-arrowk0.png  (SSP 2.4.78～)
　　+-arrowk1.png  (SSP 2.4.78～)
　　+-arrowp*def0.png  (SSP 2.5.51～)
　　+-arrowp*def1.png  (SSP 2.5.51～)
　　+-thumbnail.png
　　+-ok_down.png/ok_up.png （SSPのみ）
　　+-cancel_down.png/cancel_up.png （SSPのみ）
　　+-mode_down.png/mode_up.png （SSPのみ）
　　+-sstp_new.png （SSPのみ）
　　+-sstpk_new.png  (SSP 2.5.51～)
　　+-sstpp*def_new.png  (SSP 2.5.51～)
　　+-marker.png （SSPのみ）
　　+-markers.png  (SSP 2.4.78～)
　　+-markerk.png  (SSP 2.4.78～)
　　+-markerp*def.png  (SSP 2.5.51～)
　　+-clickwait.png  (SSP 2.5.54～)
　　+-clickwaits.png  (SSP 2.5.54～)
　　+-clickwaitk.png  (SSP 2.5.54～)
　　+-clickwaitp*def.png  (SSP 2.5.54～)
```

- **[descript.txt](../descript/balloon/index.md)**: A file used to identify the balloon.

  It has more entries than a ghost's or shell's descript.txt.

  See the [linked page](../descript/balloon/index.md) for details.

- **[balloons\*s.txt/balloonk\*s.txt/balloonc\*s.txt](../descript/balloon/balloonsoption/index.md)**: Files for configuring individual balloons.

  When provided for a surface with the corresponding ID (for example, balloons1s.txt for balloons1.png), the settings are applied to that surface, overriding individual entries in descript.txt ([overriding with individual settings](../descript/balloon/balloonsoption/caption_override.md)).

  Use these files to change settings for surfaces with specific IDs.

  Note the s in the filename (balloons\**s*.txt, not balloons\*.txt).

  These files can also be used for input boxes. Specify them in balloonc\*s.txt.

  See the [linked page](../descript/balloon/balloonsoption/index.md) for details.

- **readme.txt**: A file for the balloon author to provide information such as the distribution source.

  It is optional, but if provided, it can be viewed during installation or from the baseware menu.

- **balloons\*.png**: Speech balloons for the main character.

  \* is a number representing the balloon's surface ID.

  An even-numbered ID is a left-facing balloon and an odd-numbered ID is a right-facing balloon; together they form a pair.

  The following assignments are common, but not mandatory. Additional pairs such as 4-5 and 6-7 may be added, or only 0-1 may be used.

  - balloons0.png and balloons1.png: Normal speech balloons (left and right)
  - balloons2.png and balloons3.png: Tall speech balloons (left and right)

- **balloons\*.pna**: Not supported by MATERIA.

  A grayscale png image (black: transparent; white: opaque) with its extension renamed to pna.

  If a pna is provided for a png with the corresponding ID (for example, balloons0.pna for balloons0.png), it can be used to set transparency.

  In SSP, the png's own alpha channel can also be used through a [setting](../descript/balloon/descript-txt/use_self_alpha.md).

  This file is optional.

- **balloonk\*.png**: Speech balloons for the partner character (or the third and subsequent characters).

  These are basically the same as balloons\*.png, but are generally somewhat shorter.

  This file is optional. If omitted, the main character's file with the corresponding ID is used.

- **balloonk\*.pna**: The balloonk\*.png equivalent of balloons\*.pna. See the balloons\*.pna description above.

- **balloonp\*def\*.png**: Speech balloons for the third and subsequent characters. The balloons for `\p[2]` are balloonp2def0.png / balloonp2def1.png.

  This file is optional. If omitted, balloonk is used, or balloons if balloonk is also absent.

- **balloonp\*def\*.pna**: The balloonp\*def\*.png equivalent of balloons\*.pna. See the balloons\*.pna description above.

- **balloonc\*.png**: Balloon input windows.

  \* is a number from 0 to 3 (4 in SSP), and the files for each number correspond to the following.

  - balloonc0.png: Send box
  - balloonc1.png: Communicate box
  - balloonc2.png: Teach box
  - balloonc3.png: Input box
  - balloonc4.png: Address Bar box (SSP only)
  - balloonc5.png: Multiline input (Textarea) box (SSP 2.9.10 or later; uses the balloon's main image if absent)

- **balloonc\*.pna**: The input box equivalent of balloons\*.pna.

- **online\*.png**: Images displayed while receiving network information.

  The animation repeats in numerical order.

  SSP allows images to be defined specifically for the partner (onlinek\*.png) and for `\p[2]` and subsequent characters (onlinep\*def\*.png). If absent, online\*.png is used.

- **arrow\*.png**: Images used to scroll text.

  0 points up and 1 points down.

  SSP allows separate images to be defined for the main and partner characters. See below.

- **sstp.png**:

  - When displaying sender information and similar details upon receiving SSTP
  - When executing the `\![*]` tag (or %\* in SSP)

  This image is displayed in these cases. SSP allows separate images to be configured for each purpose. See below.

- **thumbnail.png**: A thumbnail displayed when selecting a balloon in the menu tree.

  Supported image formats are png and jpg.

  If a png is renamed to pnr, pixels matching the color of the top-left pixel (coordinates 0,0) become transparent.

  This file is optional.

The following files are specific to SSP. All are optional.

- **ok_down.png/ok_up.png**: Images for the OK button in input boxes.

- **cancel_down.png/cancel_up.png**: Images for the Cancel button in input boxes.

- **mode_down.png/mode_up.png**: Images for the mode switch button.

- **sstp_new.png / sstpk_new.png / sstpp\*def_new.png**: Images used to display sender information and similar details upon receiving SSTP (unlike sstp.png, these are dedicated to this purpose).

  sstpk_new is for the partner, and sstpp2def_new and subsequent files are for `\p[2]` and subsequent characters. If absent, sstp_new is used.

- **marker.png / markers.png / markerk.png / markerp\*def.png**: Images displayed by the `\![*]` tag (or %\* in SSP) (unlike sstp.png, these are dedicated to this purpose).

  markers is for the main character (using marker instead is recommended for compatibility with older versions), markerk is for the partner, and markerp2def and subsequent files are for `\p[2]` and subsequent characters.

- **arrows\*.png / arrowk\*.png / arrowp\*def.png**: Images used to scroll text. SSP 2.4.78 or later only.

  0 points up and 1 points down.

  arrows is for the main character (using arrow instead is recommended for compatibility with older versions), arrowk is for the partner, and arrowp2def and subsequent files are for `\p[2]` and subsequent characters.

- **clickwait.png / clickwaits\*.png / clickwaitk\*.png / clickwaitp\*def.png**: Images used to indicate a wait for a click (`\x`). SSP 2.5.54 or later only.

  clickwaits is for the main character, clickwaitk is for the partner, and clickwaitp2def and subsequent files are for `\p[2]` and subsequent characters.
