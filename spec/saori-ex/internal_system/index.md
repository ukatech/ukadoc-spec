# internal_system

内蔵モジュールの一覧と、関数の呼び方。どの関数が使えるか、どんなオプションやアルゴリズム名が使えるかを、スクリプトから確かめるのに使う。<br />
`ListModules`が返すのは、名前が`internal_`で始まるモジュールだけである。\[SSP 2.9.40\] [互換モジュール](../compat.md)の名前は、`ListModulesCompat`で調べる。<br />
`ListModules` / `ListModulesCompat` / `ListFunctions`の結果は`Result`にカンマ区切りで、`Value0`以降に1つずつ入る。並び順に意味はない。

## 一覧

- [ListModules](internal_system.ListModules.md)
- [ListModulesCompat](internal_system.ListModulesCompat.md)
- [ListFunctions](internal_system.ListFunctions.md)
- [Describe](internal_system.Describe.md)
