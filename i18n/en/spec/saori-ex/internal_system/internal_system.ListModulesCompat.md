# ListModulesCompat

**カテゴリ:** internal_system

Returns a list of [compatibility module](../compat.md) names. Each name is the DLL name without `.dll` (such as `string`) and can be passed directly to `Module` in Direct SSTP.<br />
[ListModules](internal_system.ListModules.md) returns only modules whose names begin with `internal_`, so use this function to look up compatibility module names. The same name cannot appear in both lists.<br />
This also includes compatibility modules such as `dsaudio` that ghosts do not substitute for DLL loading.

- **Arguments**: None

The names of functions (commands) in compatibility modules can be looked up with [ListFunctions](internal_system.ListFunctions.md). [Describe](internal_system.Describe.md) cannot be used with compatibility modules.

## 記述例

```
Argument0: ListModulesCompat

→ Result: houchi,freeze,clipcopy,textcopy,saori_ip,saori_cpuid,mciaudio,mciaudior,dsaudio,cpuusage,httpc,string,hanayu,osuwari,bln
→ Value0: houchi
→ Value1: freeze
…
```

**対応:** SSP 2.9.40
