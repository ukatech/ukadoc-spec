# ListFunctions

**カテゴリ:** internal_system

Returns a list of function names for the specified module.

- Built-in modules (names beginning with `internal_`) return function names with their canonical spelling and capitalization.
- \[SSP 2.9.40\] [Compatibility modules](../compat.md) return command names that can be passed to `Argument0` (such as `match`, `replace`, and `trim` for `string`). The names are lowercase and are intended to check which commands are supported. The number and meaning of arguments are not returned, and [Describe](internal_system.Describe.md) cannot be used either.<br />
  Compatibility modules for which `Argument0` is not a command name (`houchi` `freeze` `clipcopy` `textcopy` `saori_cpuid` `httpc`) have no names to return, so the result is an empty 204 response.
- An unregistered name returns 400 (`unknown module`).

In SSP 2.9.39 and earlier, passing the name of a compatibility module returned 400 (`unknown module`).

- **Argument1**: Module name (case-insensitive). Built-in modules can be looked up with [ListModules](internal_system.ListModules.md), and compatibility modules with [ListModulesCompat](internal_system.ListModulesCompat.md).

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
