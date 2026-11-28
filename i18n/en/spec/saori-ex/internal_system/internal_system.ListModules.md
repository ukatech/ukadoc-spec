# ListModules

**カテゴリ:** internal_system

Returns a list of built-in module names (including `internal_system` itself).<br />
Only modules whose names begin with `internal_` are returned. [Compatibility modules](../compat.md) are not included. Use [ListModulesCompat](internal_system.ListModulesCompat.md) to check their names.

- **Arguments**: None

## 記述例

```
Argument0: ListModules

→ Result: internal_crypto,internal_random,internal_time,internal_data,internal_text,internal_jwt,internal_system,internal_file
→ Value0: internal_crypto
→ Value1: internal_random
…
```

**対応:** SSP 2.9.14
