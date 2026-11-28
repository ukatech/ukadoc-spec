# internal_system

内置模块列表及函数调用方式。用于从脚本中确认哪些函数可用，以及可以使用哪些选项和算法名称。<br />
`ListModules`只返回名称以`internal_`开头的模块。\[SSP 2.9.40\] [兼容模块](../compat.md)的名称通过`ListModulesCompat`查询。<br />
`ListModules` / `ListModulesCompat` / `ListFunctions`的结果以逗号分隔存入`Result`，并从`Value0`开始逐个存入。排列顺序没有特殊含义。

## 一覧

- [ListModules](internal_system.ListModules.md)
- [ListModulesCompat](internal_system.ListModulesCompat.md)
- [ListFunctions](internal_system.ListFunctions.md)
- [Describe](internal_system.Describe.md)
