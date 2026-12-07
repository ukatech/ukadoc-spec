# 關於 `\![move]`、`\![moveasync]`

新規格：(SSP 2.3.85 以後)

`\![move(async),--X=X座標,--Y=Y座標,--time=移動時間,--base=移動基準,--base-offset=基準とするキャラ基準位置,--move-offset=動かすキャラ基準位置,--option=オプション,--event=ID,--ease=緩急]`

所有參數皆可省略，也可以變更順序。指定名稱不區分大小寫（例如也可以寫成 --x=10）

舊規格：

`\![move(async),X座標,Y座標,移動時間,移動基準,基準とするキャラ基準位置,動かすキャラ基準位置]`

移動時間及其後的參數可省略。

*X 座標、Y 座標*用來指定目標座標。<br />
也可以指定負值。<br />
省略其中一個座標或指定為 "fix" 時，會保持該座標不變。<br />
省略時為 "fix"

*移動時間*以毫秒為單位。<br />
省略移動時間或指定為 0 時，會瞬間移動。<br />
省略時為 0

*基準位置*是作為移動基準（相對座標的原點）的角色等。<br />
指定方式如下。<br />
省略時為 screen

- **screen**：以目前角色視窗所在螢幕的左上角為原點的座標。預設值
- **primaryscreen**：以主螢幕（ID=1）的左上角為原點的座標。
- **ID**：相對於以 0、1 等指定的 ID 號 scope（相當於 `\0`、`\1`、`\p[2]` 等的數字）角色的座標
- **本體側名稱/ID**：相對於以本體側名稱（sakura 名稱、`\0` 名稱）指定的其他 ghost 中，ID 號 scope 角色的座標
- **me**：相對於移動角色自身的座標
- **primaryscreen**：以主螢幕左上角為原點的座標
- **global**：系統座標系（在 windows 中與 primaryscreen 相同）

*基準角色的基準位置*用來在移動基準指定為角色或 screen 時，指定以其何處為原點。<br />
以 X 基準.Y 基準的形式指定，分別<br />
X 基準：left,right,base,center<br />
Y 基準：top,bottom,base,center<br />
組合各自的 4 個選項，寫成 right.base 等形式。<br />
其中 base 依照 surfaces.txt 內的 point.basepos 設定。<br />
省略時為 left.top

指定 screen 時不能使用 base，指定 global 時不能使用 right,bottom,center。

*移動角色的基準位置*與基準角色的基準位置指定方式相同。

*選項*可以指定多次。指定方式如下。只能使用新規格的格式指定。

- **ignore-sticky-window**：忽略 `\![set,sticky-window]` 的連動設定，單獨移動
- **force-overlap-events**：僅在此次移動期間，即使使用者設定（ghost.nomikire・ghost.nokasanari）停用了事件，仍只對正在移動的 ghost 觸發 [OnOverlap](../../shiori-event/overlap/OnOverlap.md)・[OnOffscreen](../../shiori-event/overlap/OnOffscreen.md)・[OnOtherOverlap](../../shiori-event/overlap/OnOtherOverlap.md)・[OnOtherOffscreen](../../shiori-event/overlap/OnOtherOffscreen.md)（`#kasanari`・`#mikire` 的自動播放及屬性仍遵循設定）。移動結束後恢復為依照設定運作。\[2.9.45\]

加上*事件 ID*（`--event=ID`；`--async=ID` 意義相同）後，移動結束時會觸發 [OnMoveComplete](../../shiori-event/surface/OnMoveComplete.md)。ID 以 `On` 開頭時，會將該 ID 用作事件名稱。未加上時則不會觸發。`\![move]`（同步）也可以加上，此時會在事件處理結束後才繼續執行 script（不會播放回應中的 script）。\[2.9.45\]

*緩急*（`--ease=`）指定移動速度的變化方式。省略時為 `linear`。\[2.9.45\]

- **linear**：等速。原有的移動方式
- **in**：加速（逐漸變快）
- **out**：減速（逐漸變慢）
- **inout**：先加速再減速

*移動時的超出畫面與重疊*：`\![move]`・`\![moveasync]` 執行期間，約每 100 毫秒判定一次超出畫面與重疊事件（如 [OnOverlap](../../shiori-event/overlap/OnOverlap.md)；未移動時約每 2 秒判定一次）。可在回應的 script 中使用 `\![moveasync,cancel]` 停止移動。停止位置會因判定週期而有所偏差。\[2.9.45\]<br />
即使在同步的 `\![move]` 停住 script 期間，這些事件仍會觸發，回應的 script 也會與一般事件相同地播放（正在播放的 script 會被中斷）。若要在移動期間繼續執行 script，請使用 `\![moveasync]`。
