# 屬性系統

## 概要

屬性系統是讓 ghost 存取並讀寫 baseware 執行期間所保存的各種參數的機制。ghost 名稱、顯示中的 surface ID、OS 資訊等，透過 `currentghost.name` 這類「屬性名稱」指定。

![ghost 讀寫 baseware 持有的資訊，以屬性名稱指定資訊](../../../assets/image/property-overview.svg)

屬性名稱的寫法仿照程式語言 Delphi 的屬性。就像在 Delphi 中以 `Screen.Monitors[0].Width` 這樣使用 `.` 連接來指定值一樣，可寫成 `system.monitor.index(0).rect`。即使不熟悉 Delphi，也能僅憑以下說明使用。

- [參考：CROW 測試項目資料](http://crow.aqrs.jp/devtest.html)

## 使用方法

依照目的選用以下3種方法。

| 目的 | 寫法 |
|---|---|
| 直接顯示值 | [%property\[屬性名稱\]](../../sakura-script/environment-variable/pct-property.md) |
| 在 SHIORI 接收值，用於判斷或計算 | [`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md) |
| 修改值 | [`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md) |

以下範例以「Emily/Phase4.5」為目前的 ghost（本體側名稱為 Emily，搭檔側名稱為 Teddy）。

### 顯示值

在腳本中寫入 `%property[プロパティ名]`，該部分便會被替換成值。

```sakurascript
\0私は%property[currentghost.sakuraname]です。\e
```

![寫入 %property\[currentghost.sakuraname\] 的部分被替換為 Emily，並顯示「我是 Emily。」](../../../assets/image/property-embed.svg)

### 在 SHIORI 接收值

執行 `\![get,property,イベント名,プロパティ名]` 後，會觸發指定名稱的 SHIORI Event，其 Reference0 中會帶入該值。事件名稱可以自由決定。

```sakurascript
\![get,property,OnGetKeroName,currentghost.keroname]
```

![依序執行腳本、取得值、觸發 OnGetKeroName 事件，並執行回應腳本](../../../assets/image/property-get.svg)

此範例中，`OnGetKeroName` 的 Reference0 會是 `Teddy`。在 SHIORI 側預先撰寫 `OnGetKeroName` 的處理，並回傳使用接收值的腳本。<br />
以 `,` 分隔並列出多個屬性名稱時，值會依序帶入 Reference0、Reference1、……。

### 修改值

使用 `\![set,property,プロパティ名,値]` 修改值。只有說明中標示 *\[SET有效\]* 的屬性可以修改。

```sakurascript
\![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
```

![執行前 shell 選單中並列 master 和 ULTIMATE FORM，執行後不再顯示 ULTIMATE FORM](../../../assets/image/property-set.svg)

此範例將 shell「ULTIMATE FORM」從 owner draw 選單的 shell 切換選單中隱藏。

## 常用屬性

| 要取得的資訊 | 屬性名稱 |
|---|---|
| 目前 ghost 的名稱 | `currentghost.name` |
| 目前 ghost 本體側的名稱 | `currentghost.sakuraname` |
| 目前 ghost 搭檔側的名稱 | `currentghost.keroname` |
| 目前 shell 的名稱 | `currentghost.shelllist.current.name` |
| 目前 balloon 的名稱 | `currentghost.balloon.name` |
| 本體側顯示的 surface ID | `currentghost.scope(0).surface.num` |
| 目前 ghost 的狀態（SHIORI Status 標頭） | `currentghost.status` |
| 已安裝的 ghost 數量 | `ghostlist.count` |
| baseware 的版本 | `baseware.version` |

## 屬性名稱的寫法

### 連接對象與內容

前半段寫對象（哪一個），後半段寫要取得的內容（什麼），並以 `.` 連接。

![currentghost.name 表示目前 ghost 的名稱，ghostlist(Emily/Phase4.5).name 表示 Emily/Phase4.5 的名稱](../../../assets/image/property-name.svg)

寫成 `currentghost.汎用プロパティ名` 的項目，其 `汎用プロパティ名` 不應直接照寫，而要替換成[通用屬性名稱](general-property/index.md)清單中的名稱。

### 長名稱從左往右讀

即使 `.` 增加，讀法也相同，從左到右依序縮小對象範圍。

![currentghost.scope(0).surface.num 讀作目前 ghost 的本體側的 surface 的 ID](../../../assets/image/property-path.svg)

`scope(ID)` 的 ID 是角色編號，0 指本體側，1 指搭檔側，2以後指其他角色。與畫面上顯示內容的對應關係如下。

![畫面上的本體側、balloon、螢幕與讀取各自資訊的屬性名稱之間的對應關係](../../../assets/image/property-screen.svg)

### 從清單中選取

從 ghost 或 balloon 等清單中，以名稱或編號選取一個項目。像 `ghostlist(名前)` 這樣直接接上括號可依名稱選取，寫成 `ghostlist.index(番号)` 則可依編號選取。編號從0開始。

![ghostlist、activeghostlist、history.ghost 這3個清單。即使是同一個 ghost，編號也會因清單而異](../../../assets/image/property-list.svg)

圖中的 ghost 排列僅為範例。項目數量可像 `ghostlist.count` 這樣使用 `count` 取得。

### 型別

本頁將對象的種類稱為「型別」。相同型別的對象，即使指定對象的寫法不同，後半段也能使用相同的屬性名稱。例如 `currentghost` 和 `ghostlist(Emily/Phase4.5)` 都指向 ghost，因此兩者後面都可接上 `name` 或 `keroname`。<br />
可使用的屬性名稱清單整理在各型別的頁面中。

| 型別 | 指定對象的寫法範例 | 加上屬性名稱的範例 |
|---|---|---|
| [Ghost 資訊](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [Shell 資訊](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [Balloon 資訊](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [Headline 資訊](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [Plugin 資訊](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [螢幕資訊](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [使用率資訊](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |
