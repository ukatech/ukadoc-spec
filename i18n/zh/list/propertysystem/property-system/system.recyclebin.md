# system.recyclebin.(键)

**カテゴリ:** 属性系统

回收站的状态。(键)中填入的字符串如下。

- **count**: 当前回收站中的文件数量。十进制整数。
- **size**: 当前回收站中的文件大小。单位为字节。十进制整数。

每次读取时不会重新检查回收站，而是返回SSP记录的最新值。回收站内容在SSP收到变化通知时更新，因此在通知到达前的短暂时间内，可能与实际状态不一致。<br />
值与[OnRecycleBinStatusUpdate](../../shiori-event/os-state/OnRecycleBinStatusUpdate.md)的Reference0、1相同。

**対応:** SSP
