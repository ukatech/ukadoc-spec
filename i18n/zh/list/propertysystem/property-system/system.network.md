# system.network.(键)

**カテゴリ:** 属性系统

网络连接的状态。(键)中填入的字符串如下。

- **status**: 网络连接状态。online（已连接）或offline（未连接）。
- **ipaddress**: 本地IP地址。
- **type**: 连接类型。取值为bluetooth、cellular、ethernet、none、wifi、wimax、other、unknown之一。
- **cost**: 连接的费用类别。取值为unknown（未知）、unrestricted（无限制）、fixed（固定费用）、variable（按流量计费）之一。
- **downlink**: 下行最大链路速度（Mbps）。
- **downlink.estimate**: 下行估计链路速度（Mbps）。基于实测结果计算出的较保守估计值。
- **rx**: 累计接收量（字节）。从SSP启动时起累计，启动时为0。重启SSP后归零。十进制整数。（SSP 2.9.51 及更高版本）
- **tx**: 累计发送量（字节）。其余与`rx`相同。（SSP 2.9.51 及更高版本）
- **rx.rate**: 接收速度（字节/秒）。最近5秒的平均值。十进制整数。无连接时降为0。（SSP 2.9.51 及更高版本）
- **tx.rate**: 发送速度（字节/秒）。其余与`rx.rate`相同。（SSP 2.9.51 及更高版本）

`rx`、`tx`、`rx.rate`、`tx.rate`表示对外连接线路（`status`、`type`、`downlink`等所指的线路）的通信量。统计的是该线路的全部通信（包括SSP以外的应用程序的通信），与操作系统计数器统计的内容相同。例如，Wi-Fi的统计量可能略大于通信内容本身。即使线路切换（例如从Wi-Fi切换到有线连接），累计值也不会重置，而是继续加上新线路的通信量。`status`为offline期间，累计值不会增加。<br />
注意单位。`downlink`的单位是Mbps（比特），`rx`、`tx`、`rx.rate`、`tx.rate`以字节为单位。下行使用率可通过`rx.rate * 8 / (downlink * 1000000)`计算。<br />
在SSP 2.9.51之前的SSP版本中，读取这些键会得到空字符串。

**対応:** SSP 2.8.17
