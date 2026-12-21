# name

**カテゴリ:** プロパティシステム \> 汎用プロパティ名

**型:** [ゴースト情報](../type/ghost-info.md) / [シェル情報](../type/shell-info.md) / [バルーン情報](../type/balloon-info.md) / [ヘッドライン情報](../type/headline-info.md) / [プラグイン情報](../type/plugin-info.md)

対象の名前。

**対応:** SSP / CROW

## 使えるパス

- **ゴースト情報**: `currentghost.name` / `ghostlist.current.name` / `ghostlist(Emily/Phase4.5).name` / `ghostlist.index(0).name` / `activeghostlist.current.name` / `activeghostlist(Emily/Phase4.5).name` / `activeghostlist.index(0).name` / `history.ghost(Emily/Phase4.5).name` / `history.ghost.index(0).name`
- **シェル情報**: `currentghost.shelllist.current.name` / `currentghost.shelllist(master).name` / `currentghost.shelllist.index(0).name`
- **バルーン情報**: `currentghost.balloon.name` / `balloonlist(バルーン名).name` / `balloonlist.index(0).name` / `history.balloon(バルーン名).name` / `history.balloon.index(0).name`
- **ヘッドライン情報**: `headlinelist(ヘッドライン名).name` / `headlinelist.index(0).name` / `history.headline(ヘッドライン名).name` / `history.headline.index(0).name`
- **プラグイン情報**: `pluginlist(プラグイン名).name` / `pluginlist.index(0).name` / `history.plugin(プラグイン名).name` / `history.plugin.index(0).name`
