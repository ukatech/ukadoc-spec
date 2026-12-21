# OnExecuteNetworkFailure

**カテゴリ:** 其他通信事件

[`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md)或[`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md)失败时触发。Reference 与 Complete 相同，但以下内容有所不同。

- **Reference3**: 失败原因。为以下值之一。
  - `notfound`……不存在该名称的连接配置文件。
  - `notcontrollable`……无法连接或断开的项目（如物理适配器，即`controllable`为0的项目）。
  - `nocredential`……执行`connect`时，OS 中没有保存的凭据（或连接时需要输入）。不会显示 OS 的连接对话框。
  - `denied`……未获许可。由于 OS 设置或账户限制（登录时间、账户禁用、密码过期、拨入权限、身份验证被拒绝、访问被拒绝），或者在`connect`前的连接确认中被拒绝。
  - `timeout`……未在`--timeout`指定的时间内连接（正在进行的连接会被取消）。
  - `other`……以上情况之外的失败，例如无法连接服务器或无法解析名称。
- **Reference4**: OS 错误代码。在 Windows 中为 RAS 错误代码（raserror.h）。原因为`notfound`或`notcontrollable`时，以及并非 OS 错误时，值为0。

**対応:** SSP 2.9.53
