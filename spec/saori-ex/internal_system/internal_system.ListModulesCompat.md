# ListModulesCompat

**カテゴリ:** internal_system

[互換モジュール](../compat.md)の名前の一覧を返す。名前は、DLL名から`.dll`を除いたもの（`string`など）で、Direct SSTPの`Module`にそのまま渡せる。<br />
[ListModules](internal_system.ListModules.md)が返すのは名前が`internal_`で始まるモジュールだけなので、互換モジュールの名前は、この関数で調べる。2つの一覧に同じ名前は出ない。<br />
ゴーストが`dsaudio`のようにDLLのloadを差し替えない互換モジュールも含む。

- **引数**: なし

互換モジュールの関数（命令）の名前は、[ListFunctions](internal_system.ListFunctions.md)で調べられる。[Describe](internal_system.Describe.md)は、互換モジュールには使えない。

## 記述例

```
Argument0: ListModulesCompat

→ Result: houchi,freeze,clipcopy,textcopy,saori_ip,saori_cpuid,mciaudio,mciaudior,dsaudio,cpuusage,httpc,string,hanayu,osuwari,bln
→ Value0: houchi
→ Value1: freeze
…
```

**対応:** SSP 2.9.40
