# OnExecuteNetworkFailure

**カテゴリ:** Other communication events

Occurs when [`\![execute,network,connect]` or `\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-connect-disconnect.md) fails. The references are the same as for Complete, except for the following.

- **Reference3**: The reason for the failure. One of the following:
  - `notfound`: No connection profile exists with that name.
  - `notcontrollable`: The item cannot be connected or disconnected (such as a physical adapter, where `controllable` is 0).
  - `nocredential`: For `connect`, no credentials are saved in the OS (or input is required to connect). The OS connection dialog is not displayed.
  - `denied`: Permission was denied. This may be due to OS settings or account restrictions (logon hours, a disabled account, password expiration, dial-in permissions, authentication rejection, or access denial), or rejection in the connection confirmation shown before `connect`.
  - `timeout`: The connection was not established within the `--timeout` period (the pending connection attempt is canceled).
  - `other`: A failure not covered above, such as an unreachable server or a name resolution failure.
- **Reference4**: The OS error number. On Windows, this is the RAS error number (raserror.h). It is 0 when the reason is `notfound` or `notcontrollable`, or when the failure is not an OS error.

**対応:** SSP 2.9.53
