# UKADOC 首页

## 关于 ukadoc

本文档集由汇集伺か (Ukagaka)相关规格文档的项目 [UKADOC project](https://github.com/ukatech/ukadoc-spec)编辑。

*此处的文档被视为 [SSP](http://ssp.shillest.net/) 的官方文档*。

如需指出错误、提出问题、意见或需求，或提供信息等，请联系[ばぐとら研究所ToDo](http://ssp.shillest.net/bts/?project=misc&action=top)。

如果想提议添加或修改新规格或事件，但不熟悉 GitHub 或 git 操作，无需创建拉取请求。在[ばぐとら研究所ToDo](http://ssp.shillest.net/bts/?project=misc&action=top)或 [GitHub Issue](https://github.com/ukatech/ukadoc-spec/issues) 中提交详细内容即可，我们会予以处理。

管理员: [UKADOC Project](https://github.com/ukatech/ukadoc-spec)

用于链接的横幅:

![ukadoc横幅](assets/image/ukadoc_banner1.png)

本网站的文章以[知识共享 署名 4.0 国际（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)许可使用。不限于制作 ghost，欢迎自由引用、转载和修改。使用时，请以“原作者署名”的形式注明本项目名称（UKADOC project）或指向本网站的链接。

> 为方便离线阅读，我们提供了包含本网站全部 HTML、CSS、JS 和图像的压缩包 [ukadoc-spec-offline.zip](https://ukatech.shillest.net/ukadoc-spec/ukadoc-spec-offline.zip)。解压后可从 `ukadoc-spec/index.html` 开始阅读。
>
> 为 AI 代理提供了查找指南 [llms.txt](https://ukatech.shillest.net/ukadoc-spec/llms.txt)。各页面的 Markdown 源文件可通过与仓库相同路径的 `.md` 文件获取（例如: `https://ukatech.shillest.net/ukadoc-spec/manual/ghost.md`）。

## 适用版本

- [SSP](http://ssp.shillest.net/) 最新版（官方规格文档）
- [MATERIA](http://usada.sakura.vg/) period 583
- [CROW](http://crow.aqrs.jp/) ver0.5.2（开发版）
- [ninix-kagari](http://github.com/Tatakinov/ninix-kagari) 最新版

## 外部链接

- [伺か (Ukagaka)开发信息搜索](http://ukadev.shillest.net/)
- [SSP启动选项（SSP帮助）](https://ukatech.shillest.net/ukadoc-ssp/functions/option/)
- [伺か (Ukagaka)官方规格文档](http://usada.sakura.vg/contents/specification.html)
- [CROW・SSP规格文档](http://crow.aqrs.jp/reference/all/)
- [大八州.NET　非官方规格文档](http://www.ooyashima.net/db/)
- [駄でべwiki　规格笔记](http://emily.shillest.net/specwiki/index.php?%E4%BB%95%E6%A7%98%E3%83%A1%E3%83%A2)

## 如何阅读 ukadoc

侧边栏中的文章按类别分别介绍以下内容。

- **文件结构**: 介绍构成各类伺か (Ukagaka)相关内容的文件及其目录结构。

  如果想了解需要或可以使用哪些文件的整体情况，可以参考此类文章。

- **配置文件**: 介绍各类伺か (Ukagaka)相关内容所用配置文件的具体描述内容。

  编写各配置文件时可以参考。文档也尽可能提供了示例。

- **Sakura Script**: 介绍作为 ghost 动作指令的“Sakura Script”中的各条命令。

  如果想了解有哪些可用命令，以及在使用时，可以参考此类文章。

- **事件**: 分别介绍 baseware 通知 SHIORI 和 PLUGIN 等的事件 ID。

  制作 ghost、PLUGIN、SHIORI 等时，如果想了解各事件及其 Reference，可以参考此类文章。

- **规格**: 汇总各类伺か (Ukagaka)相关内容的各种规格。

  这些信息主要与 SHIORI、SAORI 和 baseware 等系统核心部分有关。

- **HowTo**: 介绍制作各类伺か (Ukagaka)相关内容的基本方法。

  不过，由于实际上难以涵盖针对各种具体情况的技巧，如需更具体的信息，也请尝试查找外部网站。

- **其他**: 关于 SSP 等 baseware 规格的其他笔记和补充文章。

## 目次

### 文件结构

- [整体结构](manual/directory.md)
- [ghost](manual/ghost.md)
- [shell](manual/shell.md)
- [owner draw 菜单](manual/owner-draw-menu.md)
- [安装](manual/install.md)
- [network update](manual/update.md)
- [转换器](manual/translator.md)
- [balloon](manual/balloon.md)

### 配置文件

- Ghost
  - [descript.txt](descript/ghost/index.md)
- Shell
  - [descript.txt](descript/shell/index.md)
  - [surfaces.txt](descript/shell-surfaces/index.md)
  - [surfacetable.txt](descript/shell-surfacetable/index.md)
- Balloon
  - [descript.txt](descript/balloon/index.md)
  - [balloon(s/k)\*s.txt](descript/balloon/balloonsoption/index.md)
- Plugin
  - [descript.txt](descript/plugin/index.md)
- Headline
  - [descript.txt](descript/headline/index.md)
- Install/Update
  - [install.txt](descript/install/index.md)
  - [delete.txt](descript/install/delete.txt/index.md)
  - [developer_options.txt](descript/install/developer_options.txt/index.md)
  - [updates2.dau/updates.txt](spec/update-file/index.md)

### Sakura Script

- [SAKURA Script](list/sakura-script/index.md)
- [Property System](list/propertysystem/index.md)

### 事件

- SHIORI
  - [SHIORI Event](list/shiori-event/index.md)
  - [SHIORI Event（外部）](list/shiori-event-ex/index.md)
  - [SHIORI Resource](list/shiori-resource/index.md)
- PLUGIN
  - [PLUGIN Event](list/plugin-event/index.md)

### 规格

- [SHIORI/3.0](spec/shiori3/index.md)
- [SSTP/1.x](spec/sstp/index.md)
- [SAORI/1.0（外部网站）](http://www.boreas.dti.ne.jp/~sdn/saori.html)
- [SAORI over DirectSSTP](spec/saori-ex/index.md)
- [PLUGIN/2.0](spec/plugin.md)
- [HEADLINE/2.0](spec/headline.md)
- [DLL](spec/dll.md)
- [FMO/Mutex](spec/fmo-mutex/index.md)
- [Web相关](spec/web/index.md)
- [metainfo-standard（外部网站）](https://ukatech.shillest.net/metainfo-standard/)
- [规格笔记（外部网站）](http://emily.shillest.net/specwiki/index.php?%E4%BB%95%E6%A7%98%E3%83%A1%E3%83%A2)

### HowTo

- [创建发布用文件](dev/nar.md)
- [支持 network update](dev/update.md)
- [创建 shell](dev/shell.md)
- [配置 dressup](dev/bind.md)
- [配置 owner draw 菜单](dev/ownerdraw.md)
- [解决错误消息](dev/shell-error.md)

### 其他

- [补充: 什么是 SHIORI Event](memo/shiori-event.md)
- [笔记](memo/memo.md)
