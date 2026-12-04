# `\![embed,イベント名,r0,r1,r2...]`

**カテゴリ:** Event command

A special tag that **embeds** the result of an event in place of this tag in the currently running script.<br />
The options work the same way as in `\![raise]`: the third and subsequent arguments are stored in Reference0 and subsequent references, in order.

When a running script encounters an `\![embed]` tag, it calls the specified event. If a result (Result) is returned, the entire `\![embed]` tag is replaced with the result string, and script execution continues from the first character of that string.<br />
(This feature provides a more general and broadly applicable version of Satori's synchronous SAORI call mechanism, "sync", during script execution.)

After replacement, the executed portion remains in the script. For scripts that run for a long time by repeatedly using `\![embed]`, use [`\![embedrestart]`](bang-embedrestart-r0-r1-r2.md) to prevent the script from growing. \[SSP 2.9.43～\]

This was originally implemented for use with the property system: the property system call itself returns no result, and an `\![embed]` tag placed immediately after it dynamically changes the processing according to the result within a single script execution. However, it is not restricted to that use and can be used whenever processing needs to run synchronously with script execution.

**対応:** SSP / Ninix

## 記述例

```sakurascript
このトークの最後に、SHIORIイベント「OnEmbedTest」の実行結果が表示される。raiseと違いスクリプトが1つなので、スクリプト終了で効果が切れるさくらスクリプト(フォント変更など)が持続する。\![embed,OnEmbedTest]
```

```sakurascript
里々のテンプレートでこのスクリプトを実行した場合は、この文の後にランダムトークがくっつく。\![embed,OnTalk]
```
