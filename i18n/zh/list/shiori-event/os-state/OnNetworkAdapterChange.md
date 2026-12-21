# OnNetworkAdapterChange

**カテゴリ:** OS 状态事件

网络适配器或连接配置文件（VPN、PPPoE 等）的状态发生变化时触发。每个发生变化的项目各触发一次。这是与[OnNetworkStatusChange](OnNetworkStatusChange.md)（对外连接整体的变化）不同的事件，两者都可能触发。仅在启动后立即以 NOTIFY 通知。

- **Reference0**: 项目名称。与[system.network.adapter(名前).name](../../propertysystem/property-system/system.network.adapter.md)相同。
- **Reference1**: 新状态。为 connected（已连接）、connecting（正在连接）、disconnected（已断开）、disconnecting（正在断开）或 unknown（未知）。与[status](../../propertysystem/property-system/system.network.adapter.md)相同。

不会通知 SSP 启动时的状态，只通知启动后发生的变化。新发现已连接的项目时为 connected，从列表中消失时为 disconnected（例如某些 VPN 软件断开连接时会连适配器一起消失）。<br />
变化通过 OS 通知（如 IP 地址变化）和每分钟的检查发现，因此可能延迟数秒。正在连接的状态（connecting）可能无法被发现。<br />
此事件与通知[`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md)完成的[OnExecuteNetworkComplete](../other-communication/OnExecuteNetworkComplete.md)的触发顺序不确定。

**対応:** SSP 2.9.53
