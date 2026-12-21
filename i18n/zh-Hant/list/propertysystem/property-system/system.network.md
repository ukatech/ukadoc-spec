# system.network.(キー)

**カテゴリ:** 屬性系統

網路連線的狀態。(キー)可填入的字串如下。

- **status**: 網路連線狀態。為 online（已連線）或 offline（未連線）。
- **ipaddress**: 本機 IP 位址。
- **type**: 連線類型。為 bluetooth、cellular、ethernet、none、wifi、wimax、other、unknown 其中之一。
- **cost**: 連線的費用類別。為 unknown（未知）、unrestricted（無限制）、fixed（固定費率）、variable（按用量計費）其中之一。
- **downlink**: 下行最大鏈路速度（Mbps）。
- **downlink.estimate**: 下行預估鏈路速度（Mbps）。根據實測計算出的較保守估計值。
- **rx**: 累計接收量（位元組）。為 SSP 啟動以來的總量，啟動時為 0。重新啟動 SSP 後會歸零。為十進位整數。（SSP 2.9.51 以後）
- **tx**: 累計傳送量（位元組）。其他與`rx`相同。（SSP 2.9.51 以後）
- **rx.rate**: 接收速度（位元組/秒）。為最近 5 秒的平均值。為十進位整數。沒有連線時會降為 0。（SSP 2.9.51 以後）
- **tx.rate**: 傳送速度（位元組/秒）。其他與`rx.rate`相同。（SSP 2.9.51 以後）

`rx`、`tx`、`rx.rate`、`tx.rate`是對外連線（`status`、`type`、`downlink`等所顯示的連線）的流量。計算範圍為該連線的所有通訊（包括 SSP 以外的應用程式通訊），與 OS 計數器的計算範圍相同。例如 Wi-Fi 的數值可能比通訊內容的大小稍多。即使切換連線（例如從 Wi-Fi 切換為有線），累計值也不會歸零，而會繼續加上新連線的流量。`status`為 offline 期間，累計值不會增加。<br />
請注意單位。`downlink`使用 Mbps（位元），`rx`、`tx`、`rx.rate`、`tx.rate`使用位元組。下行使用率可透過`rx.rate * 8 / (downlink * 1000000)`計算。<br />
在 SSP 2.9.51 以前的 SSP 中，讀取這些鍵會得到空字串。

各介面卡的狀態以及 VPN 等連線設定檔可透過[system.network.adapter.(キー)](system.network.adapter.md)讀取。

**対応:** SSP 2.8.17
