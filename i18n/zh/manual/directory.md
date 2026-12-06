# 整体结构

## ghost 和 shell

ghost 的配置文件放在 baseware（SSP、materia 等）的 ghost 存放文件夹中。

每个 ghost 都必须有一个 master ghost 和一个 master shell。

从 shell 的角度来看，每个 shell 都必须属于某一个 ghost。

因此，两者的文件结构如下所示，shell 包含在 ghost 中。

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

## balloon

balloon 不按 ghost 分别管理，而是在一个 baseware 下统一管理，由所有 ghost 共享。

各 balloon 的配置文件按如下结构放在 baseware 的 balloon 存放文件夹下。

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

- **(myghost)\\**: 各 ghost 的主目录（根文件夹）。

  建议文件夹名称使用英文字母和数字。

- **(myghost)\\ghost\\**: 存放 ghost 内部运行文件的文件夹。

- **(myghost)\\ghost\\master\\**: ghost 默认使用的文件夹。

  目前只使用 master（这是过去设计的遗留）。

ghost 文件夹内的文件结构详情参见「[ghost](ghost.md)」页面。

makoto.dll 的详情参见「[翻译器](translator.md)」页面。

- **(myghost)\\shell\\**: 存放 ghost 的 shell（用于图形显示的文件集合）文件夹的文件夹。

- **(myghost)\\shell\\master\\**: 默认 shell 的文件夹。必需。

- **(myghost)\\shell\\(additional_shell)\\**: 追加 shell 的文件夹。名称任意（建议使用英文字母和数字）。文件结构与 master 相同。

  可以有任意多个。存在时可从 owner draw 菜单等处切换选择。

shell 文件夹内的文件结构详情参见「[shell](shell.md)」页面。

menu_background.png、menu_foreground.png、menu_sidebar.png 的详情参见「[owner draw 菜单](owner-draw-menu.md)」页面。

makoto.dll 的详情参见「[翻译器](translator.md)」页面。

- **(myghost)\\[delete.txt](../descript/install/delete.txt/index.md)**: 文件删除设置文件。

  详情参见[链接页面](../descript/install/delete.txt/index.md)。

  可省略。

- **(myghost)\\[developer_options.txt](../descript/install/developer_options.txt/index.md)**: SSP 专用。nar 及更新文件生成功能的设置文件。

  详情参见[链接页面](../descript/install/developer_options.txt/index.md)。

  可省略。

- **(myghost)\\readme.txt 或 readme.md**: 整个 ghost 的 readme。

  通常会注明发布者和发布来源等信息。

  在第 1 行写入 charset,UTF-8 或包含 BOM，即可使用 Shift JIS 以外的编码。

  除安装时打开外，也可从 owner draw 菜单等处打开。

  可省略，但建议提供。

  可以使用 readme.md 代替 readme.txt，此时会解析 Markdown 格式，以带有文字大小、表格等格式的形式显示。<br />
  也能解析嵌入图片 `\![画像説明]`(图片路径)，但仅当图片路径为相对路径、文件实际存在于 ghost 中且为 PNG 或 JPEG 格式时可用。

- **(myghost)\\terms.txt 或 terms.md**: 使用条件说明。安装 NAR/ZIP 文件前会弹出对话框显示其内容。

  由于会中断安装并显示对话框，只有确实需要时才应加入。

  与 readme 一样，在第 1 行写入 charset,UTF-8 或包含 BOM，即可使用 Shift JIS 以外的编码。

  可省略，且*不需要时建议省略*。

  terms.md 也可在与 readme.md 相同的条件下使用。

- **(myghost)\\thumbnail.png**: 在菜单树中选择 ghost 时显示的缩略图。

  可使用的图片格式为 png 或 jpg。

  将 png 重命名为 pnr 后，图片左上角的 1 个像素（坐标 0,0）所对应的颜色将变为透明。

  可省略。

- **(myghost)\\.ukagaka\\**: metainfo 文件夹。以介绍 ghost 的网站和管理工具可读取的形式存放 ghost 的名称、作者、预览图片、标签等信息。格式由 [metainfo-standard](https://github.com/ukatech/metainfo-standard) 定义。

  与 baseware 的运行无关（SSP 不会访问 metainfo 文件夹）。<br />
  建议不仅将其放在网上（如 GitHub），还应将其包含在 ghost 的 NAR 和 network update 中。网上 metainfo 文件夹的 URL 应填写在 `ghost\master\descript.txt` 的 [metainfo](../descript/ghost/descript-txt/metainfo.md) 中。

  将其包含在 NAR 和更新文件中时，应检查是否通过 [.narignore / .updateignore / .narinclude / .updateinclude](../descript/install/narignore-updateignore-narinclude-updateinclude.md) 或 [developer_options.txt](../descript/install/developer_options.txt/index.md) 排除了 `.ukagaka`。[生成更新文件](../spec/update-file/generation.md)时会排除隐藏文件。

  可省略。

- **(myballoon)\\**: 各 balloon 的主目录（根文件夹）。

  建议文件夹名称使用英文字母和数字。

balloon 文件夹内的文件结构详情参见「[balloon](balloon.md)」页面。
