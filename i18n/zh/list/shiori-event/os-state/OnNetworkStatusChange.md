# OnNetworkStatusChange

**カテゴリ:** OS状态事件

网络连接状态改变时触发。<br />
仅在启动后立即以NOTIFY通知。

- **Reference0**: online或offline。
- **Reference1**: 分配给当前机器的IP地址的字节值1分隔列表。
- **Reference2**: 连接类型。 \[SSP 2.4.22\]<br />
  bluetooth : Bluetooth<br />
  cellular : 移动网络或普通PPP（不包括PPPoE等）<br />
  ethernet : Ethernet（有线局域网）<br />
  none : 无连接<br />
  wifi : 无线局域网<br />
  wimax : WiMAX<br />
  other : 其他未知类型<br />
  unknown : 检测失败
- **Reference3**: 表示连接线路最大下载通信速度的数值，单位为Mbps。 \[SSP 2.4.22\]
- **Reference4**: 表示连接线路估计有效下载通信速度的数值，单位为Mbps。 \[SSP 2.5.26\]<br />
  在无法获取通信统计数据的环境中，或统计值不准确时，该值与Reference3相同。
- **Reference5**: 表示连接线路是否为按流量计费的连接。 \[SSP 2.6.15\]<br />
  unknown : 未设置/未知<br />
  unrestricted : 完全不限流量<br />
  fixed : 有数据量上限的包月制<br />
  variable : 按流量计费<br />
  在Windows 10/11中设置“按流量计费的连接”时，值为fixed。

**対応:** SSP
