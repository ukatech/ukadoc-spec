# OnExecuteNetworkComplete

**カテゴリ:** Other communication event

Occurs when [``\![execute,network,connect]`・`\![execute,network,disconnect]``](../../sakura-script/misc/bang-execute-network-connect-disconnect.md) succeeds. The operation also succeeds if the connection was already in the requested state.

- **Reference0**: The string specified by the --async or --event option. Empty if omitted.
- **Reference1**: The connection profile name, exactly as specified in the command.
- **Reference2**: `connect` or `disconnect`.

If --async specifies an ID beginning with On, the event name is \[specified ID\] (or \[specified ID\]Failure on failure).<br />
Connection state changes are also reported by [OnNetworkAdapterChange](../os-state/OnNetworkAdapterChange.md), and overall connectivity changes by [OnNetworkStatusChange](../os-state/OnNetworkStatusChange.md). The order in which these events occur is not fixed.

**対応:** SSP 2.9.53
