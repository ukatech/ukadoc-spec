# Plugin 資訊

**カテゴリ:** 屬性系統 \> 型別

單一 plugin 的資訊。

## 指定對象

| 寫法 | 範例 | 指向的對象 |
|---|---|---|
| [pluginlist(plugin 名稱/路徑/ID)](../pluginlist-ID.md) | `pluginlist(プラグイン名).name` | 已安裝的 plugin 中，名稱等資訊相符的項目 |
| [pluginlist.index(ID)](../pluginlist.index-ID.md) | `pluginlist.index(0).name` | 已安裝的 plugin 中，ID 所指定的項目 |
| [history.plugin(plugin 名稱/路徑/ID)](../history.plugin-ID.md) | `history.plugin(プラグイン名).name` | 最近使用的 plugin 中，名稱等資訊相符的項目 |
| [history.plugin.index(ID)](../history.plugin.index-ID.md) | `history.plugin.index(0).name` | 最近使用的 plugin 中，ID 所指定的項目 |

`index(ID)` 的 ID 是清單中從 0 開始的位置。`pluginlist(プラグイン名/パス/ID)` 的 ID 是 plugin 的 descript.txt 中的 `id`。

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
| [id](../general-property/id.md) | descript.txt 的 id |
| [ext.擴充屬性名稱](../pluginlist-ID-.ext.md) | plugin 自行定義的擴充屬性 |
