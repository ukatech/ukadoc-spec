# ゴースト情報

**カテゴリ:** プロパティシステム \> 型

ゴースト1体の情報。「対象の指定」のどの書き方でも、後ろに同じプロパティ名を付けられる。

## 対象の指定

| 書き方 | 例 | 指す対象 |
|---|---|---|
| [currentghost](../currentghost.md) | `currentghost.name` | 現在のゴースト |
| [ghostlist(ゴースト名/本体側名/パス)](../ghostlist.md) | `ghostlist(Emily/Phase4.5).name` | インストールされているゴーストのうち、名前などが一致するもの |
| [ghostlist.index(ID)](../ghostlist.index-ID.md) | `ghostlist.index(0).name` | インストールされているゴーストのID番目 |
| [ghostlist.current](../ghostlist.current.md) | `ghostlist.current.name` | 現在のゴースト |
| [activeghostlist(ゴースト名/本体側名/パス)](../activeghostlist.md) | `activeghostlist(Emily/Phase4.5).name` | 起動中のゴーストのうち、名前などが一致するもの |
| [activeghostlist.index(ID)](../activeghostlist.index-ID.md) | `activeghostlist.index(0).name` | 起動中のゴーストのID番目 |
| [activeghostlist.current](../activeghostlist.current.md) | `activeghostlist.current.name` | 現在のゴースト |
| [history.ghost(ゴースト名/パス)](../history.ghost.md) | `history.ghost(Emily/Phase4.5).name` | 最近使ったゴーストのうち、名前などが一致するもの |
| [history.ghost.index(ID)](../history.ghost.index-ID.md) | `history.ghost.index(0).name` | 最近使ったゴーストのID番目 |

IDは0から始まる。件数は[ghostlist.count](../ghostlist.count.md)、[activeghostlist.count](../activeghostlist.count.md)、[history.ghost.count](../history.ghost.count.md)で取得する。

## いつでも取得できるもの

| プロパティ名 | 内容 |
|---|---|
| [name](../general-property/name.md) | 名前 |
| [sakuraname](../general-property/sakuraname.md) | 本体側の名前 |
| [keroname](../general-property/keroname.md) | 相方側の名前 |
| [craftmanw](../general-property/craftmanw.md) | 作者名 |
| [craftmanurl](../general-property/craftmanurl.md) | 配布先URL |
| [path](../general-property/path.md) | パス |
| [thumbnail](../general-property/thumbnail.md) | サムネイル |
| [update_result](../general-property/update_result.md) | アップデートリザルト |
| [update_time](../general-property/update_time.md) | アップデート時間 |
| [install_time](../general-property/install_time.md) | インストールした日時 |
| [firstboot_time](../general-property/firstboot_time.md) | 初めて起動した日時 |
| [lastboot_time](../general-property/lastboot_time.md) | 最後に起動した日時 |
| [homeurl](../general-property/homeurl.md) | homeurl |
| [metainfo](../general-property/metainfo.md) | descript.txtのmetainfo |
| [githubrepo](../general-property/githubrepo.md) | descript.txtのgithubrepo |
| [uuid_base](../general-property/uuid_base.md) | descript.txtのuuid_base |
| [uuid](../general-property/uuid.md) | UUID |
| [index](../general-property/index-item.md) | リスト内の位置 |
| [icon](../ghostlist-.icon.md) | アイコンのパス |
| [recommended.balloon.name](../general-property/recommended.balloon.name.md) | descript.txtのrecommended.balloon |
| [recommended.balloon.path](../general-property/recommended.balloon.path.md) | descript.txtのrecommended.balloon.path |
| [recommended.balloon.forceupdate](../general-property/recommended.balloon.forceupdate.md) | descript.txtのrecommended.balloon.forceupdate |
| [shiori.変数名](../general-property/shiori.md) | SHIORIの変数（CROWのみ） |

## 起動中のゴーストだけで取得できるもの

表の例は`currentghost`で書いてある。`activeghostlist(Emily/Phase4.5).scope(0).surface.num`のように、ほかの書き方でも、指定したゴーストが起動していれば取得できる。起動していなければ、取得に失敗する。

| プロパティ名 | 例 | 内容 |
|---|---|---|
| [status](../currentghost.status.md) | `currentghost.status` | 実行状態 |
| [username](../general-property/username.md) | `currentghost.username` | ユーザーの呼ばれ方 |
| [scope.count](../currentghost.scope.count.md) | `currentghost.scope.count` | 有効な最大キャラ数 |
| [scope(ID).surface.num](../currentghost.scope-ID-.surface.num.md) | `currentghost.scope(0).surface.num` | サーフェスID |
| [scope(ID).x](../currentghost.scope-ID-.x.md)、[scope(ID).y](../currentghost.scope-ID-.y.md) | `currentghost.scope(0).x` | サーフェスの基準点の座標 |
| [scope(ID).rect](../currentghost.scope-ID-.rect.md) | `currentghost.scope(0).rect` | サーフェスの矩形座標 |
| [scope(ID).name](../currentghost.scope-ID-.name.md) | `currentghost.scope(0).name` | キャラクターの名前 |
| scope(ID).currentmonitor | `currentghost.scope(0).currentmonitor.work` | 表示されているモニターの[モニター情報](monitor-info.md) |
| shelllist | `currentghost.shelllist.current.name` | [シェル情報](shell-info.md) |
| balloon | `currentghost.balloon.name` | 使用中のバルーンの[バルーン情報](balloon-info.md) |
| [balloon.scope(ID).validwidth](../currentghost.balloon.scope-ID-.validwidth.md)など | `currentghost.balloon.scope(0).validwidth` | 表示中のバルーンの状態 |
| [mousecursor](../currentghost.mousecursor.md) | `currentghost.mousecursor` | マウスカーソル |
| [sakura.bind.menu](../general-property/sakura.bind.menu.md)など | `currentghost.sakura.bind.menu` | 着せ替えメニューの非表示状態 |
| [seriko.surfacelist.all](../currentghost.seriko.surfacelist.all.md)など | `currentghost.seriko.surfacelist.all` | サーフェスの一覧、カーソルやツールチップの定義など |
| [sound](../currentghost.sound.md) | `currentghost.sound.index(0).name` | 管理しているメディアの情報 |
| [ext.拡張プロパティ名](../activeghostlist-.ext.md) | `activeghostlist(Emily/Phase4.5).ext.拡張プロパティ名` | ゴーストが独自に持つ拡張プロパティ |

*\[SET有効\]*のプロパティは`currentghost`以外の書き方でも、指定したゴーストが起動していれば書き込める（`history.ghost`を除く）。<br />
SSP 2.9.52以前では、`ghostlist(Emily/Phase4.5)`のようにほかのゴーストを指定しても、スクリプトを実行したゴーストに書き込まれる。
