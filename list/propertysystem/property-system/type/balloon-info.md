# バルーン情報

**カテゴリ:** プロパティシステム \> 型

バルーン1つの情報。

## 対象の指定

| 書き方 | 例 | 指す対象 |
|---|---|---|
| [currentghost.balloon](../currentghost.balloon.md) | `currentghost.balloon.name` | 現在のゴーストが使っているバルーン |
| [balloonlist(バルーン名/パス)](../balloonlist.md) | `balloonlist(バルーン名).name` | インストールされているバルーンのうち、名前などが一致するもの |
| [balloonlist.index(ID)](../balloonlist.index-ID.md) | `balloonlist.index(0).name` | インストールされているバルーンのID番目 |
| [history.balloon(バルーン名/パス)](../history.balloon.md) | `history.balloon(バルーン名).name` | 最近使ったバルーンのうち、名前などが一致するもの |
| [history.balloon.index(ID)](../history.balloon.index-ID.md) | `history.balloon.index(0).name` | 最近使ったバルーンのID番目 |

IDは0から始まる。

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
| [recommended.ghost.name](../general-property/recommended.ghost.name.md) | descript.txtのrecommended.ghost |
| [recommended.ghost.path](../general-property/recommended.ghost.path.md) | descript.txtのrecommended.ghost.path |

表示中のバルーンの大きさや位置は、`currentghost.balloon.scope(0).validwidth`のように、`currentghost.balloon`の後ろにスコープを指定して取得する。`balloonlist`と`history.balloon`では取得できない。
