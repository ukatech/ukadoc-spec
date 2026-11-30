# OnXUkagakaLinkOpen

**カテゴリ:** URLドロップイベント

下記形式のWeb関連づけを開いた、またはドロップした場合に、指定したゴーストに通知される。<br />
x-ukagaka-link:type=event&ghost=(descript.txtの"name"か"sakura.name")&info=(Reference0に入る文字列)<br />
文字コードはUTF-8固定＋URLエンコード済<br />
サンプル：[x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding](x-ukagaka-link:type=event&ghost=Emily&info=sweet-potato-feeding)<br />
*SecurityLevelは必ずexternalになる。*<br />
\[2.9.41\] SSPが起動していない状態でこのリンクから起動した場合は、指定したゴーストを起動し、起動後に通知する。すでにSSPが起動している場合は、起動中のゴーストにだけ通知し、ゴーストの追加起動はしない。

- **Reference0**: info=以降に指定した文字列(URLデコード済)

**対応:** SSP
