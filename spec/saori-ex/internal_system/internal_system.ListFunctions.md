# ListFunctions

**カテゴリ:** internal_system

指定したモジュールの関数名の一覧を返す。

- 内蔵モジュール（`internal_`で始まる名前）は、関数名を正規の綴り（大文字小文字）で返す。
- \[SSP 2.9.40\] [互換モジュール](../compat.md)は、`Argument0`に渡せる命令名を返す（`string`なら`match`、`replace`、`trim`など）。綴りは小文字で、受け付ける命令の有無を調べるためのものである。引数の数や意味は返さず、[Describe](internal_system.Describe.md)も使えない。<br />
  `Argument0`が命令名でない互換モジュール（`houchi` `freeze` `clipcopy` `textcopy` `saori_cpuid` `httpc`）は、返す名前がないので、結果が空の204になる。
- 登録のない名前は400（`unknown module`）。

SSP 2.9.39以前は、互換モジュールの名前を渡すと400（`unknown module`）だった。

- **Argument1**: モジュール名（大文字小文字は区別しない）。内蔵モジュールは[ListModules](internal_system.ListModules.md)、互換モジュールは[ListModulesCompat](internal_system.ListModulesCompat.md)で調べられる。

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
