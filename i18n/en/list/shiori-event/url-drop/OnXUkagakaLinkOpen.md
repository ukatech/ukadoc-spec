# OnXUkagakaLinkOpen

**カテゴリ:** URL drop event

The specified ghost is notified when a web association in the following format is opened or dropped.<br />
x-ukagaka-link:type=event&ghost=("name" or "sakura.name" in descript.txt)&info=(string passed in Reference0)<br />
The character encoding must be UTF-8, and the string must be URL-encoded.<br />
Example: [x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding](x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding)<br />
*SecurityLevel is always external.*<br />
\[2.9.41\] If SSP is not running when launched from this link, it launches the specified ghost and notifies it after startup. If SSP is already running, it notifies only running ghosts and does not launch any additional ghosts.

- **Reference0**: The string specified after info= (URL-decoded)

**対応:** SSP
