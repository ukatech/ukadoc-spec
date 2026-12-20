# `\![execute,whois-get,クエリ,オプション,オプション,オプション...]`

**カテゴリ:** 未分类命令

使用[※选项](bang-execute-http-options-URL.note.md)进行whois（RFC 3912，TCP端口43）查询，并将响应保存到文件。指定`--nofile`时，可以不创建文件，通过事件接收内容。<br />
文件以`whois_クエリ.txt`为名称保存在\[执行命令的ghost的文件夹\]/ghost/master/var文件夹中（可用`--file=`更改）。每个查询使用不同的文件。

获取结果通过[OnExecuteWhoisComplete](../../shiori-event/other-communication/OnExecuteWhoisComplete.md)通知，失败时通过[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)通知。<br />
`--sync`和`--async`的处理方式与`http-get`相同，若均未指定，脚本执行将暂停至处理结束。由于响应可能需要一些时间，建议指定`--async`。

- 查询……要查询的域名、IP地址或AS编号。
  - 域名……写成`example.com`的形式。也可以只写`com`这样的TLD。不区分大小写，并会移除末尾的句点。日文域名会转换为punycode后查询。
  - IP地址……IPv4或IPv6。也可以像`192.0.2.0/24`一样附加`/`和长度。
  - AS编号……像`AS15169`一样，以`AS`和十进制数字（32位范围）书写。
  - 前后空白会被移除。包含空白、`/`、`%`、换行等的内容或格式不正确的内容，不会进行查询，而是以[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)的Reference4为`paramerror`报告失败。
- 查询目标……未指定`--server=`时，首先查询`whois.iana.org`。接着查询响应的`refer:`（没有时为`whois:`）中指定的服务器，再根据其响应中的`Registrar WHOIS Server:`、`ReferralServer:`（`whois://`形式）、`Whois Server:`、`refer:`继续查询；不含IANA，最多查询3个服务器。最后一个有响应的服务器所返回的内容即为结果。已查询过的服务器不会再次查询。如果后续查询失败，则以上一个服务器的响应为结果（IANA查询失败时仍视为失败）。<br />
  有响应的服务器按查询顺序列在事件的Reference6中。
- 仅对`whois.denic.de`（.de），由于普通查询不会返回注册详情，会在查询前加上`-T dn,ace `。

可用选项如下。其他选项（`--header=`、`--cookie=`、`--insecure`、`--info`等仅对HTTP有意义的选项）会被忽略。

- `--server=サーバー`……要查询的whois服务器。像`whois.verisign-grs.com`、`whois.example.net:4343`、`[2001:db8::1]:43`一样，填写主机名或IP地址，必要时在后面附加端口号。仅查询指定的服务器，不跟随响应中的引用目标。
- `--sync=識別ID`、`--async=識別ID`、`--file=ファイル名`、`--nofile=文字コード`、`--nodescript`、`--timeout=秒数`、`--ipv4`、`--ipv6`……参见[※选项](bang-execute-http-options-URL.note.md)。`--timeout`指定连接及每次接收的等待时间（最多300秒，省略时为15秒）。

响应以服务器返回的原始字节序列保存到文件（不进行字符编码转换）。使用`--nofile`接收内容时，像`--nofile=Shift_JIS`一样指定获取数据的字符编码（省略时为UTF-8）。不同whois服务器使用的字符编码各不相同，出现乱码时请指定编码。接收的内容最多为128KB，超出部分会被截断（文件中会保存全部内容；响应上限为2MB）。<br />
响应内容不会被格式化。由于各服务器的格式不同，请由ghost自行解析。

正在执行的请求可用[`\![cancel,whois-get,クエリ]`](bang-cancel-whois-query.md)取消。如果相同查询的请求已在进行，后发出的请求不会执行，[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)的Reference4为`downloading`。

!!! note "注"
    只能从ghost的脚本执行（不能从外部SSTP执行，与`http-get`相同）。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,whois-get,example.com,--async=OnWhoisDone,--nofile]example.comのwhoisを、IANAから登録事業者のサーバーまで辿って調べる。結果はOnWhoisDoneのReference3に入る。
```

```sakurascript
\![execute,whois-get,192.0.2.1,--server=whois.arin.net,--async=OnWhoisDone,--nofile,--timeout=10]whois.arin.netだけに、192.0.2.1を問い合わせる。10秒応答がなければ失敗する。
```
