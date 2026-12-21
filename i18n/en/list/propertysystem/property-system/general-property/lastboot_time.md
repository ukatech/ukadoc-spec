# lastboot_time

**カテゴリ:** Property system \> General property names

**Type:** [Ghost information](../type/ghost-info.md)

The date and time when the specified ghost was last launched, in year,month,day,hour,minute,second format (local time). If there is no record, the value is 0,0,0,0,0,0.<br />
This is recorded when the ghost starts, so for a running ghost it is the time of the current launch, not the previous one. Once retrieved, the value may not be updated until SSP exits.

**対応:** SSP

## Available paths

- **Ghost information**: `currentghost.lastboot_time` / `ghostlist.current.lastboot_time` / `ghostlist(Emily/Phase4.5).lastboot_time` / `ghostlist.index(0).lastboot_time` / `activeghostlist.current.lastboot_time` / `activeghostlist(Emily/Phase4.5).lastboot_time` / `activeghostlist.index(0).lastboot_time` / `history.ghost(Emily/Phase4.5).lastboot_time` / `history.ghost.index(0).lastboot_time`
