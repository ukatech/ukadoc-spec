# UKADOC 首頁

## 關於 ukadoc

本文件集由彙整伺か (Ukagaka) 相關規格文件的 [UKADOC project](https://github.com/ukatech/ukadoc-spec) 編輯。

*關於 [SSP](http://ssp.shillest.net/) 的文件以此處的文件作為官方文件*。

如需指出錯誤、提出問題、意見或需求，或提供資訊，請至[ばぐとら研究所ToDo](http://ssp.shillest.net/bts/?project=misc&action=top)。

如果想提議新增或修改規格及事件，但不熟悉 GitHub 或 git 的操作，則不必建立 pull request。只要在[ばぐとら研究所ToDo](http://ssp.shillest.net/bts/?project=misc&action=top)或 [GitHub Issue](https://github.com/ukatech/ukadoc-spec/issues) 中詳細說明，我們就會處理。

管理員: [UKADOC Project](https://github.com/ukatech/ukadoc-spec)

供連結使用的橫幅:

![ukadoc 橫幅](assets/image/ukadoc_banner1.png)

本網站的文章可依照[創用 CC 姓名標示 4.0 國際（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.ja)授權使用。不限於製作 ghost，歡迎自由引用、轉載及改作。使用時請以「原作者署名」標示本專案（UKADOC project）的名稱，或提供本網站的連結。

> 為了離線閱讀，本站提供包含 HTML、CSS、JS 和所有圖片的封存檔 [ukadoc-spec-offline.zip](https://ukatech.shillest.net/ukadoc-spec/ukadoc-spec-offline.zip)。解壓縮後可從 `ukadoc-spec/index.html` 開始閱讀。
>
> 本站提供供 AI 代理程式使用的查找指南 [llms.txt](https://ukatech.shillest.net/ukadoc-spec/llms.txt)。各頁面的 Markdown 原稿可透過與儲存庫相同路徑的 `.md` 取得（例: `https://ukatech.shillest.net/ukadoc-spec/manual/ghost.md`）。

## 適用版本

- [SSP](http://ssp.shillest.net/) 最新版（官方規格文件）
- [MATERIA](http://usada.sakura.vg/) period 583
- [CROW](http://crow.aqrs.jp/) ver0.5.2（開發版）
- [ninix-kagari](http://github.com/Tatakinov/ninix-kagari) 最新版

## 外部連結

- [伺か (Ukagaka) 開發資訊搜尋](http://ukadev.shillest.net/)
- [SSP 啟動選項（SSP 說明）](https://ukatech.shillest.net/ukadoc-ssp/functions/option/)
- [伺か (Ukagaka) 官方規格文件](http://usada.sakura.vg/contents/specification.html)
- [CROW・SSP 規格文件](http://crow.aqrs.jp/reference/all/)
- [大八州.NET 非官方規格文件](http://www.ooyashima.net/db/)
- [駄でべwiki 規格筆記](http://emily.shillest.net/specwiki/index.php?%E4%BB%95%E6%A7%98%E3%83%A1%E3%83%A2)

## 如何閱讀 ukadoc

側邊欄中的文章依類別分別涵蓋以下內容。

- **檔案結構**: 說明構成各種伺か (Ukagaka) 相關內容的檔案及目錄結構。

  想要掌握需要哪些檔案、可以使用哪些檔案的整體概況時，可參閱此處。

- **設定檔**: 說明各種伺か (Ukagaka) 相關內容所使用的個別設定檔及其記述內容。

  編寫各設定檔時可參閱此處。文件也盡可能提供範例。

- **Sakura Script**: 說明用於指示 ghost 動作的「Sakura Script」各項指令。

  可參閱此處，瞭解有哪些可用的指令及其用法。

- **事件**: 分別說明 baseware 通知 SHIORI、PLUGIN 等對象的事件 ID。

  製作 ghost、PLUGIN、SHIORI 等內容時，若想瞭解個別事件及其 Reference，可參閱此處。

- **規格**: 彙整各種伺か (Ukagaka) 相關內容的規格。

  這些資訊主要與 SHIORI、SAORI、baseware 等系統核心部分有關。

- **HowTo**: 介紹建立各種伺か (Ukagaka) 相關內容的基本方法。

  但實際上難以涵蓋各種個別情況的技巧；若需要更具體的資訊，也請搜尋外部網站。

- **其他**: 其他關於 SSP 等 baseware 規格的筆記及補充文章。

## 目次

### 檔案結構

- [整體結構](manual/directory.md)
- [ghost](manual/ghost.md)
- [shell](manual/shell.md)
- [owner draw 選單](manual/owner-draw-menu.md)
- [安裝](manual/install.md)
- [network update](manual/update.md)
- [轉譯器](manual/translator.md)
- [balloon](manual/balloon.md)

### 設定檔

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

### 規格

- [SHIORI/3.0](spec/shiori3/index.md)
- [SSTP/1.x](spec/sstp/index.md)
- [SAORI/1.0（外部網站）](http://www.boreas.dti.ne.jp/~sdn/saori.html)
- [SAORI over DirectSSTP](spec/saori-ex/index.md)
- [PLUGIN/2.0](spec/plugin.md)
- [HEADLINE/2.0](spec/headline.md)
- [DLL](spec/dll.md)
- [FMO/Mutex](spec/fmo-mutex/index.md)
- [Web 相關](spec/web/index.md)
- [metainfo-standard（外部網站）](https://ukatech.shillest.net/metainfo-standard/)
- [規格筆記（外部網站）](http://emily.shillest.net/specwiki/index.php?%E4%BB%95%E6%A7%98%E3%83%A1%E3%83%A2)

### HowTo

- [建立發布用檔案](dev/nar.md)
- [支援 network update](dev/update.md)
- [建立 shell](dev/shell.md)
- [設定 dressup](dev/bind.md)
- [設定 owner draw 選單](dev/ownerdraw.md)
- [排除錯誤訊息](dev/shell-error.md)

### 其他

- [補充: 什麼是 SHIORI Event](memo/shiori-event.md)
- [筆記](memo/memo.md)
