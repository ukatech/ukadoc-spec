# ListModules

**カテゴリ:** internal_system

回傳內建模組的名稱清單（包含 `internal_system` 本身）。<br />
只會回傳名稱以 `internal_` 開頭的模組，不包含[相容模組](../compat.md)。相容模組的名稱可透過 [ListModulesCompat](internal_system.ListModulesCompat.md) 查詢。

- **引數**: 無

## 記述例

```
Argument0: ListModules

→ Result: internal_crypto,internal_random,internal_time,internal_data,internal_text,internal_jwt,internal_system,internal_file
→ Value0: internal_crypto
→ Value1: internal_random
…
```

**対応:** SSP 2.9.14
