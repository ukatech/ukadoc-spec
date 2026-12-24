# Notes

## About `\_b[ファイルパス,...]`

The path can be absolute or relative to the SHIORI module.

Note: SSP only. Environment variables can also be used in paths such as file names.

- **When using base64**: Example: "data:image/png;base64,iV～II"
- **When using an exe/dll resource**: Example: D:\\hogehoge.exe,20
- **When using an exe/dll resource (specifying a resource ID)**: Example: D:\\hogehoge.exe,-10

## Options for `\_b[ファイルパス,...]`

These options can be specified with both `\_b[ファイルパス,x,y,オプション,オプション...]` and `\_b[ファイルパス,inline,オプション,オプション...]`. All are optional. By default, the entire image is displayed at its original size, using the top-left pixel's color as the transparent color.

- **--option=opaque**: Displays the image without making the top-left color transparent.
- **--option=use_self_alpha**: Displays a PNG with an alpha channel using transparency.
- **--clipping=left top right bottom**: Crops and displays a rectangular portion of the image.<br />
  Specify the crop area numerically as left, top, right, and bottom. If omitted, the entire image is used.
- **--scaling=width height**: Scales and displays the image at the specified size.<br />
  Values followed by % are treated as percentages of the original image (after cropping with --clipping); values with no suffix or followed by px are treated as pixel counts.<br />
  A negative value flips the image horizontally or vertically at the size given by its absolute value.<br />
  If either width or height is 0, the image is scaled to the nonzero dimension while preserving its aspect ratio. (For a 300x200 image, 150 0 produces the same result as 150x100.) \[SSP 2.8.82～\]<br />
  The allowed size is limited to the range 1～4096px.<br />
  \[SSP 2.8.73～\]
- **--scaling=size reference-edge**: Scales and displays the image so that the reference edge has the specified size, preserving the original aspect ratio. The size must be in pixels; % cannot be used.<br />
  Specify long (longer edge) or short (shorter edge) as the reference edge.<br />
  Append max to the reference edge to scale down only (images smaller than the specified size are not enlarged), or min to scale up only (images larger than the specified size are not reduced).<br />
  If only max or min is specified without long or short, it is treated as long.<br />
  A negative size flips the image both horizontally and vertically at the size given by its absolute value.<br />
  The allowed size is limited to the range 1～4096px.<br />
  Example: --scaling=300 long changes a 400x300 image to 300x225.<br />
  Example: --scaling=300 longmax reduces the longer edge to 300px only if it exceeds 300px.<br />
  \[SSP 2.8.82～\]
- **--option=fixed**: Keeps the image stationary when scrolling.<br />
  Effective only when x,y is specified. It has no effect with inline because the image is placed within the line.
- **--option=background**: Composites the image using the balloon's transparency in preference to the image's transparency. \[Default behavior when unspecified\]<br />
  When x,y is specified, the image is displayed behind the text. This option allows the image to be used as a text background.
- **--option=foreground**: Composites the image using the image's transparency in preference to the balloon's transparency. \[SSP 2.6.54～\]<br />
  When x,y is specified, the image is displayed in front of the text.
- **--source=value**: Selects the item to render from an image or file with multiple rendering candidates. By default, uses the number written at the end of the file path, such as `,20` (or no selection if none is written).<br />
  For a multipage TIFF, specify a zero-based page number; for an icon in a DLL/EXE, specify a zero-based resource number;<br />
  for a PSD or similar file, specify a layer name.<br />
  To specify a layer in a layer group, write the group name separated by :: (nested groups are supported).<br />
  \[SSP 2.8.41～\]
