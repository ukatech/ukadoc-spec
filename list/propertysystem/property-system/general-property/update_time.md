# update_time

**カテゴリ:** プロパティシステム \> 汎用プロパティ名

**型:** [ゴースト情報](../type/ghost-info.md) / [シェル情報](../type/shell-info.md) / [バルーン情報](../type/balloon-info.md) / [ヘッドライン情報](../type/headline-info.md) / [プラグイン情報](../type/plugin-info.md)

対象のアップデート時間。年,月,日,時,分,秒の形式（ローカル時刻）。記録がなければ0,0,0,0,0,0。

**対応:** SSP

## 使えるパス

- **ゴースト情報**: `currentghost.update_time` / `ghostlist.current.update_time` / `ghostlist(Emily/Phase4.5).update_time` / `ghostlist.index(0).update_time` / `activeghostlist.current.update_time` / `activeghostlist(Emily/Phase4.5).update_time` / `activeghostlist.index(0).update_time` / `history.ghost(Emily/Phase4.5).update_time` / `history.ghost.index(0).update_time`
- **シェル情報**: `currentghost.shelllist.current.update_time` / `currentghost.shelllist(master).update_time` / `currentghost.shelllist.index(0).update_time`
- **バルーン情報**: `currentghost.balloon.update_time` / `balloonlist(バルーン名).update_time` / `balloonlist.index(0).update_time` / `history.balloon(バルーン名).update_time` / `history.balloon.index(0).update_time`
- **ヘッドライン情報**: `headlinelist(ヘッドライン名).update_time` / `headlinelist.index(0).update_time` / `history.headline(ヘッドライン名).update_time` / `history.headline.index(0).update_time`
- **プラグイン情報**: `pluginlist(プラグイン名).update_time` / `pluginlist.index(0).update_time` / `history.plugin(プラグイン名).update_time` / `history.plugin.index(0).update_time`
