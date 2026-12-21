# OnExecuteNetworkFailure

**カテゴリ:** その他通信イベント

[`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md)・[`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md)が失敗したときに発生。ReferenceはCompleteと同じ。ただし次の点が異なる。

- **Reference3**: 失敗の理由。次のいずれか。
  - `notfound`……その名前の接続プロファイルがない。
  - `notcontrollable`……接続・切断できない項目（物理アダプタなど。`controllable`が0のもの）。
  - `nocredential`……`connect`で、OSに保存された資格情報がない（またはつなぐのに入力が要る）。OSの接続ダイアログは出ない。
  - `denied`……許可されていない。OSの設定やアカウントの制限（ログオン時間・アカウントの無効・パスワード期限・ダイヤルイン権限・認証の拒否・アクセス拒否）、または、`connect`の前に出る接続の確認で拒否された。
  - `timeout`……`--timeout`の時間内につながらなかった（つなぎかけは取り消される）。
  - `other`……上のどれでもない失敗。サーバーに届かない・名前が引けないなど。
- **Reference4**: OSのエラー番号。Windowsでは、RASのエラー番号（raserror.h）。理由が`notfound`・`notcontrollable`のときや、OSのエラーでないときは0。

**対応:** SSP 2.9.53
