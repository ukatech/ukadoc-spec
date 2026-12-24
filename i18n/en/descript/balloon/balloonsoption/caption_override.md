# Overrides by individual configuration

## How it works

Settings in a balloon's `descript.txt` apply to all images. Writing the same item in an individual configuration file such as `balloons0s.txt` overrides the `descript.txt` setting only while the corresponding image is displayed. This follows the same principle as [shell override](../../shell/descript-txt/caption_override.md), which lets a shell override ghost settings.

For each image, SSP layers settings in this order: defaults, `descript.txt`, and the individual configuration file. Settings are layered by item, not by file. Items not written in the individual configuration retain their `descript.txt` values.

![Defaults, descript.txt, and balloons2s.txt are layered in that order, and the topmost value for each item is used. origin.y, specified in both files, uses the individual configuration value; origin.x, specified only in descript.txt, uses the descript.txt value; and arrow0.y, specified in neither, uses the default.](../../../assets/image/balloon-override-layer.svg)

The settings in the diagram above are written as follows.

descript.txt (relevant lines only)

```
origin.x,20
origin.y,20
```

balloons2s.txt (relevant lines only)

```
font.height,10
origin.y,40
```

Because `origin.x` and `origin.y` are separate items, specifying only `origin.y` in the individual configuration leaves `origin.x` at 20 from `descript.txt`.

## Scope of individual configurations

An individual configuration file applies only to the single image with the corresponding name. It is not inherited by images with other numbers or by images for other characters.

| File | Image affected |
|---|---|
| `balloons0s.txt` | `balloons0.png` (main character) |
| `balloonk0s.txt` | `balloonk0.png` (partner) |
| `balloonp2def0s.txt` | `balloonp2def0.png` (`\p[2]`) |
| `balloonc0s.txt` | `balloonc0.png` (input box) |

To change both the left-facing `balloons0.png` and the right-facing `balloons1.png`, write the settings in both `balloons0s.txt` and `balloons1s.txt`.<br />
If a balloon has no partner image, the main character's image and its individual configuration are also used for the partner.

## Where to write settings

Write values that should be the same for all images in `descript.txt`, and values that vary with the image's appearance or size in individual configurations.

Negative coordinates in `descript.txt` are measured from the right or bottom edge of each image according to its size. Even if images differ in size, there is no need to rewrite the coordinates in individual configurations if their distance from the edge is the same.

## Items not used in individual configurations

The following items configure the balloon as a whole and are not used if written in an individual configuration. Write them in `descript.txt`.

- Items that describe the balloon, such as `name` `type` `craftman` `craftmanw` `craftmanurl` `id` `homeurl` `readme` and `recommended.ghost`
- [dpi](../descript-txt/dpi.md)
- [cursor](../descript-txt/cursor.md) (`mousecursor`) and `mousecursor.*`. Settings in `cursor.*` that determine the appearance of choices, such as `cursor.style`, can also be written in individual configurations
- [use_self_alpha](../descript-txt/use_self_alpha.md) [use_input_alpha](../descript-txt/use_input_alpha.md) [paint_transparent_region_black](../descript-txt/paint_transparent_region_black.md) [overlay_outside_balloon](../descript-txt/overlay_outside_balloon.md)

## Common pitfalls

### Items that use other items' values

Among the items that use the value of `font.color` or `font.name` when omitted, the following are resolved when `descript.txt` has been read. Changing `font.color` or `font.name` in an individual configuration does not change these items. To change them, write those items in the individual configuration as well.

| Item changed in individual configuration | Items not changed with it |
|---|---|
| `font.color.*` | [number.font.color](../descript-txt/number.font.color.r.md) [communicatebox.font.color](../descript-txt/communicatebox.font.color.r.md) |
| `font.name` | [number.font.name](../descript-txt/number.font.name.md) [sstpmessage.font.name](../descript-txt/sstpmessage.font.name.md) [communicatebox.font.name](../descript-txt/communicatebox.font.name.md) |
| `font.height` `font.bold` and other `font.*` items except color | The corresponding items in [disable.font](../descript-txt/disable.font.md) |

### Colors

r, g, and b are also separate items, so an individual configuration can change just one component of a color specified in `descript.txt`. When specifying a color for the first time in an individual configuration that is not specified in `descript.txt`, [specify all three components: r, g, and b](../descript-txt/introduction_descript.txt.md#色の既定値).

### Vertical writing

Even if [vertical](../descript-txt/vertical.md) is set to 1 only in an individual configuration, the [default positions](../descript-txt/introduction_descript.txt.md#位置の既定値) remain those for horizontal writing and do not switch to those for vertical writing. Also write positions such as `origin` `validrect` `arrow0` and `arrow1` in the individual configuration.

### Fixing the position at the center

If `center` `top` or `bottom` is specified for [windowposition.x](../descript-txt/windowposition.x.md) in `descript.txt`, specifying a numeric value in an individual configuration does not cancel the fixed center position. To fix only certain images at the center, write a numeric value in `descript.txt` and specify `center` or a similar value in the individual configuration for each image to be fixed.

### Image filenames

For `*.filename` settings such as [arrow.filename](arrow.filename.md), the name specified in `descript.txt` is not inherited by individual configurations. If not specified in the individual configuration, the image is sought under its default name for that image (such as `arrowk` for the partner). If that image is absent, the image named in `descript.txt` is used.

### Multiline input box

The `communicatebox.x` `y` `width` and `height` values for `balloonc5.png` are not inherited from `descript.txt`. See [balloons\*s.txt/balloonk\*s.txt](balloons-s-txt-balloonk-s-txt.md).

### Removing an override and restoring the default

There is no way for an individual configuration to make a setting specified in `descript.txt` behave as if it were not specified. To restore the default, write the default value in the individual configuration.
