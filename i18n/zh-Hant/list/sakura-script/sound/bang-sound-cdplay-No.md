# `\![sound,cdplay,トラックNo.]`

**カテゴリ:** 音效指令

由 SSP 播放音樂 CD。若未放入音樂 CD，則忽略此指令。<br />
播放期間，`\_V` 也會被忽略。即使在播放期間以 `\![sound,cdplay,トラックNo.]` 指定其他音軌，也會被忽略。請先使用 `\![sound,stop]` 停止播放，再指定下一個音軌。

**対応:** SSP / Ninix

## 記述例

```sakurascript
\![sound,cdplay,3]音楽CDの3番目のトラックを再生する。
```
