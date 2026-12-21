# OnExecuteNetworkComplete

**カテゴリ:** Other communication event

Occurs when [`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md) or [`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md) succeeds. The operation also succeeds if the connection was already in the requested state.

- **Reference0**: The string specified by the --async or --event option. Empty if omitted.
- **Reference1**: The connection profile name. The exact string specified in the command.
- **Reference2**: `connect` or `disconnect`.

If --async specifies an ID beginning with On, the event name is \[specified ID\] (or \[specified ID\]Failure on failure).<br />
Changes in connection state are also reported by [OnNetworkAdapterChange](../os-state/OnNetworkAdapterChange.md), and changes to the overall connection by [OnNetworkStatusChange](../os-state/OnNetworkStatusChange.md). There is no guaranteed order among these events.

**対応:** SSP 2.9.53
