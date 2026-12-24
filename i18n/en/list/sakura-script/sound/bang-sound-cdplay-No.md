# `\![sound,cdplay,トラックNo.]`

**カテゴリ:** Sound command

SSP plays an audio CD. This command is ignored if no audio CD is inserted.<br />
`\_V` is ignored during playback. Specifying another track with `\![sound,cdplay,トラックNo.]` during playback is also ignored. Stop playback with `\![sound,stop]` before specifying the next track.

**対応:** SSP / Ninix

## 記述例

```sakurascript
\![sound,cdplay,3]音楽CDの3番目のトラックを再生する。
```
