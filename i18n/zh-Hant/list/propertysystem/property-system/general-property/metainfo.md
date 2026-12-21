# metainfo

**カテゴリ:** 屬性系統 \> 通用屬性名稱

**型別:** [Ghost 資訊](../type/ghost-info.md) / [Shell 資訊](../type/shell-info.md) / [Balloon 資訊](../type/balloon-info.md) / [Headline 資訊](../type/headline-info.md) / [Plugin 資訊](../type/plugin-info.md)

目標的 descript.txt 中所寫的 [metainfo](../../../../descript/ghost/descript-txt/metainfo.md) 值（metainfo 資料夾的 URL）。原樣傳回所寫的字串。<br />
由於此值從 descript.txt 讀取，因此在載入 ghost、balloon 清單時即可取得（並非延遲讀取）。<br />
若 descript.txt 中未記載，則取得失敗。即使只記載了 `githubrepo`，取得 `metainfo` 時也會失敗。

**対応:** SSP 2.9.35

## 可用的路徑

- **Ghost 資訊**: `currentghost.metainfo` / `ghostlist.current.metainfo` / `ghostlist(Emily/Phase4.5).metainfo` / `ghostlist.index(0).metainfo` / `activeghostlist.current.metainfo` / `activeghostlist(Emily/Phase4.5).metainfo` / `activeghostlist.index(0).metainfo` / `history.ghost(Emily/Phase4.5).metainfo` / `history.ghost.index(0).metainfo`
- **Shell 資訊**: `currentghost.shelllist.current.metainfo` / `currentghost.shelllist(master).metainfo` / `currentghost.shelllist.index(0).metainfo`
- **Balloon 資訊**: `currentghost.balloon.metainfo` / `balloonlist(バルーン名).metainfo` / `balloonlist.index(0).metainfo` / `history.balloon(バルーン名).metainfo` / `history.balloon.index(0).metainfo`
- **Headline 資訊**: `headlinelist(ヘッドライン名).metainfo` / `headlinelist.index(0).metainfo` / `history.headline(ヘッドライン名).metainfo` / `history.headline.index(0).metainfo`
- **Plugin 資訊**: `pluginlist(プラグイン名).metainfo` / `pluginlist.index(0).metainfo` / `history.plugin(プラグイン名).metainfo` / `history.plugin.index(0).metainfo`
