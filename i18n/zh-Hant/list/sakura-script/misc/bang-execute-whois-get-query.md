# `\![execute,whois-get,クエリ,オプション,オプション,オプション...]`

**カテゴリ:** 未分類命令

使用[※選項](bang-execute-http-options-URL.note.md)進行whois（RFC 3912；TCP連接埠43）查詢，並將回應儲存至檔案。加上`--nofile`即可不建立檔案，透過事件接收內容。<br />
檔案以`whois_クエリ.txt`的名稱儲存於\[執行該命令的ghost資料夾\]/ghost/master/var資料夾中（可透過`--file=`變更）。每個查詢會產生不同的檔案。

取得結果會透過[OnExecuteWhoisComplete](../../shiori-event/other-communication/OnExecuteWhoisComplete.md)通知，失敗時則透過[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)通知。<br />
`--sync`與`--async`的處理方式與`http-get`相同，若兩者皆未指定，指令碼會暫停執行直到處理結束。由於回應可能需要一段時間，建議加上`--async`。

- 查詢……要查詢的網域名稱、IP位址或AS編號。
  - 網域名稱……寫成`example.com`的形式。也可以只指定如`com`的TLD。不區分大小寫，並會移除結尾的句點。日文網域名稱會轉換為punycode後再查詢。
  - IP位址……IPv4或IPv6。也可以像`192.0.2.0/24`一樣加上`/`和長度。
  - AS編號……如`AS15169`，以`AS`和十進位數字（32位元範圍內）表示。
  - 會移除前後空白。若包含空白、`/`、`%`、換行等，或格式不符，則不會進行查詢，而是將[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)的Reference4設為`paramerror`並回報失敗。
- 查詢對象……若未指定`--server=`，會先查詢`whois.iana.org`。接著前往回應中`refer:`（若無則為`whois:`）所指定的伺服器，再依序前往其回應中`Registrar WHOIS Server:`、`ReferralServer:`（`whois://`形式）、`Whois Server:`、`refer:`所指定的伺服器，不含IANA最多追蹤3個伺服器。最後取得回應的伺服器所提供的回應即為結果。已查詢過的伺服器不會再次查詢。若追蹤的對象查詢失敗，則以其前一個伺服器的回應作為結果（IANA查詢失敗則仍為失敗）。<br />
  已取得回應的伺服器會依查詢順序列於事件的Reference6中。
- 只有`whois.denic.de`（.de）不會以一般查詢傳回註冊詳細資料，因此查詢時會加上`-T dn,ace `前綴。

可用選項如下。其他選項（`--header=`、`--cookie=`、`--insecure`、`--info`等僅對HTTP有意義的選項）會被忽略。

- `--server=サーバー`……要查詢的whois伺服器。如`whois.verisign-grs.com`、`whois.example.net:4343`、`[2001:db8::1]:43`，指定主機名稱或IP位址，並視需要在後面加上連接埠號碼。只查詢指定的伺服器，不追蹤回應中的參照對象。
- `--sync=識別ID`、`--async=識別ID`、`--file=ファイル名`、`--nofile=文字コード`、`--nodescript`、`--timeout=秒数`、`--ipv4`、`--ipv6`……參見[※選項](bang-execute-http-options-URL.note.md)。`--timeout`指定連線及每次接收的等待時間（最多300秒，省略時為15秒）。

回應會以伺服器傳回的原始位元組序列儲存至檔案（不轉換字元編碼）。使用`--nofile`接收內容時，請以`--nofile=Shift_JIS`等形式指定取得資料的字元編碼（省略時為UTF-8）。由於各whois伺服器的字元編碼不盡相同，出現亂碼時請指定編碼。接收的內容上限為128KB，超過的部分會被截斷（檔案則會儲存全部內容；回應上限為2MB）。<br />
回應內容不會經過格式化。由於各伺服器的格式不同，請在ghost端讀取。

執行中的查詢可透過[`\![cancel,whois-get,クエリ]`](bang-cancel-whois-query.md)取消。若相同查詢已在進行中，之後發出的查詢不會執行，[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)的Reference4會設為`downloading`。

!!! note "註"
    僅能從ghost的指令碼執行（無法從外部SSTP執行，與`http-get`相同）。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,whois-get,example.com,--async=OnWhoisDone,--nofile]example.comのwhoisを、IANAから登録事業者のサーバーまで辿って調べる。結果はOnWhoisDoneのReference3に入る。
```

```sakurascript
\![execute,whois-get,192.0.2.1,--server=whois.arin.net,--async=OnWhoisDone,--nofile,--timeout=10]whois.arin.netだけに、192.0.2.1を問い合わせる。10秒応答がなければ失敗する。
```
