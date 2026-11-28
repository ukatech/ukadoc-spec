# internal_system

Lists built-in modules and describes how to call their functions. Use it from scripts to check which functions, options, and algorithm names are available.<br />
`ListModules` returns only modules whose names begin with `internal_`. \[SSP 2.9.40\] Use `ListModulesCompat` to check the names of [compatibility modules](../compat.md).<br />
The results of `ListModules` / `ListModulesCompat` / `ListFunctions` are returned as a comma-separated list in `Result` and individually in `Value0` onward. The order has no significance.

## 一覧

- [ListModules](internal_system.ListModules.md)
- [ListModulesCompat](internal_system.ListModulesCompat.md)
- [ListFunctions](internal_system.ListFunctions.md)
- [Describe](internal_system.Describe.md)
