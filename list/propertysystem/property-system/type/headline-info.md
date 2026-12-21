# ヘッドライン情報

**カテゴリ:** プロパティシステム \> 型

ヘッドライン1つの情報。

## 対象の指定

| 書き方 | 例 | 指す対象 |
|---|---|---|
| [headlinelist(ヘッドライン名/パス)](../headlinelist.md) | `headlinelist(ヘッドライン名).name` | インストールされているヘッドラインのうち、名前などが一致するもの |
| [headlinelist.index(ID)](../headlinelist.index-ID.md) | `headlinelist.index(0).name` | インストールされているヘッドラインのID番目 |
| [history.headline(ヘッドライン名/パス)](../history.headline.md) | `history.headline(ヘッドライン名).name` | 最近使ったヘッドラインのうち、名前などが一致するもの |
| [history.headline.index(ID)](../history.headline.index-ID.md) | `history.headline.index(0).name` | 最近使ったヘッドラインのID番目 |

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
| [url](../general-property/url.md) | 読み込み先のURL |
| [openurl](../general-property/openurl.md) | サイトを開くときのURL |
