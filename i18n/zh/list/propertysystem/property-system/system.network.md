# system.network.(キー)

**カテゴリ:** 属性系统

网络连接状态。(キー)中可填入的字符串如下。

- **status**: 网络连接状态。为online（已连接）或offline（未连接）。
- **ipaddress**: 本地IP地址。
- **type**: 连接类型。为bluetooth、cellular、ethernet、none、wifi、wimax、other、unknown之一。
- **cost**: 连接的费用类别。为unknown（未知）、unrestricted（无限制）、fixed（固定费用）、variable（按量计费）之一。
- **downlink**: 下行最大链路速度（Mbps）。
- **downlink.estimate**: 下行估计链路速度（Mbps）。根据实测结果计算出的较保守估计值。
- **rx**: 累计接收量（字节）。从SSP启动时开始累计，启动时为0。重启SSP后归零。十进制整数。（SSP 2.9.51及以后版本）
- **tx**: 累计发送量（字节）。其余与`rx`相同。（SSP 2.9.51及以后版本）
- **rx.rate**: 接收速度（字节/秒）。最近5秒的平均值。十进制整数。没有连接时降为0。（SSP 2.9.51及以后版本）
- **tx.rate**: 发送速度（字节/秒）。其余与`rx.rate`相同。（SSP 2.9.51及以后版本）

`rx`、`tx`、`rx.rate`、`tx.rate`表示对外连接的线路（`status`、`type`、`downlink`等表示的线路）的流量。统计的是该线路上的全部通信（包括SSP以外的应用程序的通信），与OS计数器统计的内容相同。例如，Wi-Fi的统计量可能略大于通信内容的实际大小。即使线路切换（如从Wi-Fi切换到有线连接），累计值也不会归零，而是继续累加新线路的流量。`status`为offline期间，累计值不会增加。<br />
注意单位。`downlink`的单位是Mbps（比特），`rx`、`tx`、`rx.rate`、`tx.rate`的单位是字节。下行使用率可通过`rx.rate * 8 / (downlink * 1000000)`计算。<br />
在SSP 2.9.51之前的SSP版本中，读取这些键会返回空字符串。

各适配器的状态以及VPN等连接配置文件可通过[system.network.adapter.(キー)](system.network.adapter.md)读取。

**対応:** SSP 2.8.17
