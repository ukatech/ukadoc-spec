# OnExecuteRDAPFailure

**カテゴリ:** その他通信イベント

[`\![execute,rdap-get]`](../../sakura-script/misc/bang-execute-rdap-get-query.md)で取得エラーした際に発生。ReferenceはCompleteと同じ。ただし[OnExecuteHTTPFailureと同じ](OnExecuteHTTPFailure.md)点(Reference3・Reference4・Reference6。エラー応答の本文は`--keep-error-body`を付けたときだけ入る)に加えて、次の点が異なる。

- **Reference4**: 失敗の理由か、HTTPのステータス番号(404など)。存在しないドメイン名などは、RDAPサーバーが404を返す。理由は[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)と同じに、次のものが加わる。[\[失敗理由\]](../network-update/caption_updateresultfailure.md)も参照。
  - `paramerror`……クエリの書き方が合わない、または`--server=`の指定が正しくない。問い合わせはしていない。
  - `noserver`……IANAのbootstrapに、そのクエリを受けるRDAPサーバーが載っていない(`--server=`がないときだけ)。
  - `parse`……bootstrapを取得できたが、読めなかった。
  - `downloading`……同じクエリの問い合わせがすでに進行中だった。

**対応:** SSP 2.9.53
