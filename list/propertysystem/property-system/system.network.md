# system.network.(キー)

**カテゴリ:** プロパティシステム

ネットワーク接続の状態。(キー)に入る文字列は以下の通り。

- **status**: ネットワーク接続状態。online（接続あり）またはoffline（接続なし）。
- **ipaddress**: ローカルIPアドレス。
- **type**: 接続の種類。bluetooth、cellular、ethernet、none、wifi、wimax、other、unknown のいずれか。
- **cost**: 接続のコスト区分。unknown（不明）、unrestricted（無制限）、fixed（定額）、variable（従量制）のいずれか。
- **downlink**: 下り方向の最大リンク速度（Mbps）。
- **downlink.estimate**: 下り方向の推定リンク速度（Mbps）。実測に基づき算出される、より控えめな見積もり値。
- **rx**: 受信量の累計（バイト）。SSPを起動してからの合計で、起動した時点を0とする。SSPを再起動すると0に戻る。10進の整数。（SSP 2.9.51 以降）
- **tx**: 送信量の累計（バイト）。ほかは`rx`と同じ。（SSP 2.9.51 以降）
- **rx.rate**: 受信の速度（バイト/秒）。直近5秒の平均。10進の整数。接続がないあいだは0に落ちる。（SSP 2.9.51 以降）
- **tx.rate**: 送信の速度（バイト/秒）。ほかは`rx.rate`と同じ。（SSP 2.9.51 以降）

`rx`・`tx`・`rx.rate`・`tx.rate`は、外へ出る回線（`status`・`type`・`downlink`などが示す回線）の通信量である。数えるのは、その回線全体の通信（SSP以外のアプリの通信も含む）で、OSのカウンタが数えるものと同じ。たとえばWi-Fiでは、通信の内容より少し多めになることがある。回線が切り替わっても（Wi-Fiから有線へなど）累計は戻らず、新しい回線の通信を続けて足す。`status`がofflineのあいだは、累計は増えない。<br />
単位に注意。`downlink`はMbps（ビット）、`rx`・`tx`・`rx.rate`・`tx.rate`はバイトである。下りの使用率は`rx.rate * 8 / (downlink * 1000000)`で求められる。<br />
SSP 2.9.51より前のSSPでは、これらのキーを読むと空文字列になる。

アダプタごとの状態や、VPNなどの接続プロファイルは[system.network.adapter.(キー)](system.network.adapter.md)で読める。

**対応:** SSP 2.8.17
