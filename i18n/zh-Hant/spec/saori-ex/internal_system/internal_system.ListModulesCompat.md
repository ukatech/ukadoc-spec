# ListModulesCompat

**カテゴリ:** internal_system

回傳[相容模組](../compat.md)的名稱清單。名稱是 DLL 名稱去除 `.dll` 後的部分（例如 `string`），可直接傳入 Direct SSTP 的 `Module`。<br />
由於 [ListModules](internal_system.ListModules.md) 只回傳名稱以 `internal_` 開頭的模組，因此相容模組的名稱需透過此函式查詢。兩個清單不會出現相同名稱。<br />
也包含 ghost 不會替換 DLL 載入程序的相容模組，例如 `dsaudio`。

- **引數**: 無

相容模組的函式（指令）名稱可透過 [ListFunctions](internal_system.ListFunctions.md) 查詢。[Describe](internal_system.Describe.md) 無法用於相容模組。

## 記述例

```
Argument0: ListModulesCompat

→ Result: houchi,freeze,clipcopy,textcopy,saori_ip,saori_cpuid,mciaudio,mciaudior,dsaudio,cpuusage,httpc,string,hanayu,osuwari,bln
→ Value0: houchi
→ Value1: freeze
…
```

**対応:** SSP 2.9.40
