# OnPingComplete

**カテゴリ:** 其他通訊事件

透過 `\![execute,ping]` 執行指定次數的 ping 完成時觸發。

- **Reference0**: --event 指定的原始字串
- **Reference1**: 傳送來源位址 \[`\1`\] 總傳送次數 \[`\1`\] 成功次數 \[`\1`\] 失敗次數；\[`\1`\] 為位元組值 1
- **Reference2**: 「OK」或錯誤資訊 \[`\1`\] 回覆來源位址 \[`\1`\] RTT（往返所需時間，單位為 ms）；\[`\1`\] 為位元組值 1<br />
  從 Reference2 開始，記錄每次已傳送 Ping 的資訊。Progress 的資訊不完整。<br />
  錯誤資訊請參閱 [ICMP_ECHO_REPLY Structure 的 Status 欄位](https://learn.microsoft.com/ja-jp/windows/win32/api/ipexport/ns-ipexport-icmp_echo_reply)。

**対応:** SSP
