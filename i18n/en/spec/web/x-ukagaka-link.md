# x-ukagaka-link scheme

\[Currently SSP only\] The x-ukagaka-link URL scheme allows actions to be triggered from a website with one click.<br />
The string must use UTF-8 encoding and be URL-encoded.<br />
The format is as follows.

- **x-ukagaka-link:type=event&ghost=(ゴースト名)&info=(追加情報)**: Opening the URL triggers the [OnXUkagakaLinkOpen](../../list/shiori-event/url-drop/OnXUkagakaLinkOpen.md) event.<br />
  (ゴースト名) is the same as name or sakura.name in descript.txt, and (追加情報) is an arbitrary string.<br />
  \[2.9.41\] If SSP is not running when launched from this link, it starts the ghost specified by (ゴースト名) and sends the event to that ghost after startup. If the `--ghost` option is also specified, it takes precedence. If no matching ghost exists, the default startup ghost is launched and the event is not sent.<br />
  If SSP is already running, the event is sent only to a running ghost. If the specified ghost is not running, it is not started.<br />
  Sample: [x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding](x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding)
- **x-ukagaka-link:type=install&url=(エンコード済URL)**: Opening the URL installs the NAR file at the specified URL.<br />
  (エンコード済URL) is the URL-encoded location of the NAR file.<br />
  Sample: [x-ukagaka-link:type=install&url=http%3A%2F%2Fssp.shillest.net%2Fghost%2Fbonsyou.nar](x-ukagaka-link:type=install&url=http%3A%2F%2Fssp.shillest.net%2Fghost%2Fbonsyou.nar)
- **x-ukagaka-link:type=homeurl&url=(エンコード済URL)**: \[2.5.76\] Opening the URL treats the specified URL as the update URL, retrieves the files in the same way as a network update, and then installs them.<br />
  (エンコード済URL) is the URL-encoded location of the NAR file.<br />
  Sample: [x-ukagaka-link:type=homeurl&url=http%3A%2F%2Fms.shillest.net%2Fghost%2Fghost%2Fmobilemaster%2F](x-ukagaka-link:type=homeurl&url=http%3A%2F%2Fms.shillest.net%2Fghost%2Fmobilemaster%2F)
