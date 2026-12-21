# recommended.balloon.forceupdate,0/1

**カテゴリ:** descript.txt - 推薦的 balloon

設為 1 時，即使 SSP 的「執行更新時同時確認 balloon 和 shell 的更新」設定為 OFF，也會配合 ghost 的 network update 更新推薦的 balloon。<br />
適用對象為透過 [recommended.balloon](recommended.balloon.md) 和 [recommended.balloon.path](recommended.balloon.path.md) 指定、已安裝的 balloon。<br />
自動更新時，只有 ghost 本身有更新，才會同時更新 balloon。

!!! note "註"
    此設定適用於 balloon 和 ghost 的處理緊密結合，只有其中一方更新時就無法正常運作的特殊 ghost。一般情況下請勿指定。

!!! note "註"
    在 SSP 2.9.52 及之前的版本中，當上述設定為 OFF 時，使用中的 balloon 不會列入更新對象。

**既定値:** 0

**対応:** SSP
