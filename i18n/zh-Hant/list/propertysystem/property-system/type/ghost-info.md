# Ghost 資訊

**カテゴリ:** 屬性系統 \> 型別

單一 ghost 的資訊。「指定對象」中的所有寫法，後面都可以接上相同的屬性名稱。

## 指定對象

| 寫法 | 範例 | 指向的對象 |
|---|---|---|
| [currentghost](../currentghost.md) | `currentghost.name` | 目前的 ghost |
| [ghostlist(ghost 名稱/本體側名稱/路徑)](../ghostlist.md) | `ghostlist(Emily/Phase4.5).name` | 已安裝的 ghost 中，名稱等資訊相符的項目 |
| [ghostlist.index(ID)](../ghostlist.index-ID.md) | `ghostlist.index(0).name` | 已安裝的 ghost 中，ID 所指定的項目 |
| [ghostlist.current](../ghostlist.current.md) | `ghostlist.current.name` | 目前的 ghost |
| [activeghostlist(ghost 名稱/本體側名稱/路徑)](../activeghostlist.md) | `activeghostlist(Emily/Phase4.5).name` | 執行中的 ghost 中，名稱等資訊相符的項目 |
| [activeghostlist.index(ID)](../activeghostlist.index-ID.md) | `activeghostlist.index(0).name` | 執行中的 ghost 中，ID 所指定的項目 |
| [activeghostlist.current](../activeghostlist.current.md) | `activeghostlist.current.name` | 目前的 ghost |
| [history.ghost(ghost 名稱/路徑)](../history.ghost.md) | `history.ghost(Emily/Phase4.5).name` | 最近使用的 ghost 中，名稱等資訊相符的項目 |
| [history.ghost.index(ID)](../history.ghost.index-ID.md) | `history.ghost.index(0).name` | 最近使用的 ghost 中，ID 所指定的項目 |

ID 從 0 開始。項目數可透過 [ghostlist.count](../ghostlist.count.md)、[activeghostlist.count](../activeghostlist.count.md)、[history.ghost.count](../history.ghost.count.md) 取得。

## 隨時可取得的資訊

| 屬性名稱 | 內容 |
|---|---|
| [name](../general-property/name.md) | 名稱 |
| [sakuraname](../general-property/sakuraname.md) | 本體側的名稱 |
| [keroname](../general-property/keroname.md) | 搭檔側的名稱 |
| [craftmanw](../general-property/craftmanw.md) | 作者名稱 |
| [craftmanurl](../general-property/craftmanurl.md) | 發布網址 |
| [path](../general-property/path.md) | 路徑 |
| [thumbnail](../general-property/thumbnail.md) | 縮圖 |
| [update_result](../general-property/update_result.md) | 更新結果 |
| [update_time](../general-property/update_time.md) | 更新時間 |
| [install_time](../general-property/install_time.md) | 安裝日期與時間 |
| [firstboot_time](../general-property/firstboot_time.md) | 首次啟動的日期與時間 |
| [lastboot_time](../general-property/lastboot_time.md) | 最後啟動的日期與時間 |
| [homeurl](../general-property/homeurl.md) | homeurl |
| [metainfo](../general-property/metainfo.md) | descript.txt 的 metainfo |
| [githubrepo](../general-property/githubrepo.md) | descript.txt 的 githubrepo |
| [uuid_base](../general-property/uuid_base.md) | descript.txt 的 uuid_base |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | 清單中的位置 |
| [icon](../ghostlist-.icon.md) | 圖示路徑 |
| [recommended.balloon.name](../general-property/recommended.balloon.name.md) | descript.txt 的 recommended.balloon |
| [recommended.balloon.path](../general-property/recommended.balloon.path.md) | descript.txt 的 recommended.balloon.path |
| [recommended.balloon.forceupdate](../general-property/recommended.balloon.forceupdate.md) | descript.txt 的 recommended.balloon.forceupdate |
| [shiori.變數名稱](../general-property/shiori.md) | SHIORI 的變數（僅限 CROW） |

## 僅能從執行中的 ghost 取得的資訊

表中的範例使用 `currentghost`。其他寫法如 `activeghostlist(Emily/Phase4.5).scope(0).surface.num`，只要指定的 ghost 正在執行，也能取得資訊。若未執行，則取得失敗。

| 屬性名稱 | 範例 | 內容 |
|---|---|---|
| [status](../currentghost.status.md) | `currentghost.status` | 執行狀態 |
| [username](../general-property/username.md) | `currentghost.username` | 對使用者的稱呼 |
| [scope.count](../currentghost.scope.count.md) | `currentghost.scope.count` | 有效的最大角色數 |
| [scope(ID).surface.num](../currentghost.scope-ID-.surface.num.md) | `currentghost.scope(0).surface.num` | surface ID |
| [scope(ID).x](../currentghost.scope-ID-.x.md)、[scope(ID).y](../currentghost.scope-ID-.y.md) | `currentghost.scope(0).x` | surface 基準點的座標 |
| [scope(ID).rect](../currentghost.scope-ID-.rect.md) | `currentghost.scope(0).rect` | surface 的矩形座標 |
| [scope(ID).name](../currentghost.scope-ID-.name.md) | `currentghost.scope(0).name` | 角色名稱 |
| scope(ID).currentmonitor | `currentghost.scope(0).currentmonitor.work` | 顯示所在螢幕的[螢幕資訊](monitor-info.md) |
| shelllist | `currentghost.shelllist.current.name` | [Shell 資訊](shell-info.md) |
| balloon | `currentghost.balloon.name` | 使用中 balloon 的[Balloon 資訊](balloon-info.md) |
| [balloon.scope(ID).validwidth](../currentghost.balloon.scope-ID-.validwidth.md)等 | `currentghost.balloon.scope(0).validwidth` | 顯示中 balloon 的狀態 |
| [mousecursor](../currentghost.mousecursor.md) | `currentghost.mousecursor` | 滑鼠游標 |
| [sakura.bind.menu](../general-property/sakura.bind.menu.md)等 | `currentghost.sakura.bind.menu` | dressup 選單的隱藏狀態 |
| [seriko.surfacelist.all](../currentghost.seriko.surfacelist.all.md)等 | `currentghost.seriko.surfacelist.all` | surface 清單、游標與工具提示的定義等 |
| [sound](../currentghost.sound.md) | `currentghost.sound.index(0).name` | 管理中的媒體資訊 |
| [ext.擴充屬性名稱](../activeghostlist-.ext.md) | `activeghostlist(Emily/Phase4.5).ext.拡張プロパティ名` | ghost 自行定義的擴充屬性 |

*\[SET 有效\]*的屬性即使使用 `currentghost` 以外的寫法，只要指定的 ghost 正在執行就能寫入（`history.ghost` 除外）。<br />
在 SSP 2.9.52 以前，即使使用 `ghostlist(Emily/Phase4.5)` 等寫法指定其他 ghost，仍會寫入執行腳本的 ghost。
