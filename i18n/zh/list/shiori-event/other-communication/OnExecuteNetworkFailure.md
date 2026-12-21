# OnExecuteNetworkFailure

**カテゴリ:** 其他通信事件

[`\![execute,network,connect]`・`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-connect-disconnect.md)失败时触发。Reference与Complete相同，但以下几点不同。

- **Reference3**: 失败原因。为以下之一。
  - `notfound`……不存在该名称的连接配置文件。
  - `notcontrollable`……无法连接或断开的项目（如物理适配器，即`controllable`为0的项目）。
  - `nocredential`……执行`connect`时，OS中没有保存的凭据（或连接时需要输入凭据）。不会显示OS的连接对话框。
  - `denied`……未获许可。原因是OS设置或账户限制（登录时间、账户禁用、密码过期、拨入权限、身份验证被拒绝、访问被拒绝），或在`connect`前显示的连接确认中被拒绝。
  - `timeout`……未在`--timeout`指定的时间内连接成功（正在进行的连接会被取消）。
  - `other`……以上原因之外的失败，如无法连接服务器、无法解析名称等。
- **Reference4**: OS错误号。在Windows上为RAS错误号（raserror.h）。原因是`notfound`或`notcontrollable`，或并非OS错误时为0。

**対応:** SSP 2.9.53
