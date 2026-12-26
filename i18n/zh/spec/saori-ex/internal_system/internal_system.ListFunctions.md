# ListFunctions

**カテゴリ:** internal_system

返回指定模块的函数名列表。

- 内置模块（名称以`internal_`开头）返回函数名的规范拼写（区分大小写）。
- \[SSP 2.9.40\] [兼容模块](../compat.md)返回可传给`Argument0`的命令名（如`string`的`match`、`replace`、`trim`等）。名称均为小写，用于检查是否支持某个命令。不返回参数的数量或含义，也不能使用[Describe](internal_system.Describe.md)。<br />
  对于`Argument0`不是命令名的兼容模块（`houchi` `freeze` `clipcopy` `textcopy` `saori_cpuid` `httpc`），由于没有可返回的名称，结果为空的204。
- 未注册的名称返回400（`unknown module`）。

SSP 2.9.39及更早版本在传入兼容模块名称时返回400（`unknown module`）。

- **Argument1**: 模块名（不区分大小写）。内置模块可通过[ListModules](internal_system.ListModules.md)查询，兼容模块可通过[ListModulesCompat](internal_system.ListModulesCompat.md)查询。

## 記述例

```
Argument0: ListFunctions
Argument1: internal_jwt

→ Result: Sign,Verify
→ Value0: Sign
→ Value1: Verify
```

```
Argument0: ListFunctions
Argument1: osuwari

→ Result: start,stop
→ Value0: start
→ Value1: stop
```

**対応:** SSP 2.9.14
