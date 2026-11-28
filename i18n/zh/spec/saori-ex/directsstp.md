# SAORI over DirectSSTP

## 发送方法

与[Direct SSTP](../sstp/direct.md)一样，使用`WM_COPYDATA`（`dwData = 9801`），在`lpData`中放入SAORI/1.0请求而不是SSTP请求，然后发送到自己的ghost窗口（[FMO](../fmo-mutex/index.md)的`hwnd`）。<br />
窗口和`WM_COPYDATA`的处理方式（通过SendMessage系列函数发送、`cbData`等）与Direct SSTP相同。

```
EXECUTE SAORI/1.0
Module: internal_crypto
Charset: UTF-8
Sender: YAYA
SecurityLevel: Local
HWnd: 1234
Argument0: Digest
Argument1: sha256
Argument2: abc
```

- **Module**: 【必需】要调用的模块名称。写作去掉DLL文件名中的`.dll`后的形式（例如`internal_crypto`、`string`）。不区分大小写。<br />
  缺少时返回400（`ErrorDescription: invalid parameter`），模块未知时返回400（`ErrorDescription: unknown module`）。
- **HWnd**: 接收响应的窗口。省略时使用`WM_COPYDATA`的`wParam`所指定的窗口（与Direct SSTP的SSTP规则相同）。
- **Charset**: 请求的字符编码。响应也以相同的字符编码返回。
- **SecurityLevel**: 在Direct SSTP中始终按`Local`处理（不查看此头字段的值）。
- **Sender**: 调用方的名称。baseware不使用此字段。
- **Argument\[n\]**: 参数。与SAORI/1.0相同。

## 接收响应

响应通过`WM_COPYDATA`（`dwData = 9801`）返回到`HWnd`（或`wParam`）所指定的窗口。内容是以`SAORI/`开头的SAORI/1.0响应。<br />
baseware在处理请求期间发送响应，因此响应会在发送方的SendMessage返回之前到达。

## 接受的传输方式

SAORI over DirectSSTP只通过Direct SSTP接受请求。<br />
通过套接字SSTP或SSTP over HTTP发送SAORI/1.0请求时，会返回`SAORI/1.0 400 Bad Request`和`ErrorDescription: direct sstp only`（在SSTP over HTTP中，此响应作为HTTP 200的正文返回）。<br />
SAORI请求不会记录在SSTP日志中。

## 调用方ghost

发送到ghost窗口时，该ghost就是调用方。<br />
发送到baseware主窗口等情况下，如果无法确定调用方ghost，则按“无ghost”处理（不会像Direct SSTP的SSTP那样以当前显示的ghost代替）。不使用ghost的处理正常运行，依赖ghost的处理（通过事件返回结果的[异步调用](async.md)、以ghost文件夹为基准的相对路径等）返回400（`ErrorDescription: ghost required`）。<br />
不查看`ReceiverGhostName` / `ReceiverGhostHWnd` / `ReceiverGhostUUID`头字段。

## 防止混淆响应

baseware将以`SAORI/`（以及`SSTP/`）开头的接收内容视为响应，不作为请求处理。

## 功能检测

要确认模块是否可用，可以发送附带`Module`的`GET Version SAORI/1.0`。可用时返回`SAORI/1.0 200 OK`（在SSP中为`Result: SSP Internal`）。<br />
不支持此扩展的SSP（2.9.12及以前版本）会将SAORI/1.0请求解析为SSTP请求，并返回SSTP错误（`GET Version`返回`SSTP/1.0 501 Not Implemented`，`EXECUTE`返回`SSTP/1.0 400 Bad Request`）。<br />
发送方应判定“响应不以`SAORI/1.0 200`开头则不可用”以及“没有响应则不可用”。<br />
SSP的内置模块及其函数列表可通过[internal_system](internal_system/index.md)获取（\[SSP 2.9.40\] 也可获取[兼容模块](compat.md)的名称）。函数接受的选项和算法名称（包括较新SSP中增加的选项和算法名称）可通过[Describe](internal_system/internal_system.Describe.md)查询。

## ErrorDescription

失败时，响应会通过`ErrorDescription`头字段附带失败原因（固定的英语字符串）。此头字段不在SAORI/1.0原始规范中，而是仿照SHIORI/3.0中的同名头字段。<br />
所有模块通用的失败原因如下。其他原因请参阅各模块的说明。

- **direct sstp only**: 400。通过Direct SSTP以外的方式发送时。
- **unknown module**: 400。`Module`指定的模块不存在时。
- **unknown function**: 400。函数名（`Argument0`）在模块中不存在时。
- **ghost required**: 400。无法确定调用方ghost，却请求了依赖ghost的处理时。
- **invalid parameter**: 400。缺少`Module`、缺少参数或参数有误。

兼容模块（兼容DLL形式的SAORI）可能按照原作的行为返回不带`ErrorDescription`的400。

## 不能写入头字段值的内容

SAORI的头字段值中不能写入换行符和开头、结尾的空白字符（可以写入逗号）。对于此类数据，请在内置模块中使用`--data-in=base64`等[格式](internal.md#バイト列の入力の形式)传递。
