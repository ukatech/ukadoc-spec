# `\![execute,ping,パラメータ1,パラメータ2,...]`

**カテゴリ:** 未分類コマンド

指定したホストにpingを打つ。IPv6対応。<br />
パラメータは以下の通り。

- **--host=ホスト名またはIP**: 宛先。省略できない。
- **--ttl=TTL**: パケット生存期間（何回ルーティングできるか）。省略時は255。
- **--count=送信回数**: 1～100。省略時は3。
- **--size=送信サイズ**: バイト数。1～5000。省略時は32。`--data=`を指定したときは無視される。
- **--timeout=タイムアウト**: 1回ごとの待ち時間（ミリ秒）。最大99999。省略時は5000。
- **--df=(true|false)**: trueでパケット分割不能、falseで分割可。省略時はfalse。
- **--data=文字列**: ICMP Echoのデータフィールドに埋め込む文字列(UTF-8に変換される)。省略時は、`--size=`の大きさのデータをSSPが用意する。
- **--event=イベントまたは識別子**: Onではじまる文字列を指定すると(後述のイベントの替わりに)そのイベントが起きる。省略時は後述のイベントが起き、識別子は空になる。

動作中・動作後のイベントに関する仕様は[OnPingProgress](../../shiori-event/other-communication/OnPingProgress.md)・[OnPingComplete](../../shiori-event/other-communication/OnPingComplete.md)を参照。

**対応:** SSP

## 記述例

```sakurascript
\![execute,ping,--host=ssp.shillest.net,--event=pingテスト]ばぐとら研究所にデフォルト設定でpingを打つ。
```
