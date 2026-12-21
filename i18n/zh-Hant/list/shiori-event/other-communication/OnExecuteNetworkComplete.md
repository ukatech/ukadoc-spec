# OnExecuteNetworkComplete

**カテゴリ:** 其他通訊事件

[`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md) 或 [`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md) 成功時發生。連線或斷線前已經處於該狀態時也視為成功。

- **Reference0**: 以 --async、--event 選項指定的字串。省略時為空。
- **Reference1**: 連線設定檔名稱。即指令中指定的字串。
- **Reference2**: `connect` 或 `disconnect`。

使用 --async 指定以 On 開頭的 ID 時，事件名稱為\[指定的 ID\]（失敗時為\[指定的 ID\]Failure）。<br />
連線狀態的變化也會透過 [OnNetworkAdapterChange](../os-state/OnNetworkAdapterChange.md) 通知，整體連線的變化則會透過 [OnNetworkStatusChange](../os-state/OnNetworkStatusChange.md) 通知。這些事件的發生順序不固定。

**対応:** SSP 2.9.53
