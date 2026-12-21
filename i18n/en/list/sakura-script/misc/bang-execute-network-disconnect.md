# `\![execute,network,disconnect,名前,オプション...]`

**カテゴリ:** Uncategorized commands

Disconnects a connection profile (such as VPN or PPPoE). To connect, use [`\![execute,network,connect]`](bang-execute-network-connect.md). The arguments, completion events, and execution conditions are the same as for `connect`; see that command for details. The following differences apply.

- **--timeout=milliseconds**: This is the wait time for `connect` and does not apply to `disconnect`.
- Only the connection profile is disconnected. The underlying physical connection is not disconnected.
- If not connected, the command succeeds without doing anything. If a connection is in progress, the attempt is canceled.
- The “Network connection confirmation” prompt shown before `connect` is not shown for `disconnect`.
- `nocredential` is a failure reason specific to `connect`.
- Disconnection requests are also recorded in the SSP network log with the ghost name.

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,disconnect,Corp VPN]VPNを切る。
```
