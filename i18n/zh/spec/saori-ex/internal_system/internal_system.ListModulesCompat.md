# ListModulesCompat

**カテゴリ:** internal_system

返回[兼容模块](../compat.md)的名称列表。名称是从 DLL 名称中去掉`.dll`后得到的字符串（如`string`），可以直接传给 Direct SSTP 的`Module`。<br />
[ListModules](internal_system.ListModules.md)只返回名称以`internal_`开头的模块，因此请使用此函数查询兼容模块的名称。两个列表中不会出现相同的名称。<br />
也包括`dsaudio`等 ghost 不会替换 DLL 加载的兼容模块。

- **参数**: 无

可以通过[ListFunctions](internal_system.ListFunctions.md)查询兼容模块的函数（命令）名称。[Describe](internal_system.Describe.md)不能用于兼容模块。

## 記述例

```
Argument0: ListModulesCompat

→ Result: houchi,clipcopy,textcopy,saori_ip,saori_cpuid,mciaudio,mciaudior,dsaudio,cpuusage,httpc,string,hanayu,osuwari
→ Value0: houchi
→ Value1: clipcopy
…
```

**対応:** SSP 2.9.40
