# OnExecuteNetworkComplete

**カテゴリ:** 其他通信事件

[`\![execute,network,connect]`、`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-connect-disconnect.md) 成功时触发。如果连接或断开前已经处于目标状态，也视为成功。

- **Reference0**: 由 --async、--event 选项指定的字符串。省略时为空。
- **Reference1**: 连接配置文件的名称，即命令中指定的字符串本身。
- **Reference2**: `connect` 或 `disconnect`。

使用 --async 指定以 On 开头的 ID 时，事件名为\[指定的ID\]（失败时为\[指定的ID\]Failure）。<br />
连接状态的变化也由 [OnNetworkAdapterChange](../os-state/OnNetworkAdapterChange.md) 通知，整体线路的变化也由 [OnNetworkStatusChange](../os-state/OnNetworkStatusChange.md) 通知。这些事件的触发顺序不固定。

**対応:** SSP 2.9.53
