# Shell 資訊

**カテゴリ:** 屬性系統 \> 型別

單一 shell 的資訊。對象為目前 ghost 的 shell。

## 指定對象

| 寫法 | 範例 | 指定對象 |
|---|---|---|
| [currentghost.shelllist(shell 名稱/路徑)](../currentghost.shelllist.md) | `currentghost.shelllist(master).name` | 名稱等資訊相符的 shell |
| [currentghost.shelllist.index(ID)](../currentghost.shelllist.index-ID.md) | `currentghost.shelllist.index(0).name` | 清單中 ID 所指位置的 shell |
| [currentghost.shelllist.current](../currentghost.shelllist.current.md) | `currentghost.shelllist.current.name` | 目前的 shell |

ID 從 0 開始。

## 可取得的資訊

| 屬性名稱 | 內容 |
|---|---|
| [name](../general-property/name.md) | 名稱 |
| [craftmanw](../general-property/craftmanw.md) | 作者名稱 |
| [craftmanurl](../general-property/craftmanurl.md) | 發布網址 |
| [path](../general-property/path.md) | 路徑 |
| [thumbnail](../general-property/thumbnail.md) | 縮圖 |
| [update_result](../general-property/update_result.md) | 更新結果 |
| [update_time](../general-property/update_time.md) | 更新時間 |
| [install_time](../general-property/install_time.md) | 安裝日期與時間 |
| [homeurl](../general-property/homeurl.md) | homeurl |
| [metainfo](../general-property/metainfo.md) | descript.txt 的 metainfo |
| [githubrepo](../general-property/githubrepo.md) | descript.txt 的 githubrepo |
| [uuid_base](../general-property/uuid_base.md) | descript.txt 的 uuid_base |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | 清單中的位置 |
| [sakuraname](../general-property/sakuraname.md) | shell 的 descript.txt 中記載的本體側名稱 |
| [keroname](../general-property/keroname.md) | shell 的 descript.txt 中記載的搭檔側名稱 |
| [menu](../general-property/menu.md) | 在 shell 切換選單中的隱藏狀態。*\[SET 有效\]* |
