# OnExecuteWhoisFailure

**カテゴリ:** その他通信イベント

[`\![execute,whois-get]`](../../sakura-script/misc/bang-execute-whois-get-query.md)で問い合わせに失敗した際に発生。ReferenceはCompleteと同じ。ただし次の点が異なる。

- **Reference3**: --nofileオプションがある場合は空、そうでない場合は保存先のファイルのフルパス(ファイルは作られない)。
- **Reference4**: 失敗の理由。次のいずれか。[\[失敗理由\]](../network-update/caption_updateresultfailure.md)も参照。
  - `paramerror`……クエリの書き方が合わない、または`--server=`の指定が正しくない。問い合わせはしていない。
  - `timeout`……接続できない、またはタイムアウトした(応答がない)。
  - `artificial`……[`\![cancel,whois-get,クエリ]`](../../sakura-script/misc/bang-cancel-whois-query.md)などによる中断。
  - `downloading`……同じクエリの問い合わせがすでに進行中だった(後から出した方が失敗する)。
  - `readonly`・`fileio`……保存先のファイルを開けない・書き込めない。
  - `error`……上のどれでもない失敗。
- **Reference6**: 空。

IANAから辿ったときに、2つ目以降のサーバーへの問い合わせだけが失敗した場合は、失敗にならず、手前のサーバーの応答が[OnExecuteWhoisComplete](OnExecuteWhoisComplete.md)で通知される。

**対応:** SSP 2.9.53
