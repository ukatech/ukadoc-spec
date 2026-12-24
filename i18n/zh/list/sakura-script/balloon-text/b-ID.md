# `\b[ID番号]`

**カテゴリ:** balloon、文本命令

将当前 scope 的 balloon 更改为指定 ID 编号的 balloon。<br />
奇数编号保留给显示在角色右侧的 balloon，因此只能使用 0 或偶数 ID。<br />
使用 `\b[-1]` 隐藏 balloon。

从 SSP 2.6.34 起，写成 `\b[ID1,--fallback=ID2,--fallback=ID3]` 时，如果 ID1 不存在则使用 ID2，如果 ID2 也不存在则使用 ID3。省略 `--fallback` 或所有 ID 均不存在时，balloon 不变。

**対応:** Materia / SSP / CROW / Ninix

## 記述例

```sakurascript
\b[2]本体側のトークをバルーン2番に表示する。バルーンによって実装状況は異なり、バルーン2番が存在しない場合もある。SSP同梱バルーン「SSPデフォルト+」では、本体側バルーン2番は表示文字数の多い大きなバルーンとなるが、サイズの決まりはないため、これを使う際は推奨バルーンを指定する・専用バルーンを同梱するなどが必要。
```
