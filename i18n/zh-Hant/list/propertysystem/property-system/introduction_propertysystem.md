# 屬性系統

## 概要

屬性系統是一種讓 ghost 存取並讀寫 baseware 執行期間所保有的各種參數的機制。ghost 的名稱、顯示中的 surface ID、作業系統資訊等，都以 `currentghost.name` 這類「屬性名稱」指定。

![ghost 讀寫 baseware 所保有的資訊，並以屬性名稱指定要存取的資訊](../../../assets/image/property-overview.svg)

屬性名稱的寫法類似程式語言 Delphi 的屬性。就像 Delphi 使用 `.` 串接 `Screen.Monitors[0].Width` 以指定值一樣，這裡寫作 `system.monitor.index(0).rect`。即使不熟悉 Delphi，只要參考以下說明即可使用。

- [參考：CROW 測試項目資料](http://crow.aqrs.jp/devtest.html)

## 使用方法

依照目的，選用以下 3 種方法。

| 目的 | 寫法 |
|---|---|
| 直接顯示值 | [%property\[屬性名稱\]](../../sakura-script/environment-variable/pct-property.md) |
| 以 SHIORI 接收值，用於判斷或計算 | [`\![get,property,イベント名,プロパティ名]`](../../sakura-script/property-system-operation/bang-get-property.md) |
| 修改值 | [`\![set,property,プロパティ名,値]`](../../sakura-script/property-system-operation/bang-set-property.md) |

以下範例假設目前的 ghost 為「Emily/Phase4.5」（本體側的名稱為 Emily，搭檔側的名稱為 Teddy）。

### 顯示值

在腳本中寫入 `%property[プロパティ名]`，該部分就會被替換為值。

```sakurascript
\0私は%property[currentghost.sakuraname]です。\e
```

![寫入 %property\[currentghost.sakuraname\] 的部分會被替換為 Emily，並顯示「私はEmilyです。」](../../../assets/image/property-embed.svg)

### 以 SHIORI 接收值

執行 `\![get,property,イベント名,プロパティ名]` 時，會觸發指定名稱的 SHIORI Event，並將值放入其 Reference0。事件名稱可自行決定。

```sakurascript
\![get,property,OnGetKeroName,currentghost.keroname]
```

![依序執行腳本、取得值、觸發 OnGetKeroName 事件，再回傳回應腳本](../../../assets/image/property-get.svg)

此範例中，`OnGetKeroName` 的 Reference0 會是 `Teddy`。在 SHIORI 端預先撰寫 `OnGetKeroName` 的處理，並回傳使用接收值的腳本。<br />
以 `,` 分隔並列出多個屬性名稱時，值會依序放入 Reference0、Reference1、……。

### 修改值

使用 `\![set,property,プロパティ名,値]` 修改值。只有說明中標示 *\[SET有效\]* 的屬性可以修改。

```sakurascript
\![set,property,currentghost.shelllist(ULTIMATE FORM).menu,hidden]
```

![執行前 shell 選單中列有 master 和 ULTIMATE FORM，執行後則不再顯示 ULTIMATE FORM](../../../assets/image/property-set.svg)

此範例會將 shell「ULTIMATE FORM」從 owner draw 選單的 shell 切換選單中隱藏。

## 常用屬性

| 要取得的資訊 | 屬性名稱 |
|---|---|
| 目前的 ghost 名稱 | `currentghost.name` |
| 目前 ghost 的本體側名稱 | `currentghost.sakuraname` |
| 目前 ghost 的搭檔側名稱 | `currentghost.keroname` |
| 目前的 shell 名稱 | `currentghost.shelllist.current.name` |
| 目前的 balloon 名稱 | `currentghost.balloon.name` |
| 本體側顯示的 surface ID | `currentghost.scope(0).surface.num` |
| 目前 ghost 的狀態（SHIORI Status 標頭） | `currentghost.status` |
| 已安裝的 ghost 數量 | `ghostlist.count` |
| baseware 的版本 | `baseware.version` |

## 屬性名稱的寫法

### 串接對象與內容

前半部寫入對象（哪一個），後半部寫入要取得的內容（什麼），並以 `.` 串接。

![currentghost.name 表示目前 ghost 的名稱，ghostlist(Emily/Phase4.5).name 表示 Emily/Phase4.5 的名稱](../../../assets/image/property-name.svg)

在以 `currentghost.汎用プロパティ名` 形式記載的項目中，`汎用プロパティ名` 不能直接照寫，而要替換為[通用屬性名稱](general-property/index.md)清單中的名稱。

### 從左側閱讀長名稱

即使 `.` 增加，讀法也相同，從左到右依序縮小對象範圍。

![currentghost.scope(0).surface.num 可讀作目前 ghost 的本體側 surface 的 ID](../../../assets/image/property-path.svg)

`scope(ID)` 的 ID 是角色編號，0 指本體側，1 指搭檔側，2 以後指其他角色。與畫面顯示內容的對應關係如下。

![畫面上的本體側、balloon、螢幕與讀取各自資訊的屬性名稱之間的對應關係](../../../assets/image/property-screen.svg)

### 從清單中選取

從 ghost 或 balloon 等清單中，以名稱或編號選取一個項目。像 `ghostlist(名前)` 這樣直接接上括號可依名稱選取，寫成 `ghostlist.index(番号)` 則可依編號選取。編號從 0 開始。

![ghostlist、activeghostlist、history.ghost 三個清單。同一個 ghost 的編號也會因清單而異](../../../assets/image/property-list.svg)

圖中的 ghost 排列僅為範例。項目數量可使用 `ghostlist.count` 這類 `count` 取得。

### 型別

「型別」是指對象的種類，包括 ghost、shell、balloon、螢幕等。屬性名稱的後半部可以寫入什麼，由此種類決定。

可以想像成欄位固定的表單。ghost 用表單有「搭檔側名稱」欄位，balloon 用表單則沒有。欄位名稱相當於屬性名稱，表單種類相當於型別。無法取得表單中不存在的欄位值。

![Ghost 資訊有 keroname 欄位，Balloon 資訊則沒有。螢幕資訊甚至沒有 name 欄位](../../../assets/image/property-type-card.svg)

圖中僅列出部分欄位。從下表開啟各型別的頁面即可查看所有欄位。

#### 寫法不同，種類相同則可用相同屬性

無論將目前的 ghost 寫成 `currentghost`，或依名稱選取並寫成 `ghostlist(Emily/Phase4.5)`，指的都是 ghost。因為型別相同，後面可以接的屬性名稱也相同。

![currentghost、ghostlist(Emily/Phase4.5)、activeghostlist.index(0) 都是 Ghost 資訊，可接上 name、craftmanw、sakuraname、keroname](../../../assets/image/property-type-same.svg)

不過，也有像顯示中的 surface ID 這類只有執行中的 ghost 才能取得的資訊。[Ghost 資訊](type/ghost-info.md)頁面將這兩類資訊分開列出。

#### 種類可能在中途改變

`currentghost` 是 ghost，但 `currentghost.balloon` 是「目前 ghost 使用的 balloon」，因此型別是 Balloon 資訊。即使以 `currentghost` 開頭，型別也不一定是 Ghost 資訊。從左側閱讀，依最後指向的對象判斷。

![currentghost 是 Ghost 資訊、currentghost.balloon 是 Balloon 資訊、currentghost.shelllist.current 是 Shell 資訊、currentghost.scope(0).currentmonitor 是螢幕資訊](../../../assets/image/property-type-change.svg)

#### 依型別尋找屬性名稱

確定要查詢的內容後，即可依下列順序組合屬性名稱。

![從 Balloon 資訊頁面選出對象 currentghost.balloon 和屬性名稱 craftmanw，串接成 currentghost.balloon.craftmanw](../../../assets/image/property-type-find.svg)

型別共有以下 7 種。也有像 `system.year` 或 `baseware.version` 這樣不必考慮型別、直接照寫即可的屬性。

| 型別 | 指定對象的寫法範例 | 加上屬性名稱的範例 |
|---|---|---|
| [Ghost 資訊](type/ghost-info.md) | `currentghost` / `ghostlist(ゴースト名)` / `activeghostlist.index(ID)` | `currentghost.sakuraname` |
| [Shell 資訊](type/shell-info.md) | `currentghost.shelllist.current` / `currentghost.shelllist(シェル名)` | `currentghost.shelllist.current.name` |
| [Balloon 資訊](type/balloon-info.md) | `currentghost.balloon` / `balloonlist(バルーン名)` | `currentghost.balloon.name` |
| [Headline 資訊](type/headline-info.md) | `headlinelist(ヘッドライン名)` | `headlinelist.index(0).name` |
| [Plugin 資訊](type/plugin-info.md) | `pluginlist(プラグイン名)` | `pluginlist.index(0).name` |
| [螢幕資訊](type/monitor-info.md) | `system.monitor.index(ID)` / `currentghost.scope(ID).currentmonitor` | `system.monitor.index(0).work` |
| [使用率資訊](type/rateofuse-info.md) | `rateofuselist(名前)` / `rateofuselist.index(順位)` | `rateofuselist.index(0).name` |
