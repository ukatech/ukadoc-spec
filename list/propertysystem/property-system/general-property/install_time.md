# install_time

**カテゴリ:** プロパティシステム \> 汎用プロパティ名

**型:** [ゴースト情報](../type/ghost-info.md) / [シェル情報](../type/shell-info.md) / [バルーン情報](../type/balloon-info.md) / [ヘッドライン情報](../type/headline-info.md) / [プラグイン情報](../type/plugin-info.md)

対象をインストールした日時。年,月,日,時,分,秒の形式（ローカル時刻）。<br />
対象のフォルダの作成日時と、SSPが記録したインストール日時のうち、早いほうを返す。どちらも分からなければ0,0,0,0,0,0。

**対応:** SSP

## 使えるパス

- **ゴースト情報**: `currentghost.install_time` / `ghostlist.current.install_time` / `ghostlist(Emily/Phase4.5).install_time` / `ghostlist.index(0).install_time` / `activeghostlist.current.install_time` / `activeghostlist(Emily/Phase4.5).install_time` / `activeghostlist.index(0).install_time` / `history.ghost(Emily/Phase4.5).install_time` / `history.ghost.index(0).install_time`
- **シェル情報**: `currentghost.shelllist.current.install_time` / `currentghost.shelllist(master).install_time` / `currentghost.shelllist.index(0).install_time`
- **バルーン情報**: `currentghost.balloon.install_time` / `balloonlist(バルーン名).install_time` / `balloonlist.index(0).install_time` / `history.balloon(バルーン名).install_time` / `history.balloon.index(0).install_time`
- **ヘッドライン情報**: `headlinelist(ヘッドライン名).install_time` / `headlinelist.index(0).install_time` / `history.headline(ヘッドライン名).install_time` / `history.headline.index(0).install_time`
- **プラグイン情報**: `pluginlist(プラグイン名).install_time` / `pluginlist.index(0).install_time` / `history.plugin(プラグイン名).install_time` / `history.plugin.index(0).install_time`
