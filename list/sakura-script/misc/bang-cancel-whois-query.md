# `\![cancel,whois-get,クエリ]`

**カテゴリ:** 未分類コマンド

進行中の[whois-get](bang-execute-whois-get-query.md)をキャンセルする。キャンセルされたものは[OnExecuteWhoisFailure](../../shiori-event/other-communication/OnExecuteWhoisFailure.md)のReference4が`artificial`になる。

- クエリ……取得開始時に指定したクエリと同じ文字列(前後の空白は無視される)。

**対応:** SSP 2.9.53
