# OnNetworkStatusChange

**カテゴリ:** OS 状态事件

网络连接状态发生变化时触发。<br />
仅在启动后立即通过 NOTIFY 通知。

- **Reference0**: online 或 offline。
- **Reference1**: 分配给当前机器的 IP 地址，以字节值 1 分隔的列表。
- **Reference2**: 连接类型。 \[SSP 2.4.22\]<br />
  bluetooth : Bluetooth<br />
  cellular : 移动网络或普通 PPP（不包括 PPPoE 等）<br />
  ethernet : Ethernet（有线局域网）<br />
  none : 无连接<br />
  wifi : 无线局域网<br />
  wimax : WiMAX<br />
  other : 其他未知类型<br />
  unknown : 检测失败
- **Reference3**: 表示连接线路最大下载通信速度的数值，单位为 Mbps。 \[SSP 2.4.22\]
- **Reference4**: 表示连接线路估计有效下载通信速度的数值，单位为 Mbps。 \[SSP 2.5.26\]<br />
  无法获取通信统计数据或统计值不准确时，该值与 Reference3 相同。
- **Reference5**: 通知连接线路是否为按流量计费的连接。 \[SSP 2.6.15\]<br />
  unknown : 未设置/未知<br />
  unrestricted : 完全不限量<br />
  fixed : 有数据量上限的固定资费<br />
  variable : 按流量计费<br />
  在 Windows 10/11 中设置“按流量计费的连接”时，值为 fixed。

也可以通过 [system.network.(键)](../../propertysystem/property-system/system.network.md) 读取当前值。各适配器的状态变化由 [OnNetworkAdapterChange](OnNetworkAdapterChange.md) 通知。

**対応:** SSP
