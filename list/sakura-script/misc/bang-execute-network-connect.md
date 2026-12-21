# `\![execute,network,connect,名前,オプション...]`

**カテゴリ:** 未分類コマンド

接続プロファイル（VPN・PPPoEなど）をつなぐ。切るときは[`\![execute,network,disconnect]`](bang-execute-network-disconnect.md)を使う。

処理はスクリプトの実行を止めずに進み（常に非同期）、終わると[OnExecuteNetworkComplete](../../shiori-event/other-communication/OnExecuteNetworkComplete.md)、失敗すると[OnExecuteNetworkFailure](../../shiori-event/other-communication/OnExecuteNetworkFailure.md)が起きる。

- **名前**: 接続プロファイルの名前。[system.network.adapter(名前).name](../../propertysystem/property-system/system.network.adapter.md)で調べられるもので、`controllable`が1のものだけが対象になる。大文字小文字は区別しない。`--name=名前`でも指定できる。
- **--async=識別ID**: 完了イベントのReference0に入る識別子。`On`ではじまる文字列を指定すると、イベント名がその文字列になる（失敗は`識別IDFailure`）。`--event=識別ID`も同じ意味。
- **--timeout=ミリ秒**: つながるまでの待ち時間。省略時は60000（最大600000）。時間内につながらなければ、つなぎかけを取り消して`timeout`で失敗する。単位がミリ秒なのは、`http-get`などの`--timeout`（秒）と違う。

OSに保存されている資格情報だけでつなぐ。保存されていなければ、OSの接続ダイアログは出さずに`nocredential`で失敗する。すでに接続中なら、何もせずに成功になる。<br />
つなぐ要求は、ゴースト名つきでSSPのネットワークログに残る。<br />
つなぎかけの最中にゴーストを閉じる・切り替えると、つなぎかけは取り消される（イベントは起きない）。

SSPの設定「接続(1)」の「ネットワーク接続問い合わせ」で、ネットに接続されていない状態の時の確認や、接続を禁止する時刻の指定をしているとき、それに当たるなら接続の前に確認が出る。拒否すると`denied`で失敗する。

!!! note "注"
    ゴーストのスクリプトからだけ実行できる（外部のSSTPからは実行できない。業務用のVPNなどを外から切られないため）。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,connect,Corp VPN,--async=OnVpnConnected]VPNにつなぐ。つながるとOnVpnConnectedが起きる。
```
