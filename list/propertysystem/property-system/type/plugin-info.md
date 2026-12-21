# プラグイン情報

**カテゴリ:** プロパティシステム \> 型

プラグイン1つの情報。

## 対象の指定

| 書き方 | 例 | 指す対象 |
|---|---|---|
| [pluginlist(プラグイン名/パス/ID)](../pluginlist-ID.md) | `pluginlist(プラグイン名).name` | インストールされているプラグインのうち、名前などが一致するもの |
| [pluginlist.index(ID)](../pluginlist.index-ID.md) | `pluginlist.index(0).name` | インストールされているプラグインのID番目 |
| [history.plugin(プラグイン名/パス/ID)](../history.plugin-ID.md) | `history.plugin(プラグイン名).name` | 最近使ったプラグインのうち、名前などが一致するもの |
| [history.plugin.index(ID)](../history.plugin.index-ID.md) | `history.plugin.index(0).name` | 最近使ったプラグインのID番目 |

`index(ID)`のIDは0から始まるリスト内の位置である。`pluginlist(プラグイン名/パス/ID)`のIDはプラグインのdescript.txtの`id`である。

## 取得できるもの

| プロパティ名 | 内容 |
|---|---|
| [name](../general-property/name.md) | 名前 |
| [craftmanw](../general-property/craftmanw.md) | 作者名 |
| [craftmanurl](../general-property/craftmanurl.md) | 配布先URL |
| [path](../general-property/path.md) | パス |
| [thumbnail](../general-property/thumbnail.md) | サムネイル |
| [update_result](../general-property/update_result.md) | アップデートリザルト |
| [update_time](../general-property/update_time.md) | アップデート時間 |
| [install_time](../general-property/install_time.md) | インストールした日時 |
| [homeurl](../general-property/homeurl.md) | homeurl |
| [metainfo](../general-property/metainfo.md) | descript.txtのmetainfo |
| [githubrepo](../general-property/githubrepo.md) | descript.txtのgithubrepo |
| [uuid_base](../general-property/uuid_base.md) | descript.txtのuuid_base |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | リスト内の位置 |
| [id](../general-property/id.md) | descript.txtのid |
| [ext.拡張プロパティ名](../pluginlist-ID-.ext.md) | プラグインが独自に持つ拡張プロパティ |
