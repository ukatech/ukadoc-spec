# `\![execute,network,disconnect,名前,オプション...]`

**カテゴリ:** 未分類指令

中斷連線設定檔（VPN、PPPoE 等）的連線。連線時使用 [`\![execute,network,connect]`](bang-execute-network-connect.md)。引數、完成事件與執行條件都與 `connect` 相同，請參閱該頁面。但下列各點不同。

- **--timeout=ミリ秒**: 這是 `connect` 的等待時間，與 `disconnect` 無關。
- 只會中斷該連線設定檔的連線，不會中斷底層的實體連線。
- 若未連線，則不執行任何動作並回報成功。若正在連線，則取消進行中的連線。
- `connect` 前顯示的「網路連線詢問」確認提示不會在 `disconnect` 時顯示。
- `nocredential` 是只有 `connect` 才會出現的失敗原因。
- 中斷連線的請求也會連同 ghost 名稱記錄在 SSP 的網路記錄中。

**対応:** SSP 2.9.53

## 記述例

```sakurascript
\![execute,network,disconnect,Corp VPN]VPNを切る。
```
