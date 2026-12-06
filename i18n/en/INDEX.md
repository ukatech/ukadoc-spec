# UKADOC home page

## About ukadoc

This is a collection of documents edited by the [UKADOC project](https://github.com/ukatech/ukadoc-spec), which brings together specifications related to Ukagaka.

*The documents here are treated as official documentation for [SSP](http://ssp.shillest.net/).*

Please report errors, questions, opinions, requests, and other information to [Bugtra Laboratory ToDo](http://ssp.shillest.net/bts/?project=misc&action=top).

If you want to propose additions or changes to specifications or events but are unfamiliar with GitHub or git, you do not need to create a pull request. Post the details to [Bugtra Laboratory ToDo](http://ssp.shillest.net/bts/?project=misc&action=top) or a [GitHub Issue](https://github.com/ukatech/ukadoc-spec/issues), and we will address them.

Administrator: [UKADOC Project](https://github.com/ukatech/ukadoc-spec)

Banner for linking to this site:

![ukadoc banner](assets/image/ukadoc_banner1.png)

The text on this site is available under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.ja). You are free to quote, reproduce, and modify it for any purpose, including ghost development. When doing so, credit the original author by including the name of this project (UKADOC project) or a link to this site.

> For offline reading, [ukadoc-spec-offline.zip](https://ukatech.shillest.net/ukadoc-spec/ukadoc-spec-offline.zip) contains the site's HTML, CSS, JS, and images. Open `ukadoc-spec/index.html` after extracting it.
>
> For AI agents, [llms.txt](https://ukatech.shillest.net/ukadoc-spec/llms.txt) provides guidance on finding information. The Markdown source for each page is available at the same path as in the repository, with the `.md` extension (e.g., `https://ukatech.shillest.net/ukadoc-spec/manual/ghost.md`).

## Supported versions

- [SSP](http://ssp.shillest.net/) latest version (official specification)
- [MATERIA](http://usada.sakura.vg/) period 583
- [CROW](http://crow.aqrs.jp/) ver0.5.2 (development version)
- [ninix-kagari](http://github.com/Tatakinov/ninix-kagari) latest version

## External links

- [Ukagaka development information search](http://ukadev.shillest.net/)
- [SSP startup options (SSP help)](https://ukatech.shillest.net/ukadoc-ssp/functions/option/)
- [Ukagaka official specification](http://usada.sakura.vg/contents/specification.html)
- [CROW and SSP specifications](http://crow.aqrs.jp/reference/all/)
- [Ooyashima.NET unofficial specification](http://www.ooyashima.net/db/)
- [Dadebe wiki specification notes](http://emily.shillest.net/specwiki/index.php?%E4%BB%95%E6%A7%98%E3%83%A1%E3%83%A2)

## How to use ukadoc

The articles in the sidebar cover the following topics by category.

- **File structure**: Descriptions of the files and directory structures that make up Ukagaka-related content.

  Refer to this section for an overview of which files are required or available.

- **Configuration files**: Descriptions of the contents of individual configuration files used by Ukagaka-related content.

  Refer to this section when writing each configuration file. Examples are provided wherever possible.

- **Sakura Script**: Descriptions of the individual Sakura Script commands used to control ghost behavior.

  Refer to this section to learn which commands are available and how to use them.

- **Events**: Descriptions of individual event IDs that baseware sends to SHIORI, PLUGIN, and other components.

  Refer to this section when developing ghosts, PLUGINs, or SHIORIs and looking for information about individual events and their References.

- **Specifications**: A collection of specifications related to Ukagaka content.

  This section primarily covers core system components such as SHIORI, SAORI, and baseware.

- **HowTo**: Introductions to the basic methods of creating Ukagaka-related content.

  It is not practical to cover tips for every individual case, so consult external sites if you need more specific information.

- **Other**: Notes and supplementary articles about the specifications of baseware such as SSP.

## 目次

### File structure

- [Overall structure](manual/directory.md)
- [Ghost](manual/ghost.md)
- [Shell](manual/shell.md)
- [Owner draw menu](manual/owner-draw-menu.md)
- [Installation](manual/install.md)
- [Network update](manual/update.md)
- [Translator](manual/translator.md)
- [Balloon](manual/balloon.md)

### Configuration files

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

### Events

- SHIORI
  - [SHIORI Event](list/shiori-event/index.md)
  - [SHIORI Event (external)](list/shiori-event-ex/index.md)
  - [SHIORI Resource](list/shiori-resource/index.md)
- PLUGIN
  - [PLUGIN Event](list/plugin-event/index.md)

### Specifications

- [SHIORI/3.0](spec/shiori3/index.md)
- [SSTP/1.x](spec/sstp/index.md)
- [SAORI/1.0 (external site)](http://www.boreas.dti.ne.jp/~sdn/saori.html)
- [SAORI over DirectSSTP](spec/saori-ex/index.md)
- [PLUGIN/2.0](spec/plugin.md)
- [HEADLINE/2.0](spec/headline.md)
- [DLL](spec/dll.md)
- [FMO/Mutex](spec/fmo-mutex/index.md)
- [Web-related specifications](spec/web/index.md)
- [metainfo-standard (external site)](https://ukatech.shillest.net/metainfo-standard/)
- [Specification notes (external site)](http://emily.shillest.net/specwiki/index.php?%E4%BB%95%E6%A7%98%E3%83%A1%E3%83%A2)

### HowTo

- [Creating distribution files](dev/nar.md)
- [Supporting network updates](dev/update.md)
- [Creating a shell](dev/shell.md)
- [Configuring dressup](dev/bind.md)
- [Configuring owner draw menus](dev/ownerdraw.md)
- [Resolving error messages](dev/shell-error.md)

### Other

- [Supplement: What is a SHIORI Event?](memo/shiori-event.md)
- [Notes](memo/memo.md)
