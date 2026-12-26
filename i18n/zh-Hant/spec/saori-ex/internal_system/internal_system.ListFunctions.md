# ListFunctions

**カテゴリ:** internal_system

回傳指定模組的函式名稱清單。

- 內建模組（名稱以 `internal_` 開頭）會以正規拼法（大小寫）回傳函式名稱。
- \[SSP 2.9.40\] [相容模組](../compat.md)會回傳可傳入 `Argument0` 的指令名稱（例如 `string` 的 `match`、`replace`、`trim`）。名稱以小寫表示，用於確認是否接受該指令。不回傳引數的數量或意義，也無法使用 [Describe](internal_system.Describe.md)。<br />
  對於 `Argument0` 不是指令名稱的相容模組（`houchi` `freeze` `clipcopy` `textcopy` `saori_cpuid` `httpc`），由於沒有可回傳的名稱，因此會回傳結果為空的 204。
- 未註冊的名稱會回傳 400（`unknown module`）。

在 SSP 2.9.39 以前，傳入相容模組的名稱會回傳 400（`unknown module`）。

- **Argument1**: 模組名稱（不區分大小寫）。內建模組可透過 [ListModules](internal_system.ListModules.md) 查詢，相容模組可透過 [ListModulesCompat](internal_system.ListModulesCompat.md) 查詢。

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
