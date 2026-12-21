# OnExecuteNetworkComplete

**カテゴリ:** その他通信イベント

[`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md)・[`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md)が成功したときに発生。つなぐ・切る前から、すでにその状態だったときも成功になる。

- **Reference0**: --async・--eventオプションで指定した文字列。省略したときは空。
- **Reference1**: 接続プロファイルの名前。コマンドで指定した文字列そのもの。
- **Reference2**: `connect`または`disconnect`。

--asyncでOnから始まるIDを指定した場合、イベント名は\[指定したID\]になる(失敗は\[指定したID\]Failure)。<br />
接続の状態の変化は[OnNetworkAdapterChange](../os-state/OnNetworkAdapterChange.md)、回線全体の変化は[OnNetworkStatusChange](../os-state/OnNetworkStatusChange.md)でも通知される。これらのイベントの発生順は決まっていない。

**対応:** SSP 2.9.53
