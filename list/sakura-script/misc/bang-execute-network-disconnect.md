# `\![execute,network,disconnect,名前,オプション...]`

**カテゴリ:** 未分類コマンド

接続プロファイル（VPN・PPPoEなど）を切る。つなぐときは[`\![execute,network,connect]`](bang-execute-network-connect.md)を使う。引数・完了イベント・実行できる条件は`connect`と同じなので、そちらを参照すること。ただし次の点が異なる。

- **--timeout=ミリ秒**: `connect`の待ち時間なので、`disconnect`には関係しない。
- 切るのは、その接続プロファイルの接続だけ。下の物理回線は切れない。
- 接続中でなければ、何もせずに成功になる。接続の途中なら、つなぎかけを取り消す。
- `connect`の前に出る「ネットワーク接続問い合わせ」の確認は、`disconnect`では出ない。
- `nocredential`は`connect`だけの失敗の理由。
- 切る要求も、ゴースト名つきでSSPのネットワークログに残る。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,disconnect,Corp VPN]VPNを切る。
```
