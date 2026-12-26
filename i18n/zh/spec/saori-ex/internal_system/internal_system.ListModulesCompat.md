# ListModulesCompat

**カテゴリ:** internal_system

返回[兼容模块](../compat.md)的名称列表。名称是去掉`.dll`的DLL名称（如`string`），可直接传给Direct SSTP的`Module`。<br />
[ListModules](internal_system.ListModules.md)只返回名称以`internal_`开头的模块，因此兼容模块的名称通过此函数查询。两个列表中不会出现相同的名称。<br />
也包括`dsaudio`这类ghost不会替换DLL加载的兼容模块。

- **参数**: 无

兼容模块的函数（命令）名称可通过[ListFunctions](internal_system.ListFunctions.md)查询。[Describe](internal_system.Describe.md)不能用于兼容模块。

## 記述例

```
Argument0: ListModulesCompat

→ Result: houchi,freeze,clipcopy,textcopy,saori_ip,saori_cpuid,mciaudio,mciaudior,dsaudio,cpuusage,httpc,string,hanayu,osuwari,bln
→ Value0: houchi
→ Value1: freeze
…
```

**対応:** SSP 2.9.40
