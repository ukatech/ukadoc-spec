# `\![set,alpha,数値,オプション]`

**カテゴリ:** Surface command

Changes the opacity of the surface in the current scope. Effective until the ghost exits.

- **Value**: 0–100. 0 is fully transparent and 100 is opaque. Values above 100 are treated as 100. A negative value redraws the surface without changing its opacity. Required.
- **--time=milliseconds**: Duration of the change. If omitted or negative, it is 0 (the change is immediate). For backward compatibility, a number may be supplied as the second argument without `--time=`.
- **--wait**: Pauses script execution until the change is complete. Takes no value. If omitted, execution continues without waiting. Available in SSP 2.7.52 and later.

**対応:** SSP

## 記述例

```sakurascript
\0\![set,alpha,0]本体側が透明になり見えなくなる。\1\![set,alpha,50]相方側がだいたい半透明になる。
```

```sakurascript
\![set,alpha,50,--time=1000]1秒かけて透過度50へ変化する（非同期）。
```

```sakurascript
\![set,alpha,50,--time=2000,--wait]2秒かけて透過度50へ変化する（完了まで待機）。
```

```sakurascript
\![set,alpha,100,--time=1000,--wait]1秒かけて不透明に戻す（完了まで待機）。
```
