# OnExecuteHTTPFailure

**カテゴリ:** その他通信イベント

execute-httpで取得エラーした際に発生。ReferenceはCompleteと同じ。ただし次の点が異なる。

- **Reference3**: --nofileオプションがある場合は取得したデータの中身、そうでない場合は保存先のファイルのフルパス。エラー応答(4xxや5xxなど)の本文が入るのは`--keep-error-body`を付けたときだけで、付けなければ--nofileのときは空になり、--fileのときのファイルの中身は変わらない。\[2.9.47\]
- **Reference4**: 失敗の理由か、HTTPのステータス番号(404、500など)。理由には timeout、fileio、readonly、artificial(中断)、parse、virusdetect、toomanyredirect、downloading、paramerror、error がある。[\[失敗理由\]](../network-update/caption_updateresultfailure.md)も参照。
- **Reference6**: 応答を受け取れたときの応答ヘッダ。--keep-error-bodyの指定の有無にかかわらず入る。

\[2.8.90\] 同じURLの取得がすでに進行中の場合、後から出したリクエストは実行されずこのイベント(Reference4=downloading)が発生する。それ以前はタグが黙って無視されていた。

**対応:** SSP / Ninix
