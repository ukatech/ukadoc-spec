# x-ukagaka-link 方案

\[目前仅限SSP\] 为了通过一次点击从网站执行操作，提供了名为x-ukagaka-link的URL方案。<br />
字符串必须使用UTF-8字符编码，并经过URL编码。<br />
写法如下。

- **x-ukagaka-link:type=event&ghost=(ghost名称)&info=(附加信息)**: 打开URL时会触发[OnXUkagakaLinkOpen](../../list/shiori-event/url-drop/OnXUkagakaLinkOpen.md)事件。<br />
  (ghost名称)与descript.txt中的name或sakura.name相同，(附加信息)内为任意字符串。<br />
  \[2.9.41\] 如果SSP未运行，通过此链接启动时会启动(ghost名称)指定的ghost，并在启动后向该ghost通知事件。如果同时指定了`--ghost`选项，则优先使用该选项。如果没有对应的ghost，则启动通常的启动ghost，且不通知事件。<br />
  如果SSP已经运行，则只通知正在运行的ghost。即使指定的ghost未运行，也不会额外启动它。<br />
  示例：[x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding](x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding)
- **x-ukagaka-link:type=install&url=(编码后的URL)**: 打开URL时，安装指定URL处的NAR文件。<br />
  (编码后的URL)是经过URL编码的NAR文件地址。<br />
  示例：[x-ukagaka-link:type=install&url=http%3A%2F%2Fssp.shillest.net%2Fghost%2Fbonsyou.nar](x-ukagaka-link:type=install&url=http%3A%2F%2Fssp.shillest.net%2Fghost%2Fbonsyou.nar)
- **x-ukagaka-link:type=homeurl&url=(编码后的URL)**: \[2.5.76\] 打开URL时，将指定的URL识别为更新目标URL，以与network update相同的方式获取文件，然后安装。<br />
  (编码后的URL)是经过URL编码的NAR文件地址。<br />
  示例：[x-ukagaka-link:type=homeurl&url=http%3A%2F%2Fms.shillest.net%2Fghost%2Fghost%2Fmobilemaster%2F](x-ukagaka-link:type=homeurl&url=http%3A%2F%2Fms.shillest.net%2Fghost%2Fmobilemaster%2F)
