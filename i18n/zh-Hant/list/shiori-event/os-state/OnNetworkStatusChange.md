# OnNetworkStatusChange

**カテゴリ:** OS 狀態事件

網路連線狀態變更時觸發。<br />
僅在啟動後立即以 NOTIFY 通知。

- **Reference0**: online 或 offline。
- **Reference1**: 目前所在電腦獲配的 IP 位址，以位元組值 1 分隔的清單。
- **Reference2**: 連線類型。 \[SSP 2.4.22\]<br />
  bluetooth : Bluetooth<br />
  cellular : 行動網路或一般 PPP（不含 PPPoE 等）<br />
  ethernet : Ethernet（有線 LAN）<br />
  none : 無連線<br />
  wifi : 無線 LAN<br />
  wimax : WiMAX<br />
  other : 其他未知類型<br />
  unknown : 偵測失敗
- **Reference3**: 表示連線下載端最大通訊速度的數值。單位為 Mbps。 \[SSP 2.4.22\]
- **Reference4**: 表示連線下載端預估有效通訊速度的數值。單位為 Mbps。 \[SSP 2.5.26\]<br />
  在無法取得通訊統計資料的環境中，或統計數值不準確時，會與 Reference3 的值相同。
- **Reference5**: 通知連線是否為計量付費連線。 \[SSP 2.6.15\]<br />
  unknown : 未設定／未知<br />
  unrestricted : 完全無限使用<br />
  fixed : 有資料用量上限的定額制<br />
  variable : 計量付費<br />
  在 Windows 10/11 中設定「計量付費連線」時，值會變成 fixed。

**対応:** SSP
