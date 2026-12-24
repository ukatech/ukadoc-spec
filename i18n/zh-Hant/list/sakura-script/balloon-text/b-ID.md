# `\b[ID番号]`

**カテゴリ:** balloon、文字指令

將目前 scope 的 balloon 變更為指定 ID 編號的 balloon。<br />
奇數保留給顯示在角色右側的 balloon，因此只能使用 ID 0 或偶數。<br />
使用 `\b[-1]` 隱藏 balloon。

自 SSP 2.6.34 起，若寫成 `\b[ID1,--fallback=ID2,--fallback=ID3]`，則 ID1 不存在時使用 ID2，ID2 也不存在時使用 ID3。省略 `--fallback` 或所有 ID 均不存在時，balloon 不會變更。

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\b[2]本体側のトークをバルーン2番に表示する。バルーンによって実装状況は異なり、バルーン2番が存在しない場合もある。SSP同梱バルーン「SSPデフォルト+」では、本体側バルーン2番は表示文字数の多い大きなバルーンとなるが、サイズの決まりはないため、これを使う際は推奨バルーンを指定する・専用バルーンを同梱するなどが必要。
```
