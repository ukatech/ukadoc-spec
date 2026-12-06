# Overall structure

## Ghosts and shells

Ghost configuration files are placed in the ghost storage folder of the baseware (SSP, materia, etc.).

Every ghost must have one master ghost and one master shell.

From the shell's perspective, every shell belongs to exactly one ghost.

Accordingly, their file structures are arranged as shown below, with the shell contained within the ghost.

```filetree
+-(myghost)
　　+-ghost
　　　　+-master
　　　　　　+-descript.txt
　　　　　　+-shiori.dll
　　　　　　+-makoto.dll
　　　　　　+-updates2.dau
　　　　　　+-*.ico
　　　　　　+-*.cur
　　+-shell
　　　　+-master
　　　　　　+-descript.txt
　　　　　　+-surface*.png
　　　　　　+-surface*.pna
　　　　　　+-(element).png
　　　　　　+-(element).pna
　　　　　　+-surfaces.txt
　　　　　　+-makoto.dll (必要な時のみ)
　　　　　　+-menu_background.png
　　　　　　+-menu_foreground.png
　　　　　　+-menu_sidebar.png
　　　　　　+-readme.txt (必要な時のみ)
　　　　　　+-thumbnail.png
　　　　　　+-surfaces**.txt (SSPのみ）
　　　　　　+-surfacetable.txt (必要な時のみ)(SSPのみ)
　　　　　　+-alias.txt (必要な時のみ)(旧仕様）
　　　　+-(additional_shell)
　　+-delete.txt (必要な時のみ)
　　+-delete1.txt (delete[数字].txtも追加で認識できる)
　　+-developer_options.txt (必要な時のみ)(SSPのみ)
　　+-.narignore (必要な時のみ)(SSPのみ)
　　+-.updateignore (必要な時のみ)(SSPのみ)
　　+-.narinclude (必要な時のみ)(SSPのみ)
　　+-.updateinclude (必要な時のみ)(SSPのみ)
　　+-.ukagaka (必要な時のみ)
　　+-readme.txt または readme.md (必要な時のみ)
　　+-terms.txt または terms.md (必要な時のみ)
　　+-thumbnail.png
```

## Balloons

Balloons are managed centrally by each baseware rather than per ghost, and are shared by all ghosts.

Each balloon's configuration files are placed under the baseware's balloon storage folder as shown below.

```filetree
+-(myballoon)
　　+-descript.txt
　　+-balloons*s.txt
　　+-balloonk*s.txt
　　+-readme.txt または readme.md (必要な時のみ)
　　+-terms.txt または terms.md (必要な時のみ)
　　+-balloons*.png
　　+-balloonk*.png
　　+-balloons*.pna （MATERIA不可）
　　+-balloonk*.pna （MATERIA不可）
　　+-balloonc*.png
　　+-online*.png
　　+-sstp.png
　　+-arrow*.png
　　+-thumbnail.png
　　+-ok_down.png/ok_up.png （SSPのみ）
　　+-cancel_down.png/cancel_up.png （SSPのみ）
　　+-mode_down.png/mode_up.png （SSPのみ）
　　+-sstp_new.png （SSPのみ）
　　+-marker.png （SSPのみ）
　　+-delete.txt (SSPのみ・必要な時のみ)
　　+-delete1.txt (delete[数字].txtも追加で認識できる)
```

- **(myghost)\\**: The home directory (root folder) of each ghost.

  Alphanumeric folder names are recommended.

- **(myghost)\\ghost\\**: The folder for files used by the ghost's internal operations.

- **(myghost)\\ghost\\master\\**: The folder used by default for the ghost.

  Currently, only master is used; this is a remnant of an earlier design.

For details of the file structure inside the ghost folder, see [Ghost](ghost.md).

For makoto.dll, see [Translator](translator.md).

- **(myghost)\\shell\\**: The folder containing the ghost's shell folders (groups of files for graphical display).

- **(myghost)\\shell\\master\\**: The default shell folder. Required.

- **(myghost)\\shell\\(additional_shell)\\**: An additional shell folder. The name is arbitrary; alphanumeric names are recommended. Its file structure is the same as master.

  Any number can exist. When present, they can be selected from the owner draw menu and elsewhere.

For details of the file structure inside the shell folder, see [Shell](shell.md).

For menu_background.png, menu_foreground.png, and menu_sidebar.png, see [Owner draw menu](owner-draw-menu.md).

For makoto.dll, see [Translator](translator.md).

- **(myghost)\\[delete.txt](../descript/install/delete.txt/index.md)**: The file deletion configuration file.

  See the [linked page](../descript/install/delete.txt/index.md) for details.

  Optional.

- **(myghost)\\[developer_options.txt](../descript/install/developer_options.txt/index.md)**: SSP only. The configuration file for the NAR and update file creation functions.

  See the [linked page](../descript/install/developer_options.txt/index.md) for details.

  Optional.

- **(myghost)\\readme.txt or readme.md**: The readme for the entire ghost.

  It generally identifies the distributor and distribution source.

  Encodings other than Shift JIS can be used if the first line contains charset,UTF-8 or the file includes a BOM.

  It is opened during installation and can also be opened from the owner draw menu and elsewhere.

  Optional, but recommended.

  readme.md can be used instead of readme.txt. In that case, Markdown is interpreted and displayed with formatting such as text sizes and tables.<br />
  Embedded images in the form `\![画像説明]`(image path) are also supported, but only if the image path is relative, the file exists in the ghost, and it is a PNG or JPEG.

- **(myghost)\\terms.txt or terms.md**: Displays the terms of use. A dialog displaying this content appears before a NAR/ZIP file is installed.

  Since installation is interrupted to display the dialog, include it only when absolutely necessary.

  As with readme, encodings other than Shift JIS can be used if the first line contains charset,UTF-8 or the file includes a BOM.

  Optional, and *preferably omitted if unnecessary*.

  terms.md can also be used under the same conditions as readme.md.

- **(myghost)\\thumbnail.png**: The thumbnail displayed when the ghost is selected in the menu tree.

  Supported image formats are png and jpg.

  If png is renamed to pnr, pixels matching the color of the top-left pixel (coordinates 0,0) are made transparent.

  Optional.

- **(myghost)\\.ukagaka\\**: The metainfo folder. It stores the ghost's name, author, preview image, tags, and other information in a form readable by websites and management tools that present ghosts. The format is defined by [metainfo-standard](https://github.com/ukatech/metainfo-standard).

  It does not affect baseware operation (SSP does not access the metainfo folder).<br />
  In addition to placing it online (on GitHub, for example), including it in the ghost's NAR and network update is recommended. Specify the URL of the online metainfo folder in [metainfo](../descript/ghost/descript-txt/metainfo.md) in `ghost\master\descript.txt`.

  When including it in NAR and update files, check that `.ukagaka` is not excluded by [.narignore / .updateignore / .narinclude / .updateinclude](../descript/install/narignore-updateignore-narinclude-updateinclude.md) or [developer_options.txt](../descript/install/developer_options.txt/index.md). Hidden files are excluded during [update file generation](../spec/update-file/generation.md).

  Optional.

- **(myballoon)\\**: The home directory (root folder) of each balloon.

  Alphanumeric folder names are recommended.

For details of the file structure inside the balloon folder, see [Balloon](balloon.md).
