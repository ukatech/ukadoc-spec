# balloon

balloon 資料夾中的檔案如下。

```filetree
+-(myballoon)
　　+-descript.txt
　　+-readme.txt
　　+-balloons*.png
　　+-balloons*.pna （MATERIA不可）
　　+-balloons*s.txt
　　+-balloonk*.png
　　+-balloonk*.pna （MATERIA不可）
　　+-balloonk*s.txt
　　+-balloonp*def*.png  (SSP 2.5.51～)
　　+-balloonp*def*.pna  (SSP 2.5.51～)
　　+-balloonp*def*s.txt
　　+-balloonc*.png
　　+-balloonc*.pna  (SSP 2.5.37～)
　　+-balloonc*s.txt  (SSP 2.5.37～)
　　+-online*.png
　　+-onlinek*.png  (SSP 2.5.51～)
　　+-onlinep*def*.png  (SSP 2.5.51～)
　　+-sstp.png
　　+-arrow0.png
　　+-arrow1.png
　　+-arrows0.png  (SSP 2.4.78～)
　　+-arrows1.png  (SSP 2.4.78～)
　　+-arrowk0.png  (SSP 2.4.78～)
　　+-arrowk1.png  (SSP 2.4.78～)
　　+-arrowp*def0.png  (SSP 2.5.51～)
　　+-arrowp*def1.png  (SSP 2.5.51～)
　　+-thumbnail.png
　　+-ok_down.png/ok_up.png （SSPのみ）
　　+-cancel_down.png/cancel_up.png （SSPのみ）
　　+-mode_down.png/mode_up.png （SSPのみ）
　　+-sstp_new.png （SSPのみ）
　　+-sstpk_new.png  (SSP 2.5.51～)
　　+-sstpp*def_new.png  (SSP 2.5.51～)
　　+-marker.png （SSPのみ）
　　+-markers.png  (SSP 2.4.78～)
　　+-markerk.png  (SSP 2.4.78～)
　　+-markerp*def.png  (SSP 2.5.51～)
　　+-clickwait.png  (SSP 2.5.54～)
　　+-clickwaits.png  (SSP 2.5.54～)
　　+-clickwaitk.png  (SSP 2.5.54～)
　　+-clickwaitp*def.png  (SSP 2.5.54～)
```

- **[descript.txt](../descript/balloon/index.md)**：用於識別 balloon 的檔案。

  相較於 ghost 和 shell 的 descript.txt，記載的項目也較多。

  詳情請參閱[連結頁面](../descript/balloon/index.md)。

- **[balloons\*s.txt/balloonk\*s.txt/balloonc\*s.txt](../descript/balloon/balloonsoption/index.md)**：用於個別設定各 balloon 的檔案。

  為對應 ID 的 surface 準備此檔案（例如 balloons1.png 對應 balloons1s.txt）後，就會以逐項覆寫 descript.txt 記述的方式套用至該 surface（[透過個別指定覆寫](../descript/balloon/balloonsoption/caption_override.md)）。

  用於只想變更特定 ID 的 surface 設定等情況。

  ※請注意檔名中的 s（不是 balloons\*.txt，而是 balloons\**s*.txt）

  現在也可用於輸入框。請以 balloonc\*s.txt 指定。

  詳情請參閱[連結頁面](../descript/balloon/balloonsoption/index.md)。

- **readme.txt**：供 balloon 作者記載發行來源等資訊的檔案。

  可省略，但若有提供，便可在安裝時或從 baseware 選單等處查看。

- **balloons\*.png**：本體側的對話框。

  \* 是代表 balloon 的 surface ID 的數字。

  偶數 ID 為朝左的 balloon，奇數 ID 為朝右的 balloon，兩者成一組。

  一般會依照下列方式分配，但也可自由安排。可以繼續新增 4-5、6-7 等組合，也可以只有 0-1。

  - balloons0.png　及　balloons1.png　……　一般對話框（左・右）
  - balloons2.png　及　balloons3.png　……　縱長對話框（左・右）

- **balloons\*.pna**：MATERIA 不支援。

  將灰階（黑：透明←→不透明：白）png 圖片的副檔名重新命名為 pna 的檔案。

  為對應 ID 的 png 準備 pna（例如 balloons0.png 對應 balloons0.pna）後，即可將其用作透明度設定。

  SSP 同樣可透過[設定](../descript/balloon/descript-txt/use_self_alpha.md)使用 png 本身的 alpha 通道。

  此檔案可省略。

- **balloonk\*.png**：搭檔側（或第三人以後）的對話框。

  基本上與 balloons\*.png 相同，但通常高度稍小。

  此檔案可省略。省略時會使用本體側對應 ID 的檔案。

- **balloonk\*.pna**：balloons\*.pna 的 balloonk\*.png 版本。說明請參閱前述的 balloons\*.pna。

- **balloonp\*def\*.png**：第三人以後的對話框。對應 `\p[2]` 的 balloon 為 balloonp2def0.png / balloonp2def1.png。

  此檔案可省略。省略時會使用 balloonk，若仍不存在則使用 balloons。

- **balloonp\*def\*.pna**：balloons\*.pna 的 balloonp\*def\*.png 版本。說明請參閱前述的 balloons\*.pna。

- **balloonc\*.png**：balloon 的輸入視窗。

  \* 可填入 0 到 3（SSP 為 4）的數字，各編號的檔案對應如下。

  - balloonc0.png　……　Send 輸入框
  - balloonc1.png　……　Communicate 輸入框
  - balloonc2.png　……　Teach 輸入框
  - balloonc3.png　……　Input 輸入框
  - balloonc4.png　……　Address Bar 輸入框（SSP 專用）
  - balloonc5.png　……　多行輸入（Textarea）框（SSP 2.9.10 以後。若不存在則使用 balloon 本體的圖片）

- **balloonc\*.pna**：balloons\*.pna 的輸入框版本。

- **online\*.png**：接收網路資訊時顯示的圖片。

  依編號順序重複播放動畫。

  SSP 可定義搭檔專用（onlinek\*.png）及 `\p[2]` 以後專用（onlinep\*def\*.png）的圖片。若不存在則使用 online\*.png。

- **arrow\*.png**：用於捲動文字的圖片。

  0 為向上，1 為向下。

  SSP 可定義本體與搭檔專用的圖片，詳見後文。

- **sstp.png**：

  - 收到 SSTP 時顯示傳送者資訊等內容時
  - 執行 `\![*]` 標籤時（SSP 的 %\* 也相同）

  所顯示的圖片。SSP 可分別設定專用圖片，詳見後文。

- **thumbnail.png**：在選單樹狀結構中選擇 balloon 時顯示的縮圖。

  可使用的圖片格式為 png 或 jpg。

  將 png 重新命名為 pnr 後，與圖片左上角一個像素（座標 0,0）相同的顏色會變為透明。

  此檔案可省略。

以下為 SSP 專用，全部可省略。

- **ok_down.png/ok_up.png**：輸入框類型的 OK 按鈕圖片。

- **cancel_down.png/cancel_up.png**：輸入框類型的取消按鈕圖片。

- **mode_down.png/mode_up.png**：模式切換按鈕圖片。

- **sstp_new.png / sstpk_new.png / sstpp\*def_new.png**：收到 SSTP 時，顯示傳送者資訊等內容時使用的圖片（與 sstp.png 不同，僅供此用途使用）。

  sstpk_new 供搭檔使用，sstpp2def_new 以後供 `\p[2]` 以後使用。若不存在則使用 sstp_new。

- **marker.png / markers.png / markerk.png / markerp\*def.png**：透過 `\![*]` 標籤顯示的圖片（SSP 的 %\* 也相同；與 sstp.png 不同，僅供此用途使用）。

  markers 供本體使用（為相容舊版本，建議以 marker 代用），markerk 供搭檔使用，markerp2def 以後供 `\p[2]` 以後使用。

- **arrows\*.png / arrowk\*.png / arrowp\*def.png**：用於捲動文字的圖片。僅適用於 SSP 2.4.78 以後。

  0 為向上，1 為向下。

  arrows 供本體使用（為相容舊版本，建議以 arrow 代用），arrowk 供搭檔使用，arrowp2def 以後供 `\p[2]` 以後使用。

- **clickwait.png / clickwaits\*.png / clickwaitk\*.png / clickwaitp\*def.png**：用於表示等待點擊（`\x`）的圖片。僅適用於 SSP 2.5.54 以後。

  clickwaits 供本體使用，clickwaitk 供搭檔使用，clickwaitp2def 以後供 `\p[2]` 以後使用。
