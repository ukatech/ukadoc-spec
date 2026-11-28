# ListModules

**カテゴリ:** internal_system

内蔵モジュールの名前の一覧を返す（`internal_system`自身も含む）。<br />
返るのは名前が`internal_`で始まるモジュールだけである。[互換モジュール](../compat.md)は出ない。その名前は[ListModulesCompat](internal_system.ListModulesCompat.md)で調べる。

- **引数**: なし

## 記述例

```
Argument0: ListModules

→ Result: internal_crypto,internal_random,internal_time,internal_data,internal_text,internal_jwt,internal_system,internal_file
→ Value0: internal_crypto
→ Value1: internal_random
…
```

**対応:** SSP 2.9.14
