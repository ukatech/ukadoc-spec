# `\![execute,ping,パラメータ1,パラメータ2,...]`

**カテゴリ:** 未分類指令

對指定的主機執行 ping。支援 IPv6。<br />
參數如下。

- --host=主機名稱或 IP
- --ttl=TTL……封包存活時間（可路由的次數），預設為 255
- --count=傳送次數……預設為 3
- --size=傳送大小……（啟用 --data 時，--size 無效）預設為 32
- --timeout=逾時時間（ms）……預設為 5000
- --df=(true|false)……true 表示封包不可分割，false 表示可分割，預設為 false
- --data=字串……嵌入 ICMP Echo 資料欄位的字串（會轉換為 UTF-8）
- --event=事件或識別子……指定以 On 開頭的字串時，會觸發該事件（取代後述事件）

執行期間及執行後的事件規格，請參閱 [OnPingProgress](../../shiori-event/other-communication/OnPingProgress.md) 和 [OnPingComplete](../../shiori-event/other-communication/OnPingComplete.md)。

**対応:** SSP

## 記述例

```sakurascript
\![execute,ping,--host=ssp.shillest.net,--event=pingテスト]ばぐとら研究所にデフォルト設定でpingを打つ。
```
