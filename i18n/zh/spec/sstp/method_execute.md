# 方法：EXECUTE

使用 EXECUTE 方法可以获取 ghost 的各种信息，以及执行不通过 Sakura Script 的各种命令。<br />
执行此方法时，ghost 不会说话，但内部状态可能会被改写。

## EXECUTE 示例

```
EXECUTE SSTP/1.1
Charset: UTF-8
Sender: SSTPクライアント
Command: GetName
```

## request 专用头部

- **Command 或 Command\[param1,param2...\]**: 要执行的命令。执行的内容和返回的信息将在下文说明。<br />
  方括号及其后的部分用于指定传递给待执行命令的参数。
- **Reference\* \[SSP\]**: 也可以使用 Reference0 及后续头部指定参数，而不使用方括号。

有关 Command 头部可指定的字符串及 response 的“附加数据”中返回的结果，请参见下文。

## Command 头部可指定的命令及返回的附加数据

- **GetName**: 运行中的 ghost 的（`\0`名）、（`\1`名），以逗号分隔
- **GetNames \[SSP\]**: 当前已安装的 `\0` 名称列表。以换行分隔，以空行结束。
- **GetFMO \[SSP 2.5.57\] \[有远程限制\]**: 获取与 [FMO](../fmo-mutex/index.md) 内容相同的信息。<br />
  但仅限于通过 SSTP 通信的应用程序内部管理的信息，与由同时运行的多个应用程序共享的原始 FMO 不同。<br />
  主要用于没有窗口、无法发送 Direct SSTP 的控制台应用程序等，使其仅通过 Socket SSTP 利用 ReceiverGhostHWnd 头部实现相当于 Direct SSTP 的功能。<br />
  以换行分隔，以空行结束。<br />
  对于远程请求，各路径信息会被省略，头部和 hwnd 会被替换为虚拟值。
- **GetGhostName \[SSP\]**: 运行中的 ghost 本体的名称（descript.txt 的 name）
- **GetShellName \[SSP\]**: 运行中的 ghost 当前使用的 shell 的名称
- **GetBalloonName \[SSP\]**: 运行中的 ghost 当前使用的 balloon 的名称
- **GetVersion**: baseware（运行中的软件）的版本
- **GetGhostNameList \[SSP 2.6.53\]**: SSP 识别的所有 ghost 的名称（descript.txt 的 name）列表，以换行分隔
- **GetShellNameList \[SSP 2.6.53\]**: 运行中的 ghost 识别的所有 shell 的名称（descript.txt 的 name）列表，以换行分隔
- **GetBalloonNameList \[SSP 2.6.53\]**: SSP 识别的所有 balloon 的名称（descript.txt 的 name）列表，以换行分隔
- **GetHeadlineNameList \[SSP 2.6.53\]**: SSP 识别的所有 headline 的名称（descript.txt 的 name）列表，以换行分隔
- **GetPluginNameList \[SSP 2.6.53\]**: SSP 识别的所有 plugin 的名称（descript.txt 的 name）列表，以换行分隔
- **GetGhostUUIDList \[SSP 2.9.35\]**: SSP 识别的所有 ghost 的 [UUID](../../list/propertysystem/property-system/general-property/uuid.md) 列表，以换行分隔。顺序与 GetGhostNameList 相同。<br />
  **GetBalloonUUIDList \[SSP 2.9.35\]**: 所有 balloon 的 UUID。顺序与 GetBalloonNameList 相同。<br />
  **GetShellUUIDList \[SSP 2.9.35\]**: 运行中的 ghost 识别的所有 shell 的 UUID。顺序与 GetShellNameList 相同。<br />
  UUID 按照 [metainfo-standard](https://ukatech.shillest.net/metainfo-standard/) 的步骤从 descript.txt 的值计算得出（与属性系统的 `uuid` 相同）。
- **GetGhostMetaInfoList \[SSP 2.9.35\]**: SSP 识别的所有 ghost 的 metainfo 文件夹 URL 列表，以换行分隔。顺序与 GetGhostNameList 相同。<br />
  **GetBalloonMetaInfoList \[SSP 2.9.35\]**: 所有 balloon 的 metainfo 文件夹 URL。顺序与 GetBalloonNameList 相同。<br />
  **GetShellMetaInfoList \[SSP 2.9.35\]**: 运行中的 ghost 识别的所有 shell 的 metainfo 文件夹 URL。顺序与 GetShellNameList 相同。<br />
  使用 descript.txt 的 [metainfo](../../descript/ghost/descript-txt/metainfo.md) 的值。如果没有，则使用从 [githubrepo](../../descript/ghost/descript-txt/githubrepo.md) 导出的 URL（默认分支视为 `master`）。两者都没有时为空行。
- **GetShortVersion \[SSP 2.6.53\]**: baseware（运行中的软件）的版本（仅含以句点分隔的版本号）<br />
  可与 [version.json](https://ssp.shillest.net/archive/version.json) 的 ssp.full.version 等直接比较，以检查是否为最新版本
- **GetStatus \[SSP 2.8.94\]**: 运行中的 ghost 当前的运行状态。内容与 SHIORI/3.0 request 的 Status 头部及属性系统的 [currentghost.status](../../list/propertysystem/property-system/currentghost.status.md) 相同。<br />
  符合多个状态时以逗号分隔。各值的含义请参见 [※SHIORI Status 头部](../../list/propertysystem/property-system/currentghost.status.md)。<br />
  不符合任何状态时无附加数据（状态码 200）<br />
  \[SSP 2.9.39\] EXECUTE 的 GetStatus 还包含 `scriptbusy`（有等待播放的脚本或正在播放）。`talking` 在队列中脚本之间的间隙，以及接收脚本后到开始播放之前会消失，但 `scriptbusy` 会保留。SEND 的响应在脚本加入队列后返回，因此紧接着读取时一定能看到该状态。SHIORI/3.0 request 的 Status 头部和 `currentghost.status` 中不包含该状态（为了不改变 ghost 侧的判断）。
- **SetTimeShift \[SSP 2.9.39\] \[不可远程使用\]**: 不通过 ghost 的脚本，同步设置“当前时间的虚拟更改”（时间机器）的时间差。用于测试依赖日期或时间的 ghost。<br />
  参数0：指定时间差。格式与 [`\![timemachine,set,値]`](../../list/sakura-script/misc/bang-timemachine-set-value.md) 的值相同（`+秒` / `-秒` / `0` / ISO8601 格式的日期时间）。不是将值加到当前时间差上，而是将时间差设为该值。<br />
  仅在启动 SSP 时附带 `--allow-timemachine-control` 才会接受。未附带时不执行任何操作，以 420 失败，并在错误日志中记录警告。不能远程执行（420）。省略值或无法解析时以 400 失败（时间差不变）。<br />
  成功时，在附加数据中返回设置后的时间差（秒，带符号整数）（状态码 200）。收到响应时，时间差已生效，属性 `system.os.timeshift` 也会返回该值。时间差仅在本次运行期间有效，不会保存到设置中。
- **Quiet \[不可远程使用\]**: 保持静默，直到执行 Restore 或经过 16 秒。无附加数据（状态码为 200 系列时成功）
- **Restore**: 解除 Quiet。无附加数据（状态码为 200 系列时成功）
- **CompressArchive \[SSP 2.7.23\] \[不可远程使用\]**: 将指定文件夹中的文件压缩为 ZIP 文件。如果压缩目标的扩展名为 `.7z`，则使用 7z 格式，否则使用 ZIP 格式（即使指定 `.lzh` 或 `.cab`，内容也是 ZIP）。不包含隐藏文件和隐藏文件夹。<br />
  参数0：压缩文件名（指定完整路径，不可使用相对路径）<br />
  参数1：待压缩文件夹的完整路径<br />
  参数2及以后：选项（可省略）<br />
  选项如下。<br />
  --event=事件标识符……指定事件标识符后，返回响应后继续压缩，完成时触发事件。标识符以 On 开头时触发该标识符对应的事件，否则触发 OnCompressArchiveComplete 或 OnCompressArchiveFailure。省略时，在处理完成前不会返回响应。<br />
  --password=密码……使用指定密码启用 AES 加密 ZIP。<br />
  有关操作完成后的事件规格，请参见 [OnCompressArchiveComplete](../../list/shiori-event/other/OnCompressArchiveComplete.md) 和 [OnCompressArchiveFailure](../../list/shiori-event/other/OnCompressArchiveFailure.md)。<br />
  \[SSP 2.9.25\] 从 SAORI over DirectSSTP 也可以调用 [internal_file 的 CompressArchive](../saori-ex/internal_file/internal_file.CompressArchive.md)（也可以使用相对路径和 `/` 分隔符）。<br />
  \[SSP 2.9.33\] 参数1不是文件夹（例如文件路径）时，不进行压缩并以 400 失败（如果附带了 `--event=`，则以 `invalid parameter` 触发失败事件（OnCompressArchiveFailure，或标识符后附加 `Failure` 的事件））。在此之前，传入文件路径会导致压缩失败（`file not found`）。<br />
  出于安全考虑，压缩目标仅限于 SSP 管理的文件夹（ghost 文件夹、balloon 文件夹等在“文件夹”设置中指定的位置）及其下级目录。<br />
  此外，由于此限制可能适时加强，最好限定在存放 ghost 自身数据的文件夹及其下级目录内。<br />
  无附加数据（状态码为 200 系列时成功）
- **ExtractArchive \[SSP 2.7.23\] \[不可远程使用\]**: 解压指定的归档文件。除 ZIP 外，还可解压 7z、tar 等格式（支持的格式请参见 [internal_file 的 ExtractArchive](../saori-ex/internal_file/internal_file.ExtractArchive.md#対応する形式)）。<br />
  参数0：压缩文件名（指定完整路径，不可使用相对路径）<br />
  参数1：解压目标文件夹的完整路径<br />
  参数2及以后：选项（可省略）<br />
  选项如下。<br />
  --event=事件标识符……指定事件标识符后，返回响应后继续解压，完成时触发事件。标识符以 On 开头时触发该标识符对应的事件，否则触发 OnExtractArchiveComplete 或 OnExtractArchiveFailure。省略时，在处理完成前不会返回响应。<br />
  --password=密码……使用指定密码解压。\[SSP 2.9.26\] 不显示密码输入对话框。需要密码但未指定或密码错误时，不显示对话框直接失败（响应为 500，如果指定了事件，则触发标识符＋Failure 或 [OnExtractArchiveFailure](../../list/shiori-event/other/OnExtractArchiveFailure.md)）。\[SSP 2.9.25\] 及以前的版本会忽略此选项并显示对话框。<br />
  \[SSP 2.9.26\] 即使指定包含 `..` 的绝对路径作为解压目标，如果解析结果位于 SSP 管理的文件夹之外，也会被拒绝（此前可以解压到管理范围之外）。<br />
  有关操作完成后的事件规格，请参见 [OnExtractArchiveComplete](../../list/shiori-event/other/OnExtractArchiveComplete.md) 和 [OnExtractArchiveFailure](../../list/shiori-event/other/OnExtractArchiveFailure.md)。<br />
  \[SSP 2.9.25\] 从 SAORI over DirectSSTP 也可以调用 [internal_file 的 ExtractArchive](../saori-ex/internal_file/internal_file.ExtractArchive.md)（也可以使用相对路径和 `/` 分隔符）。<br />
  出于安全考虑，解压目标仅限于 SSP 管理的文件夹（ghost 文件夹、balloon 文件夹等在“文件夹”设置中指定的位置）及其下级目录。<br />
  此外，由于此限制可能适时加强，最好限定在存放 ghost 自身数据的文件夹及其下级目录内。<br />
  无附加数据（状态码为 200 系列时成功）
- **DumpSurface \[SSP 2.5.98\] \[不可远程使用\]**: 将合成后的 surface 图像输出到指定目录。参数与 [`\![execute,dumpsurface]`](../../list/sakura-script/misc/bang-execute-dumpsurface-ID-prefix-ID-ID.md) 相同。<br />
  但不能指定事件 ID，须按目录、scope ID、surface 列表、prefix、从零位置裁切、动画 ID \[SSP 2.9.05\] 的顺序指定。<br />
  \[SSP 2.9.08\] 与 Sakura Script 版本相同，也可以使用 --dir= / --scope= / --surface= / --prefix= / --fromzero= / --animation= 的形式按任意顺序指定，并可与上述按顺序指定的方式混用（不以 -- 开头的参数按出现顺序依照上述顺序分配）。除目录外均可省略，省略 scope ID 时为 0。--event= 会被忽略。<br />
  由于 DumpSurface\[...\] 形式的参数中不能写逗号，包含逗号的 surface 列表应通过 Reference0 及后续头部指定。<br />
  请注意，在处理完成前不会返回响应。<br />
  无附加数据（状态码为 200 系列时成功）
- **MoveAsync \[SSP\] \[不可远程使用\]**: 不通过 Sakura Script，执行与 [`\![moveasync]`](../../list/sakura-script/surface/bang-moveasync.note.md) 相同的操作。参数指定方法与 Sakura Script 版本相同。<br />
  由于无法在 SSTP 超时前返回 response 且会导致死锁，因此不能执行不带 async 的 move。<br />
  无附加数据（状态码为 200 系列时成功）
- **SetTrayIcon \[SSP\] \[不可远程使用\]**: 不通过 Sakura Script，执行与 [`\![set,tasktrayicon]`](../../list/sakura-script/event/bang-set-tasktrayicon-.ico-duration-eq-runcount-eq.md) 相同的操作。参数指定方法与 Sakura Script 版本相同。<br />
  无附加数据（状态码为 200 系列时成功）
- **SetTrayBalloon \[SSP\] \[不可远程使用\]**: 不通过 Sakura Script，执行与 [`\![set,trayballoon]`](../../list/sakura-script/event/bang-set-trayballoon.md) 相同的操作。参数指定方法与 Sakura Script 版本相同。<br />
  无附加数据（状态码为 200 系列时成功）
- **SetProperty \[SSP\] \[不可远程使用\]**: 向[属性系统](../../list/propertysystem/index.md)写入值。<br />
  参数0：属性名称<br />
  参数1：要设置的值<br />
  无附加数据（状态码为 200 系列时成功）
- **GetProperty \[SSP\]**: 从[属性系统](../../list/propertysystem/index.md)读取值。<br />
  参数0：属性名称<br />
  附加数据为获取的属性值。
- **SetCookie**: 写入按 Sender 指定的客户端名称分别保存的通用数据存储区。<br />
  其用途类似于浏览器的“Cookie”。<br />
  参数0：Cookie 名称<br />
  参数1：要设置的值<br />
  无附加数据（状态码为 200 系列时成功）
- **GetCookie**: 从按 Sender 指定的客户端名称分别保存的通用数据存储区读取数据。<br />
  参数0：Cookie 名称<br />
  附加数据为获取的 Cookie 值。
