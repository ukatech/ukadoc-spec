# `\![set,scaling,横倍率,縦倍率,オプション]`

**カテゴリ:** Surface command

Changes the surface scale over time.

- **Horizontal scale**: In percent. Clamped to the range -1000–1000. Required.
- **Vertical scale**: In percent. Has the same range as the horizontal scale. Defaults to the horizontal scale.
- **--time=milliseconds**: Duration of the change. If omitted or negative, it is 0 (the change is immediate). For backward compatibility, a number may be supplied as the third argument without `--time=`.
- **--wait**: Pauses script execution until the change is complete. Takes no value. If omitted, execution continues without waiting. Available in SSP 2.7.52 and later.

**対応:** CROW / SSP 2.7.31

## 記述例

```sakurascript
\![set,scaling,200,200,--time=2000]2秒かけて200%へ変化する（非同期）。
```

```sakurascript
\![set,scaling,200,200,--time=3000,--wait]3秒かけて200%へ変化する（完了まで待機）。
```

```sakurascript
\![set,scaling,100,100,--time=1000,--wait]1秒かけて等倍に戻す（完了まで待機）。
```
