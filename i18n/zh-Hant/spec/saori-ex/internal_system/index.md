# internal_system

提供內建模組清單及函式的呼叫方式。可用於從指令碼確認有哪些函式、選項及演算法名稱可用。<br />
`ListModules` 只會回傳名稱以 `internal_` 開頭的模組。\[SSP 2.9.40\] [相容模組](../compat.md)的名稱可透過 `ListModulesCompat` 查詢。<br />
`ListModules` / `ListModulesCompat` / `ListFunctions` 的結果會以逗號分隔的形式放在 `Result` 中，並從 `Value0` 起逐一放入。排列順序沒有特定意義。

## 一覧

- [ListModules](internal_system.ListModules.md)
- [ListModulesCompat](internal_system.ListModulesCompat.md)
- [ListFunctions](internal_system.ListFunctions.md)
- [Describe](internal_system.Describe.md)
