# OnNetworkAdapterChange

**カテゴリ:** OS状態イベント

ネットワークアダプタや接続プロファイル（VPN・PPPoEなど）の状態が変わった際に発生。変わった項目ごとに1回ずつ起きる。[OnNetworkStatusChange](OnNetworkStatusChange.md)（外へ出る回線全体の変化）とは別のイベントで、どちらも発生しうる。起動直後のみNOTIFYで通知。

- **Reference0**: 項目の名前。[system.network.adapter(名前).name](../../propertysystem/property-system/system.network.adapter.md)と同じ。
- **Reference1**: 新しい状態。connected（接続中）、connecting（接続の途中）、disconnected（切断）、disconnecting（切断の途中）、unknown（不明）のいずれか。[status](../../propertysystem/property-system/system.network.adapter.md)と同じ。

SSPを起動した時点の状態は通知されず、起動してから起きた変化だけが通知される。つながっているのを新しく見つけたときは connected、一覧から消えたとき（接続を切ると、アダプタごと消えるVPNソフトなど）は disconnected になる。<br />
変化はOSからの通知（IPアドレスの変化など）と、1分ごとの確認で見つけるので、数秒遅れることがある。接続の途中の状態（connecting）は、見つけられないことがある。<br />
[`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect-disconnect.md)の完了を知らせる[OnExecuteNetworkComplete](../other-communication/OnExecuteNetworkComplete.md)とは、発生順が決まっていない。

**対応:** SSP 2.9.53
