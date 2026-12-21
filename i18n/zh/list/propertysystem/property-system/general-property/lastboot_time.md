# lastboot_time

**カテゴリ:** 属性系统 \> 通用属性名

**类型:** [Ghost 信息](../type/ghost-info.md)

目标 ghost 最后一次启动的日期和时间。格式为年,月,日,时,分,秒（本地时间）。如果没有记录，则为 0,0,0,0,0,0。<br />
由于该值在 ghost 启动时记录，因此对于正在运行的 ghost，该值是本次而非上次启动的日期和时间。获取过一次的值可能在退出 SSP 之前不会更新。

**対応:** SSP

## 可用的路径

- **Ghost 信息**: `currentghost.lastboot_time` / `ghostlist.current.lastboot_time` / `ghostlist(Emily/Phase4.5).lastboot_time` / `ghostlist.index(0).lastboot_time` / `activeghostlist.current.lastboot_time` / `activeghostlist(Emily/Phase4.5).lastboot_time` / `activeghostlist.index(0).lastboot_time` / `history.ghost(Emily/Phase4.5).lastboot_time` / `history.ghost.index(0).lastboot_time`
