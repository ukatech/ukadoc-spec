# ListModules

**カテゴリ:** internal_system

返回内置模块的名称列表（包括`internal_system`自身）。<br />
只返回名称以`internal_`开头的模块，不包含[兼容模块](../compat.md)。兼容模块的名称通过[ListModulesCompat](internal_system.ListModulesCompat.md)查询。

- **参数**: 无

## 記述例

```
Argument0: ListModules

→ Result: internal_crypto,internal_random,internal_time,internal_data,internal_text,internal_jwt,internal_system,internal_file
→ Value0: internal_crypto
→ Value1: internal_random
…
```

**対応:** SSP 2.9.14
