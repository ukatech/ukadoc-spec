# `\![execute,ping,パラメータ1,パラメータ2,...]`

**カテゴリ:** 未分類指令

對指定的主機執行 ping。支援 IPv6。<br />
參數如下。

- **--host=主機名稱或IP**: 目的地。不可省略。
- **--ttl=TTL**: 封包存活時間（可路由的次數）。省略時為 255。
- **--count=傳送次數**: 1～100。省略時為 3。
- **--size=傳送大小**: 位元組數。1～5000。省略時為 32。指定 `--data=` 時會被忽略。
- **--timeout=逾時時間**: 每次的等待時間（毫秒）。最大為 99999。省略時為 5000。
- **--df=(true|false)**: true 表示封包不可分割，false 表示可分割。省略時為 false。
- **--data=字串**: 嵌入 ICMP Echo 資料欄位的字串（會轉換為 UTF-8）。省略時，SSP 會準備 `--size=` 指定大小的資料。
- **--event=事件或識別子**: 指定以 On 開頭的字串時，會觸發該事件（取代後述事件）。省略時會觸發後述事件，識別子為空。

執行期間及執行後的事件規格請參閱 [OnPingProgress](../../shiori-event/other-communication/OnPingProgress.md)、[OnPingComplete](../../shiori-event/other-communication/OnPingComplete.md)。

**対応:** SSP

## 記述例

```sakurascript
\![execute,ping,--host=ssp.shillest.net,--event=pingテスト]ばぐとら研究所にデフォルト設定でpingを打つ。
```
