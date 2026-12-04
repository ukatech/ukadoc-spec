# `\![embedrestart,イベント名,r0,r1,r2...]`

**カテゴリ:** Event command

A special tag that calls an event like [`\![embed]`](bang-embed-r0-r1-r2.md), but instead of embedding the result at the tag's position, **makes the result alone a new script and restarts execution from its first character**.<br />
The options work the same way as in `\![raise]`: the third and subsequent arguments are stored in Reference0 and subsequent references, in order.

If a result (Result) is returned, the previous script is discarded, both before this tag (the executed portion) and after it (the portion not yet executed). If no result is returned, the tag does nothing and execution continues after it, as with `\![embed]`.

Execution continues as a single script, so effects that end when the script ends, such as scope and font changes, are retained, as is the reference time for `\__w[ミリ秒]` (the start of the script or the preceding `\__w[clear]`). When using `\__w` to mark regular intervals, specify cumulative times from the reference time, as with `\![embed]`.

Because `\![embed]` appends the result while retaining the executed portion, a script that runs for a long time by repeatedly using `\![embed]` (such as an animation loop) grows with each repetition and continues to consume memory. With `\![embedrestart]`, only the last returned result remains.

In versions of SSP that do not support this tag, it works as a normal `\![embed]`.

**対応:** SSP 2.9.43

## 記述例

```sakurascript
\0\s[0]\![embedrestart,OnLoopFrame]
```

If OnLoopFrame returns a script that calls itself after processing one frame, the result is a loop in which the script does not grow. The following example shows what OnLoopFrame returns when Reference0 (the frame number) is 20 in a loop that advances one frame every 50 milliseconds. `\__w` specifies the time of the next frame (frame 21) as a cumulative value from the start of the script.

```sakurascript
\i[100]\__w[1050]\![embedrestart,OnLoopFrame,21]
```
