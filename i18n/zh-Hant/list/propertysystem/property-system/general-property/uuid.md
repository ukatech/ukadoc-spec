# uuid

**カテゴリ:** 屬性系統 \> 通用屬性名稱

**型別:** [Ghost 資訊](../type/ghost-info.md) / [Shell 資訊](../type/shell-info.md) / [Balloon 資訊](../type/balloon-info.md) / [Headline 資訊](../type/headline-info.md) / [Plugin 資訊](../type/plugin-info.md)

對象的 UUID。SSP 依照 [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) 的步驟，僅使用本機資訊計算，不會存取網路。

1. 選擇 `uuidvalue`。
   - 如果有 metainfo 資料夾，則使用其 URL。使用 descript.txt 的 [metainfo](../../../../descript/ghost/descript-txt/metainfo.md) 值，若無則使用從 [githubrepo](../../../../descript/ghost/descript-txt/githubrepo.md) 推導出的 URL（預設分支視為 `master`）。
   - 若無，則使用 descript.txt 的 [homeurl](../../../../descript/ghost/descript-txt/homeurl.md)（不轉換 URL）。與 `homeurl` 屬性不同，不使用從 var.txt 或 SHIORI 取得的值，以避免使用網路或其他程序，並確保值不會隨時間改變。
   - 若仍無，則使用名稱（`name`）。
2. 若 descript.txt 中有 [uuid_base](../../../../descript/ghost/descript-txt/uuid_base.md)，將其內容附加到 `uuidvalue` 後方。
3. 將 `uuidvalue` 轉為 UTF-8（不在結尾加上換行）並計算 MD5，再將所得二進位資料轉為 base64。

例如，從 `https://raw.githubusercontent.com/Taromati2/Taromati2/master/.ukagaka/` 產生的 UUID 為 `R5dVNluBvKjtQqjP0dAuoA==`。

由於不會讀取 metainfo 資料夾，因此不會反映透過 `jump_to.txt` 搬遷的情況或過去的 UUID。<br />
當 `uuidvalue` 為空（也沒有名稱）時，取得會失敗。

[ghostlist](../ghostlist.md)、[balloonlist](../balloonlist.md)、[activeghostlist](../activeghostlist.md) 的括號內可填入此 UUID 來代替名稱。也可用來指定 SSTP 的目的地（[ReceiverGhostUUID](../../../../spec/sstp/req_res.md)、[IfGhost](../../../../spec/sstp/method_send.md)）。

接受 ghost、balloon、shell、plugin 名稱的 Sakura Script（`\![change,ghost,...]`、`\![call,ghost,...]`、`\![change,shell,...]`、`\![change,balloon,...]`、`\![raiseother,...]`、`\![notifyother,...]`、`\![raiseplugin,...]`、`\![notifyplugin,...]`、`\![timerraiseother,...]`、`\![timernotifyother,...]`、`\![timerraiseplugin,...]`、`\![timernotifyplugin,...]`）及啟動選項 `--ghost` 也可填入 UUID 來代替名稱。與名稱等不一致時，只會比對 UUID 格式（22 個 base64 字元加上 `==`）的值。

在屬性系統中，除了 `ghostlist`、`balloonlist`、`activeghostlist`、`pluginlist` 之外，也可填入 `history.ghost`、`history.balloon`、`history.plugin` 和 `rateofuselist` 的括號內。歷史紀錄和使用統計在內部以名稱或路徑記錄，並非以 UUID 記錄（儲存格式不變）。以 UUID 指定時，會從已安裝的 ghost 等項目中尋找 UUID 相符的項目，並取得該項目的紀錄。

ghost 的 descript.txt 中的 `balloon`、`recommended.balloon`，以及 balloon 的 descript.txt 中的 `recommended.ghost`，也可填入 UUID 來代替名稱。

plugin 同時具有 descript.txt 中的 `id`（由 plugin 自行決定的 GUID，與以往相同，以 ID 進行比對）和此 `uuid`。兩者不同，`uuid` 不會取代 `id`。

**対応:** SSP 2.9.35

## 可用的路徑

- **Ghost 資訊**: `currentghost.uuid` / `ghostlist.current.uuid` / `ghostlist(Emily/Phase4.5).uuid` / `ghostlist.index(0).uuid` / `activeghostlist.current.uuid` / `activeghostlist(Emily/Phase4.5).uuid` / `activeghostlist.index(0).uuid` / `history.ghost(Emily/Phase4.5).uuid` / `history.ghost.index(0).uuid`
- **Shell 資訊**: `currentghost.shelllist.current.uuid` / `currentghost.shelllist(master).uuid` / `currentghost.shelllist.index(0).uuid`
- **Balloon 資訊**: `currentghost.balloon.uuid` / `balloonlist(バルーン名).uuid` / `balloonlist.index(0).uuid` / `history.balloon(バルーン名).uuid` / `history.balloon.index(0).uuid`
- **Headline 資訊**: `headlinelist(ヘッドライン名).uuid` / `headlinelist.index(0).uuid` / `history.headline(ヘッドライン名).uuid` / `history.headline.index(0).uuid`
- **Plugin 資訊**: `pluginlist(プラグイン名).uuid` / `pluginlist.index(0).uuid` / `history.plugin(プラグイン名).uuid` / `history.plugin.index(0).uuid`
