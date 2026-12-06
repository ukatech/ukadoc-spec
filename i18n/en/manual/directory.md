# Overall structure

## Ghosts and shells

A ghost's configuration files are placed in the ghost storage folder of the baseware (SSP, materia, etc.).

Every ghost must have one master ghost and one master shell.

From the shell's perspective, every shell belongs to exactly one ghost.

The file structure therefore has the shell contained within the ghost, as shown below.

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

Balloons are managed centrally by a baseware rather than per ghost, and are shared by all ghosts.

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

- **(myghost)\\**: Each ghost's home directory (root folder).

  Alphanumeric folder names are recommended.

- **(myghost)\\ghost\\**: Folder for the ghost's internal operation files.

- **(myghost)\\ghost\\master\\**: Folder used by the ghost by default.

  Currently, only master is used (a remnant of an earlier design).

For details on the file structure inside the ghost folder, see [Ghost](ghost.md).

For makoto.dll, see [Translator](translator.md).

- **(myghost)\\shell\\**: Folder containing the ghost's shell folders (sets of files for graphical display).

- **(myghost)\\shell\\master\\**: Default shell folder. Required.

- **(myghost)\\shell\\(additional_shell)\\**: Additional shell folder. The name is arbitrary (alphanumeric characters are recommended). Its file structure is the same as master.

  Any number can exist. If present, they can be selected from the owner draw menu and elsewhere.

For details on the file structure inside the shell folder, see [Shell](shell.md).

For menu_background.png, menu_foreground.png, and menu_sidebar.png, see [Owner draw menu](owner-draw-menu.md).

For makoto.dll, see [Translator](translator.md).

- **(myghost)\\[delete.txt](../descript/install/delete.txt/index.md)**: Configuration file for deleting files.

  See the [linked page](../descript/install/delete.txt/index.md) for details.

  Optional.

- **(myghost)\\[developer_options.txt](../descript/install/developer_options.txt/index.md)**: SSP only. Configuration file for the nar and update file creation features.

  See the [linked page](../descript/install/developer_options.txt/index.md) for details.

  Optional.

- **(myghost)\\readme.txt or readme.md**: Readme for the entire ghost.

  It typically identifies the distributor and distribution source.

  Encodings other than Shift JIS can be used by writing charset,UTF-8 on the first line or including a BOM.

  It opens during installation and can also be opened from the owner draw menu and elsewhere.

  Optional, but recommended.

  readme.md can be used instead of readme.txt, in which case Markdown is interpreted and displayed with formatting such as text sizes and tables.<br />
  Embedded images using `\![画像説明]`(image path) are also supported, but only when the image path is relative, the file exists inside the ghost, and the image is PNG or JPEG.

- **(myghost)\\terms.txt or terms.md**: Terms of use. A dialog displaying this content appears before installation of a NAR/ZIP file.

  Since installation is interrupted to display the dialog, include this only when strictly necessary.

  As with readme, encodings other than Shift JIS can be used by writing charset,UTF-8 on the first line or including a BOM.

  Optional, and *omitting it is recommended if it is not needed*.

  terms.md can also be used under the same conditions as readme.md.

- **(myghost)\\thumbnail.png**: Thumbnail displayed when the ghost is selected in the menu tree.

  Supported image formats are png and jpg.

  If a png is renamed to pnr, the color of the top-left pixel (coordinates 0,0) is made transparent.

  Optional.

- **(myghost)\\.ukagaka\\**: Metainfo folder. Stores the ghost's name, author, preview images, tags, and other information in a form readable by websites and management tools that present ghosts. The format is defined by [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/).

  This does not affect baseware operation (SSP does not access the metainfo folder).<br />
  In addition to hosting it online (on GitHub, for example), it is recommended to include it in the ghost's NAR and network update. Write the URL of the online metainfo folder in [metainfo](../descript/ghost/descript-txt/metainfo.md) in `ghost\master\descript.txt`.

  When including it in the NAR and update files, check that `.ukagaka` is not excluded by [.narignore / .updateignore / .narinclude / .updateinclude](../descript/install/narignore-updateignore-narinclude-updateinclude.md) or [developer_options.txt](../descript/install/developer_options.txt/index.md). Hidden files are excluded during [update file generation](../spec/update-file/generation.md).

  Optional.

- **(myballoon)\\**: Each balloon's home directory (root folder).

  Alphanumeric folder names are recommended.

For details on the file structure inside the balloon folder, see [Balloon](balloon.md).
