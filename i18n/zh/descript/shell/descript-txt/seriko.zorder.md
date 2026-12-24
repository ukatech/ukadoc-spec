# seriko.zorder,scope ID,scope ID,...

**カテゴリ:** descript.txt

[`\![set,zorder,スコープID,スコープID,...]`](../../../list/sakura-script/surface/bang-set-zorder-ID-ID.md) 的 descript 版本。无需执行标签即可预先设置。

也可以使用 `front` 和 `back` 写法（SSP 2.9.35 起）。descript.txt 中只能写一行，因此 `front` 和 `back` 要连续写在同一行。<br />
示例：`seriko.zorder,front,0` → 将 `\0` 置于最前面。<br />
示例：`seriko.zorder,back,0,front,2,1` → 将 `\0` 置于最后面，再按 `\p[2]`、`\p[1]` 的顺序向最前面排列。

[也可以写在 ghost 侧的 descript.txt 中](caption_override.md)。两侧均有指定时，shell 侧优先。

**既定値:** 无（不固定重叠顺序）

**対応:** SSP 2.4/2.9.35（front、back 写法）
