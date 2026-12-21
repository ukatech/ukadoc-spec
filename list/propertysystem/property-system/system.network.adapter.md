# system.network.adapter.(キー)

**カテゴリ:** プロパティシステム

ネットワークアダプタと、接続プロファイル（VPN・PPPoEなど）の一覧と、それぞれの状態。[system.network.(キー)](system.network.md)が「外へ出る回線」を1つだけ示すのに対して、こちらは接続していないものも含めて並べる。読み取り専用。

- **system.network.adapter.count**: 一覧の件数。
- **system.network.adapter.index(ID).(キー)**: ID番目（0始まり）の項目。IDの範囲は0から count - 1 まで。並びは、接続プロファイルが先で、そのあとにアダプタが続く。OSの状態によって並びが変わることがあるので、ゴーストは名前で引くほうがよい。
- **system.network.adapter(名前).(キー)**: 名前で引く。大文字小文字は区別しない。同じ名前が複数あるときは、先頭の項目（接続プロファイルが先）になる。名前に`(`や`)`が入っていてもよい。

(キー)に入る文字列は以下の通り。

- **name**: 名前。ゴーストが項目を指すときの鍵になる。Windowsでは、接続プロファイル（RASの電話帳エントリ）はその名前、アダプタはOSが表示する名前（`Wi-Fi`など）。
- **type**: 種類。ethernet、wifi、vpn、ppp、cellular、bluetooth、other のいずれか。接続プロファイルは、VPNなら vpn、PPPoE・ダイヤルアップなら ppp。他社のVPNソフト（WireGuard・OpenVPNなど）が作るアダプタは vpn にならず、other などになる。
- **status**: 状態。connected（接続中）、connecting（接続の途中）、disconnected（切断）、disconnecting（切断の途中）、unknown（不明）のいずれか。Windowsでは disconnecting にはならない。
- **ipaddress**: IPアドレス。バイト値1区切りで、IPv4・IPv6が並ぶ。接続していないときは空。ループバックとリンクローカルのアドレスは含まない。
- **downlink**: 下り方向のリンク速度（Mbps）。書式は[system.network.(キー)](system.network.md)のdownlinkと同じ。不明は-1。
- **uplink**: 上り方向のリンク速度（Mbps）。不明は-1。
- **controllable**: 1なら、[`\![execute,network,connect]`](../../sakura-script/misc/bang-execute-network-connect.md)・[`\![execute,network,disconnect]`](../../sakura-script/misc/bang-execute-network-disconnect.md)で接続・切断できる。それ以外は0。Windowsでは接続プロファイル（VPN・PPPoE・ダイヤルアップ）だけが1で、物理アダプタと、他社のVPNソフトのアダプタは0。
- **default**: 1なら、外へ出る既定の経路を持つ。[system.network.(キー)](system.network.md)の`status`・`type`・`downlink`などが示す回線と同じ。なければすべて0。

一覧に載らないもの: ループバック、OS内部の仮想アダプタ（Teredo・6to4・IP-HTTPSなどのトンネル、Wi-Fi Directの仮想アダプタ）。MACアドレスとSSIDは取れない（無線LANは、種類がwifiのアダプタとして載るだけで、接続先のネットワークは分からない。OSの位置情報の許可も要らない）。<br />
存在しない名前・IDや、キーの綴り違いは、取得に失敗する（空文字列にはならない）。<br />
値は直近約1秒以内に調べたもの。状態が変わったことは[OnNetworkAdapterChange](../../shiori-event/os-state/OnNetworkAdapterChange.md)で通知される。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![get,property,OnProp,system.network.adapter.count,system.network.adapter(Corp VPN).status,system.network.adapter(Corp VPN).controllable]
```
