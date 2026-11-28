# ListModulesCompat

**カテゴリ:** internal_system

Returns a list of [compatibility module](../compat.md) names. Each name is the DLL name without `.dll` (such as `string`) and can be passed directly to `Module` in Direct SSTP.<br />
[ListModules](internal_system.ListModules.md) returns only modules whose names start with `internal_`, so use this function to find compatibility module names. No name appears in both lists.<br />
This also includes compatibility modules, such as `dsaudio`, for which the ghost does not replace the DLL load.

- **Arguments**: None

The names of a compatibility module's functions (commands) can be found using [ListFunctions](internal_system.ListFunctions.md). [Describe](internal_system.Describe.md) cannot be used with compatibility modules.

## 記述例

```
Argument0: ListModulesCompat

→ Result: houchi,clipcopy,textcopy,saori_ip,saori_cpuid,mciaudio,mciaudior,dsaudio,cpuusage,httpc,string,hanayu,osuwari
→ Value0: houchi
→ Value1: clipcopy
…
```

**対応:** SSP 2.9.40
