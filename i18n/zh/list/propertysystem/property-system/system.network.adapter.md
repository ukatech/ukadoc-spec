# system.network.adapter.(キー)

**カテゴリ:** 属性系统

网络适配器和连接配置文件（VPN、PPPoE等）的列表及其各自的状态。[system.network.(キー)](system.network.md)只显示一条“对外连接的线路”，而此处会列出所有项目，包括未连接的项目。只读。

- **system.network.adapter.count**: 列表中的项目数。
- **system.network.adapter.index(ID).(キー)**: 第ID项（从0开始）。ID的范围为0到 count - 1。连接配置文件排在前面，适配器排在后面。顺序可能随OS状态变化，因此ghost最好按名称查找。
- **system.network.adapter(名前).(キー)**: 按名称查找。不区分大小写。存在多个同名项目时，返回第一个项目（连接配置文件优先）。名称中可以包含`(`和`)`。

(キー)中可填入的字符串如下。

- **name**: 名称。ghost用此键指向项目。在Windows中，连接配置文件（RAS电话簿条目）使用其名称，适配器使用OS显示的名称（如`Wi-Fi`）。
- **type**: 类型。为ethernet、wifi、vpn、ppp、cellular、bluetooth、other之一。连接配置文件中，VPN为vpn，PPPoE和拨号连接为ppp。其他厂商的VPN软件（如WireGuard、OpenVPN）创建的适配器不会显示为vpn，而是显示为other等类型。
- **status**: 状态。为connected（已连接）、connecting（正在连接）、disconnected（已断开）、disconnecting（正在断开）、unknown（未知）之一。在Windows中不会出现disconnecting。
- **ipaddress**: IP地址。IPv4和IPv6地址以字节值1分隔排列。未连接时为空。不包含环回和链路本地地址。
- **downlink**: 下行链路速度（Mbps）。格式与[system.network.(キー)](system.network.md)的downlink相同。未知时为-1。
- **uplink**: 上行链路速度（Mbps）。未知时为-1。
- **controllable**: 为1时，可通过[`\![execute,network,connect]`・`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-connect-disconnect.md)连接或断开。否则为0。在Windows中，只有连接配置文件（VPN、PPPoE、拨号连接）为1，物理适配器和其他厂商的VPN软件创建的适配器均为0。
- **default**: 为1时，表示具有对外的默认路由。与[system.network.(キー)](system.network.md)的`status`、`type`、`downlink`等表示的线路相同。没有默认路由时，所有项目均为0。

列表中不包含：环回接口、OS内部的虚拟适配器（Teredo、6to4、IP-HTTPS等隧道，以及Wi-Fi Direct虚拟适配器）。无法获取MAC地址和SSID（无线LAN只会作为类型为wifi的适配器列出，无法知道所连接的网络，也不需要OS的位置权限）。<br />
不存在的名称或ID，以及拼写错误的键，都会导致获取失败（不会返回空字符串）。<br />
值是在最近约1秒内查询的。状态变化时通过[OnNetworkAdapterChange](../../shiori-event/os-state/OnNetworkAdapterChange.md)通知。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![get,property,OnProp,system.network.adapter.count,system.network.adapter(Corp VPN).status,system.network.adapter(Corp VPN).controllable]
```
