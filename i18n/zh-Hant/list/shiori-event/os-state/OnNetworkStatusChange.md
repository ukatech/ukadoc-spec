# OnNetworkStatusChange

**カテゴリ:** OS 狀態事件

網路連線狀態改變時發生。<br />
僅在啟動後立即以 NOTIFY 通知。

- **Reference0**: online 或 offline。
- **Reference1**: 指派給目前機器的 IP 位址，以每個位元組為單位分隔的數值清單。
- **Reference2**: 連線類型。 \[SSP 2.4.22\]<br />
  bluetooth : Bluetooth<br />
  cellular : 行動網路或一般 PPP（不含 PPPoE 等）<br />
  ethernet : Ethernet（有線區域網路）<br />
  none : 無連線<br />
  wifi : 無線區域網路<br />
  wimax : WiMAX<br />
  other : 其他不明類型<br />
  unknown : 偵測失敗
- **Reference3**: 表示連線下載端最大傳輸速度的數值，單位為 Mbps。 \[SSP 2.4.22\]
- **Reference4**: 表示連線下載端預估有效傳輸速度的數值，單位為 Mbps。 \[SSP 2.5.26\]<br />
  在無法取得傳輸統計資料的環境中，或統計值不正確時，與 Reference3 的值相同。
- **Reference5**: 通知連線是否為依流量計費的連線。 \[SSP 2.6.15\]<br />
  unknown : 未設定／不明<br />
  unrestricted : 完全無限制使用<br />
  fixed : 有資料用量上限的定額制<br />
  variable : 依流量計費<br />
  在 Windows 10/11 設定「計量付費連線」時，值為 fixed。

目前的值也可透過 [system.network.(キー)](../../propertysystem/property-system/system.network.md) 讀取。各介面卡的狀態變化由 [OnNetworkAdapterChange](OnNetworkAdapterChange.md) 通知。

**対応:** SSP
