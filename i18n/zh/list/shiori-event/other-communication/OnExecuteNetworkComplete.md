# OnExecuteNetworkComplete

**カテゴリ:** 其他通信事件

[`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md)或[`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md)成功时触发。执行连接或断开操作前已处于目标状态时也视为成功。

- **Reference0**: 通过 --async 或 --event 选项指定的字符串。省略时为空。
- **Reference1**: 连接配置文件的名称。即命令中指定的原始字符串。
- **Reference2**: `connect`或`disconnect`。

使用 --async 指定以 On 开头的 ID 时，事件名为\[指定的ID\]（失败时为\[指定的ID\]Failure）。<br />
连接状态的变化也会通过[OnNetworkAdapterChange](../os-state/OnNetworkAdapterChange.md)通知，连接整体的变化也会通过[OnNetworkStatusChange](../os-state/OnNetworkStatusChange.md)通知。这些事件的触发顺序不确定。

**対応:** SSP 2.9.53
