# Balloon 資訊

**カテゴリ:** 屬性系統 \> 型別

單一 balloon 的資訊。

## 指定目標

| 寫法 | 範例 | 指向的目標 |
|---|---|---|
| [currentghost.balloon](../currentghost.balloon.md) | `currentghost.balloon.name` | 目前的 ghost 使用的 balloon |
| [balloonlist(バルーン名/パス)](../balloonlist.md) | `balloonlist(バルーン名).name` | 已安裝的 balloon 中，名稱等相符者 |
| [balloonlist.index(ID)](../balloonlist.index-ID.md) | `balloonlist.index(0).name` | 已安裝的 balloon 中，ID 對應的項目 |
| [history.balloon(バルーン名/パス)](../history.balloon.md) | `history.balloon(バルーン名).name` | 最近使用過的 balloon 中，名稱等相符者 |
| [history.balloon.index(ID)](../history.balloon.index-ID.md) | `history.balloon.index(0).name` | 最近使用過的 balloon 中，ID 對應的項目 |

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
| [recommended.ghost.name](../general-property/recommended.ghost.name.md) | descript.txt 的 recommended.ghost |
| [recommended.ghost.path](../general-property/recommended.ghost.path.md) | descript.txt 的 recommended.ghost.path |

顯示中的 balloon 大小與位置，可在 `currentghost.balloon` 後指定 scope 取得，例如 `currentghost.balloon.scope(0).validwidth`。無法透過 `balloonlist` 和 `history.balloon` 取得。
