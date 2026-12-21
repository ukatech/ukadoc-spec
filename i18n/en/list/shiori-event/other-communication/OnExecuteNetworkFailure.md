# OnExecuteNetworkFailure

**カテゴリ:** Other communication event

Occurs when [`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md) or [`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md) fails. The references are the same as for Complete, except as follows.

- **Reference3**: The reason for failure. One of the following.
  - `notfound`: No connection profile with that name exists.
  - `notcontrollable`: The item cannot be connected or disconnected (such as a physical adapter, where `controllable` is 0).
  - `nocredential`: For `connect`, no credentials are stored in the OS, or input is required to connect. The OS connection dialog is not displayed.
  - `denied`: Permission was denied. This may be due to OS settings or account restrictions (logon hours, disabled account, password expiration, dial-in permissions, authentication rejection, or access denial), or rejection at the connection confirmation shown before `connect`.
  - `timeout`: The connection was not established within the `--timeout` period (the pending connection is canceled).
  - `other`: A failure not covered above, such as an unreachable server or a name resolution failure.
- **Reference4**: The OS error number. On Windows, this is the RAS error number (raserror.h). It is 0 when the reason is `notfound` or `notcontrollable`, or when the failure is not an OS error.

**対応:** SSP 2.9.53
