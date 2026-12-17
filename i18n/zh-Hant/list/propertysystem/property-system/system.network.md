# system.network.(鍵)

**カテゴリ:** 屬性系統

網路連線的狀態。(鍵)可填入的字串如下。

- **status**: 網路連線狀態。online（已連線）或 offline（未連線）。
- **ipaddress**: 本機 IP 位址。
- **type**: 連線類型。為 bluetooth、cellular、ethernet、none、wifi、wimax、other、unknown 其中之一。
- **cost**: 連線的費率類別。為 unknown（未知）、unrestricted（無限制）、fixed（固定費率）、variable（按量計費）其中之一。
- **downlink**: 下行方向的最大連線速度（Mbps）。
- **downlink.estimate**: 下行方向的估計連線速度（Mbps）。根據實際測量計算出的較保守估計值。
- **rx**: 接收量的累計值（位元組）。為 SSP 啟動後的總量，啟動時為 0。重新啟動 SSP 後會重設為 0。十進位整數。（SSP 2.9.51 以後）
- **tx**: 傳送量的累計值（位元組）。其他與 `rx` 相同。（SSP 2.9.51 以後）
- **rx.rate**: 接收速度（位元組／秒）。最近 5 秒的平均值。十進位整數。未連線期間會降為 0。（SSP 2.9.51 以後）
- **tx.rate**: 傳送速度（位元組／秒）。其他與 `rx.rate` 相同。（SSP 2.9.51 以後）

`rx`、`tx`、`rx.rate`、`tx.rate` 是對外連線（`status`、`type`、`downlink` 等所表示的連線）的流量。計算的是該連線的全部通訊量（包括 SSP 以外的應用程式通訊量），與作業系統計數器的計算範圍相同。例如在 Wi-Fi 上，計算結果可能比通訊內容的大小略多。即使連線切換（例如從 Wi-Fi 切換為有線連線），累計值也不會重設，而會繼續加上新連線的通訊量。`status` 為 offline 期間，累計值不會增加。<br />
請注意單位。`downlink` 使用 Mbps（位元），`rx`、`tx`、`rx.rate`、`tx.rate` 使用位元組。下行使用率可用 `rx.rate * 8 / (downlink * 1000000)` 計算。<br />
在 SSP 2.9.51 之前的 SSP 版本中，讀取這些鍵會得到空字串。

**対応:** SSP 2.8.17
