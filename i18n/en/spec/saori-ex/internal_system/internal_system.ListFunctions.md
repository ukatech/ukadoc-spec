# ListFunctions

**カテゴリ:** internal_system

Returns a list of function names for the specified module.

- For built-in modules (names beginning with `internal_`), returns function names with canonical spelling and capitalization.
- \[SSP 2.9.40\] For [compatibility modules](../compat.md), returns instruction names that can be passed in `Argument0` (such as `match`, `replace`, and `trim` for `string`). The names are lowercase and are intended for checking which instructions are accepted. The number and meaning of arguments are not returned, and [Describe](internal_system.Describe.md) cannot be used.<br />
  Compatibility modules where `Argument0` is not an instruction name (`houchi` `clipcopy` `textcopy` `saori_cpuid` `httpc`) have no names to return, so the result is an empty 204.
- An unregistered name returns 400 (`unknown module`).

In SSP 2.9.39 and earlier, passing a compatibility module name returned 400 (`unknown module`).

- **Argument1**: Module name (case-insensitive). Built-in modules can be checked with [ListModules](internal_system.ListModules.md), and compatibility modules with [ListModulesCompat](internal_system.ListModulesCompat.md).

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
