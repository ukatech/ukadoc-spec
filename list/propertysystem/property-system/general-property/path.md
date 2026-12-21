# path

**カテゴリ:** プロパティシステム \> 汎用プロパティ名

**型:** [ゴースト情報](../type/ghost-info.md) / [シェル情報](../type/shell-info.md) / [バルーン情報](../type/balloon-info.md) / [ヘッドライン情報](../type/headline-info.md) / [プラグイン情報](../type/plugin-info.md)

対象のパス。

**対応:** SSP / CROW

## 使えるパス

- **ゴースト情報**: `currentghost.path` / `ghostlist.current.path` / `ghostlist(Emily/Phase4.5).path` / `ghostlist.index(0).path` / `activeghostlist.current.path` / `activeghostlist(Emily/Phase4.5).path` / `activeghostlist.index(0).path` / `history.ghost(Emily/Phase4.5).path` / `history.ghost.index(0).path`
- **シェル情報**: `currentghost.shelllist.current.path` / `currentghost.shelllist(master).path` / `currentghost.shelllist.index(0).path`
- **バルーン情報**: `currentghost.balloon.path` / `balloonlist(バルーン名).path` / `balloonlist.index(0).path` / `history.balloon(バルーン名).path` / `history.balloon.index(0).path`
- **ヘッドライン情報**: `headlinelist(ヘッドライン名).path` / `headlinelist.index(0).path` / `history.headline(ヘッドライン名).path` / `history.headline.index(0).path`
- **プラグイン情報**: `pluginlist(プラグイン名).path` / `pluginlist.index(0).path` / `history.plugin(プラグイン名).path` / `history.plugin.index(0).path`
