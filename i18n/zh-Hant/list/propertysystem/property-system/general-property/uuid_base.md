# uuid_base

**カテゴリ:** 屬性系統 \> 通用屬性名稱

**型別:** [Ghost 資訊](../type/ghost-info.md) / [Shell 資訊](../type/shell-info.md) / [Balloon 資訊](../type/balloon-info.md) / [Headline 資訊](../type/headline-info.md) / [Plugin 資訊](../type/plugin-info.md)

對象的 descript.txt 中記載的 [uuid_base](../../../../descript/ghost/descript-txt/uuid_base.md) 值。原樣回傳記載的字串。<br />
由於此值從 descript.txt 讀取，因此載入 ghost、balloon 清單時即可取得（並非延遲讀取）。<br />
若 descript.txt 中未記載，則取得失敗。

**対応:** SSP 2.9.35

## 可用的路徑

- **Ghost 資訊**: `currentghost.uuid_base` / `ghostlist.current.uuid_base` / `ghostlist(Emily/Phase4.5).uuid_base` / `ghostlist.index(0).uuid_base` / `activeghostlist.current.uuid_base` / `activeghostlist(Emily/Phase4.5).uuid_base` / `activeghostlist.index(0).uuid_base` / `history.ghost(Emily/Phase4.5).uuid_base` / `history.ghost.index(0).uuid_base`
- **Shell 資訊**: `currentghost.shelllist.current.uuid_base` / `currentghost.shelllist(master).uuid_base` / `currentghost.shelllist.index(0).uuid_base`
- **Balloon 資訊**: `currentghost.balloon.uuid_base` / `balloonlist(バルーン名).uuid_base` / `balloonlist.index(0).uuid_base` / `history.balloon(バルーン名).uuid_base` / `history.balloon.index(0).uuid_base`
- **Headline 資訊**: `headlinelist(ヘッドライン名).uuid_base` / `headlinelist.index(0).uuid_base` / `history.headline(ヘッドライン名).uuid_base` / `history.headline.index(0).uuid_base`
- **Plugin 資訊**: `pluginlist(プラグイン名).uuid_base` / `pluginlist.index(0).uuid_base` / `history.plugin(プラグイン名).uuid_base` / `history.plugin.index(0).uuid_base`
