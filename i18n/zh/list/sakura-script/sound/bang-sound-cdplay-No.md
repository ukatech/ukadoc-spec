# `\![sound,cdplay,トラックNo.]`

**カテゴリ:** 声音命令

由 SSP 播放音乐 CD。如果未放入音乐 CD，则忽略该命令。<br />
播放期间也会忽略 `\_V`。播放期间，即使用 `\![sound,cdplay,トラックNo.]` 指定其他音轨，也会被忽略。应先用 `\![sound,stop]` 停止播放，再指定下一首音轨。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\![sound,cdplay,3]音楽CDの3番目のトラックを再生する。
```
