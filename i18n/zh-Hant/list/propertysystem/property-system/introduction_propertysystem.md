# 屬性系統

## 概要

屬性系統是一種機制，讓 ghost 可以存取並讀寫 baseware 執行期間保存的各種參數。

- [參考：CROW 測試項目資料](http://crow.aqrs.jp/devtest.html)

## 屬性名稱的寫法

`currentghost.name`表示目前 ghost 的名稱。前半部的`currentghost`是對象（目前的 ghost），後半部的`name`是要取得的內容（名稱），兩者以`.`連接。

本頁將對象的種類稱為「型別」。相同型別的對象，即使指定方式不同，後半部也可以使用相同的屬性名稱。例如`ghostlist(Emily/Phase4.5)`也指向 ghost，因此可以寫成`ghostlist(Emily/Phase4.5).name`。

| 型別 | 指定對象的寫法範例 | 加上屬性名稱的範例 |
|---|---|---|
| [Ghost 資訊](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [Shell 資訊](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [Balloon 資訊](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [Headline 資訊](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [Plugin 資訊](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [螢幕資訊](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [使用率資訊](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |

`index(ID)`和`scope(ID)`的 ID，以及`index(順位)`的順位，都是從 0 開始的編號。標示為`汎用プロパティ名`的部分，應填入[通用屬性名稱](general-property/index.md)清單中的名稱。

### 常用屬性

| 要取得的內容 | 屬性名稱 |
|---|---|
| 目前 ghost 的名稱 | `currentghost.name` |
| 目前 ghost 的主角色名稱 | `currentghost.sakuraname` |
| 目前 ghost 的搭檔角色名稱 | `currentghost.keroname` |
| 目前 shell 的名稱 | `currentghost.shelllist.current.name` |
| 目前 balloon 的名稱 | `currentghost.balloon.name` |
| 主角色目前顯示的 surface ID | `currentghost.scope(0).surface.num` |
| 目前 ghost 的狀態（SHIORI Status 標頭） | `currentghost.status` |
| 已安裝的 ghost 數量 | `ghostlist.count` |
| baseware 的版本 | `baseware.version` |

## 記述例

使用屬性系統有環境變數和一般標籤兩種方法。<br />
另請分別參閱 Sakura Script 及環境變數的屬性系統項目。

- **[%property\[屬性名稱\]](../../sakura-script/environment-variable/pct-property.md)**: 以環境變數參照屬性並嵌入其值。<br />
  用於直接顯示值的情況。<br />
  以下範例在原處嵌入（顯示）baseware 的名稱和版本。

  ```
  %property[baseware.name] ver,%property[baseware.version]
  ```

- **[`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md)**: 透過 Sakura Script 標籤觸發任意名稱的 SHIORI Event，並透過其 Reference 取得屬性。<br />
  用於希望 SHIORI 根據屬性執行動作的情況。<br />
  以下範例觸發 ID 為「OnGetSakuraName」的 SHIORI Event，並以其 reference0 通知 ghost「Emily/Phase4.5」的搭檔角色名稱（Teddy）。

  ```
  \![get,property,OnGetSakuraName,ghostlist(Emily/Phase4.5).keroname]
  ```

- **[`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md)**: 透過 Sakura Script 標籤改寫屬性。<br />
  並非所有屬性都允許寫入，但本頁項目中標示為 *\[SET有効\]* 的屬性可以這種方式操作。<br />
  以下範例將 shell「ULTIMATE FORM」從 owner draw 選單的 shell 切換選單中隱藏。

  ```
  \![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
  ```
