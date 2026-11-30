# OnXUkagakaLinkOpen

**カテゴリ:** URL拖放事件

打开或拖放下列格式的Web关联链接时，会通知指定的ghost。<br />
x-ukagaka-link:type=event&ghost=(descript.txt的"name"或"sakura.name")&info=(填入Reference0的字符串)<br />
字符编码固定为UTF-8，且须经过URL编码<br />
示例：[x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding](x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding)<br />
*SecurityLevel始终为external。*<br />
\[2.9.41\] 如果SSP未运行，通过此链接启动时会启动指定的ghost，并在启动后通知它。如果SSP已经运行，则只通知正在运行的ghost，不会额外启动ghost。

- **Reference0**: info=之后指定的字符串（已进行URL解码）

**対応:** SSP
