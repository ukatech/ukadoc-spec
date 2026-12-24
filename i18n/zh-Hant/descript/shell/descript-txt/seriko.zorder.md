# seriko.zorder,scope ID,scope ID,...

**カテゴリ:** descript.txt

[`\![set,zorder,スコープID,スコープID,...]`](../../../list/sakura-script/surface/bang-set-zorder-ID-ID.md) 的 descript 版本。不必執行標籤即可預先設定。

也可使用 `front`、`back` 的寫法（SSP 2.9.35 以後）。descript.txt 中只能寫一行，因此須將 `front` 與 `back` 接續寫在同一行。<br />
例如：`seriko.zorder,front,0` → 將 `\0` 置於最前面。<br />
例如：`seriko.zorder,back,0,front,2,1` → 將 `\0` 置於最後面，並依 `\p[2]`、`\p[1]` 的順序排列在最前面一側。

[也可寫在 ghost 側的 descript.txt](caption_override.md)。兩邊皆有設定時，以 shell 側為優先。

**既定値:** 無（不固定重疊順序）

**対応:** SSP 2.4/2.9.35（front,back 寫法）
