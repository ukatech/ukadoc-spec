# UKADOC 首页

## 关于 ukadoc

本文档集由汇集伺か (Ukagaka) 相关规范文档的[UKADOC project](https://github.com/ukatech/ukadoc-spec)编辑。

*本站文档被视为 [SSP](http://ssp.shillest.net/) 的官方文档*。

如需报告错误、提出问题、意见或需求，或提供信息，请前往[ばぐとら研究所ToDo](http://ssp.shillest.net/bts/?project=misc&action=top)。

如果想提议新增或修改规范和事件，但不熟悉 GitHub 或 git 的操作，无需创建拉取请求。只需在[ばぐとら研究所ToDo](http://ssp.shillest.net/bts/?project=misc&action=top)或 [GitHub Issue](https://github.com/ukatech/ukadoc-spec/issues) 中发布详细内容，我们就会处理。

管理员: [UKADOC Project](https://github.com/ukatech/ukadoc-spec)

用于链接的横幅:

![ukadoc 横幅](assets/image/ukadoc_banner1.png)

本站文章采用[知识共享 署名 4.0 国际（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)许可。不限于 ghost 制作，欢迎自由引用、转载和修改。使用时请以“原作者署名”的形式注明本项目名称（UKADOC project）或本站链接。

> 为方便离线阅读，本站提供了包含 HTML、CSS、JS 和全部图像的归档文件 [ukadoc-spec-offline.zip](https://ukatech.shillest.net/ukadoc-spec/ukadoc-spec-offline.zip)。解压后可从 `ukadoc-spec/index.html` 开始阅读。
>
> 为 AI 代理提供了查找指南 [llms.txt](https://ukatech.shillest.net/ukadoc-spec/llms.txt)。各页面的 Markdown 原稿可通过与仓库中相同路径的 `.md` 文件获取（例: `https://ukatech.shillest.net/ukadoc-spec/manual/ghost.md`）。

## 适用版本

- [SSP](http://ssp.shillest.net/) 最新版（官方规范文档）
- [MATERIA](http://usada.sakura.vg/) period 583
- [CROW](http://crow.aqrs.jp/) ver0.5.2（开发版）
- [ninix-kagari](http://github.com/Tatakinov/ninix-kagari) 最新版

## 外部链接

- [伺か (Ukagaka) 开发信息搜索](http://ukadev.shillest.net/)
- [SSP 启动选项（SSP 帮助）](https://ukatech.shillest.net/ukadoc-ssp/functions/option/)
- [伺か (Ukagaka) 官方规范文档](http://usada.sakura.vg/contents/specification.html)
- [CROW・SSP 规范文档](http://crow.aqrs.jp/reference/all/)
- [大八州.NET 非官方规范文档](http://www.ooyashima.net/db/)
- [駄でべwiki 规范备忘录](http://emily.shillest.net/specwiki/index.php?%E4%BB%95%E6%A7%98%E3%83%A1%E3%83%A2)

## ukadoc 阅读指南

侧边栏中的文章按类别分别介绍以下内容。

- **文件结构**: 介绍构成各类伺か (Ukagaka) 相关内容的文件及目录结构。

  可在需要了解哪些文件是必需的或可用的等总体情况时参考。

- **配置文件**: 介绍各类伺か (Ukagaka) 相关内容所用的各个配置文件的编写内容。

  可在编写各配置文件时参考。文档也尽可能提供了示例。

- **Sakura Script**: 介绍用于指示 ghost 动作的“Sakura Script”的各项命令。

  可用于了解有哪些命令，并在使用时参考。

- **事件**: 介绍 baseware 通知 SHIORI 或 PLUGIN 等的各个事件 ID。

  在制作 ghost、PLUGIN、SHIORI 等时，可参考此部分了解各个事件及其 Reference。

- **规范**: 汇总与各类伺か (Ukagaka) 相关内容有关的各种规范。

  主要是与 SHIORI、SAORI 和 baseware 等系统核心部分有关的信息。

- **HowTo**: 介绍创建各类伺か (Ukagaka) 相关内容的基本方法。

  但实际上很难涵盖针对各种具体情况的技巧，如需更具体的信息，请同时查找外部网站。

- **其他**: 关于 SSP 等 baseware 规范的备忘录和补充文章等。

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

### 规范

- [SHIORI/3.0](spec/shiori3/index.md)
- [SSTP/1.x](spec/sstp/index.md)
- [SAORI/1.0（外部网站）](http://www.boreas.dti.ne.jp/~sdn/saori.html)
- [SAORI over DirectSSTP](spec/saori-ex/index.md)
- [PLUGIN/2.0](spec/plugin.md)
- [HEADLINE/2.0](spec/headline.md)
- [DLL](spec/dll.md)
- [FMO/Mutex](spec/fmo-mutex/index.md)
- [Web 相关](spec/web/index.md)
- [metainfo-standard（外部网站）](https://github.com/ukatech/metainfo-standard)
- [规范备忘录（外部网站）](http://emily.shillest.net/specwiki/index.php?%E4%BB%95%E6%A7%98%E3%83%A1%E3%83%A2)

### HowTo

- [创建分发文件](dev/nar.md)
- [支持 network update](dev/update.md)
- [创建 shell](dev/shell.md)
- [设置 dressup](dev/bind.md)
- [设置 owner draw 菜单](dev/ownerdraw.md)
- [解决错误消息](dev/shell-error.md)

### 其他

- [补充: 什么是 SHIORI Event](memo/shiori-event.md)
- [备忘录](memo/memo.md)
