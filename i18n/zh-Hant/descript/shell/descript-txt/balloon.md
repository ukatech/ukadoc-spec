# balloon,balloon 名稱

**カテゴリ:** descript.txt

此 shell 的標準 balloon 名稱，是切換至此 shell 時使用的 balloon 候選項目。<br />
切換後使用的 balloon 依下列順序決定，越上面的項目越優先。

1. 使用此 shell 期間，若使用者有切換 balloon 的紀錄，則使用該 balloon
2. ghost 端的 [recommended.balloon](../../ghost/recommended-balloon/recommended.balloon.md)（推薦 balloon）
3. 此 shell 的標準 balloon（此項目）
4. ghost 端的 [balloon](../../ghost/recommended-balloon/balloon.md)（標準 balloon）

若都未指定，切換 shell 時 balloon 不會改變。<br />
若由第 2～4 項決定的 balloon 與目前使用的不同，則會切換至該 balloon。<br />
第 1 項的紀錄會依 shell 分別保存。除了透過選單等方式切換，使用 `\![change,balloon,...]` 切換也會留下紀錄。僅依標準或推薦設定自動切換不會留下紀錄，重新載入 balloon 或重設設定也不會增加紀錄（重設設定會清除紀錄）。<br />
若寫了多個，會使用最先找到的 balloon（先處理 [default.balloon.path](default.balloon.path.md) 的指定）。

**既定値:** 無（依上述順序，使用下一個候選項目，即 ghost 端的標準 balloon）

**対応:** SSP
