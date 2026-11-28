# ListModulesCompat

**カテゴリ:** internal_system

回傳[相容模組](../compat.md)的名稱清單。名稱是 DLL 名稱去掉`.dll`的部分（例如`string`），可直接傳給 Direct SSTP 的`Module`。<br />
[ListModules](internal_system.ListModules.md)只回傳名稱以`internal_`開頭的模組，因此請用此函式查詢相容模組的名稱。兩份清單中不會出現相同的名稱。<br />
也包含 ghost 不會像`dsaudio`那樣替換 DLL 載入的相容模組。

- **引數**: 無

相容模組的函式（命令）名稱可用[ListFunctions](internal_system.ListFunctions.md)查詢。[Describe](internal_system.Describe.md)不能用於相容模組。

## 記述例

```
Argument0: ListModulesCompat

→ Result: houchi,clipcopy,textcopy,saori_ip,saori_cpuid,mciaudio,mciaudior,dsaudio,cpuusage,httpc,string,hanayu,osuwari
→ Value0: houchi
→ Value1: clipcopy
…
```

**対応:** SSP 2.9.40
