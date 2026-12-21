# シェル情報

**カテゴリ:** プロパティシステム \> 型

シェル1つの情報。対象になるのは、現在のゴーストのシェルである。

## 対象の指定

| 書き方 | 例 | 指す対象 |
|---|---|---|
| [currentghost.shelllist(シェル名/パス)](../currentghost.shelllist.md) | `currentghost.shelllist(master).name` | 名前などが一致するシェル |
| [currentghost.shelllist.index(ID)](../currentghost.shelllist.index-ID.md) | `currentghost.shelllist.index(0).name` | リストのID番目のシェル |
| [currentghost.shelllist.current](../currentghost.shelllist.current.md) | `currentghost.shelllist.current.name` | 現在のシェル |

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
| [sakuraname](../general-property/sakuraname.md) | シェルのdescript.txtに書かれた本体側の名前 |
| [keroname](../general-property/keroname.md) | シェルのdescript.txtに書かれた相方側の名前 |
| [menu](../general-property/menu.md) | シェル変更メニューでの非表示状態。*\[SET有効\]* |
