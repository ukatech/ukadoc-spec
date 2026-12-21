# githubrepo

**カテゴリ:** 屬性系統 \> 通用屬性名稱

**型別:** [Ghost 資訊](../type/ghost-info.md) / [Shell 資訊](../type/shell-info.md) / [Balloon 資訊](../type/balloon-info.md) / [Headline 資訊](../type/headline-info.md) / [Plugin 資訊](../type/plugin-info.md)

目標的 descript.txt 中所寫的 [githubrepo](../../../../descript/ghost/descript-txt/githubrepo.md) 值（GitHub 專案的 URL）。原樣傳回所寫的字串。<br />
由於此值從 descript.txt 讀取，因此在載入 ghost、balloon 清單時即可取得（並非延遲讀取）。<br />
若 descript.txt 中未記載，則取得失敗。

**対応:** SSP 2.9.35

## 可用的路徑

- **Ghost 資訊**: `currentghost.githubrepo` / `ghostlist.current.githubrepo` / `ghostlist(Emily/Phase4.5).githubrepo` / `ghostlist.index(0).githubrepo` / `activeghostlist.current.githubrepo` / `activeghostlist(Emily/Phase4.5).githubrepo` / `activeghostlist.index(0).githubrepo` / `history.ghost(Emily/Phase4.5).githubrepo` / `history.ghost.index(0).githubrepo`
- **Shell 資訊**: `currentghost.shelllist.current.githubrepo` / `currentghost.shelllist(master).githubrepo` / `currentghost.shelllist.index(0).githubrepo`
- **Balloon 資訊**: `currentghost.balloon.githubrepo` / `balloonlist(バルーン名).githubrepo` / `balloonlist.index(0).githubrepo` / `history.balloon(バルーン名).githubrepo` / `history.balloon.index(0).githubrepo`
- **Headline 資訊**: `headlinelist(ヘッドライン名).githubrepo` / `headlinelist.index(0).githubrepo` / `history.headline(ヘッドライン名).githubrepo` / `history.headline.index(0).githubrepo`
- **Plugin 資訊**: `pluginlist(プラグイン名).githubrepo` / `pluginlist.index(0).githubrepo` / `history.plugin(プラグイン名).githubrepo` / `history.plugin.index(0).githubrepo`
