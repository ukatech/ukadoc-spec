# OnOtherOverlap

**カテゴリ:** 見切れ・重なりイベント

他も含めて全起動中のキャラクター（サーフェス）のウインドウが重なった時に発生。OnOverlapのグローバル版。<br />
重なり状態が変わった際に逐次通知されるので、「重ならなくなった」も工夫すれば検出できる。<br />
自分自身の情報も一緒に通知されるので注意。

- **Reference0**: Sakura名/ID-Sakura名/ID \[`\1`\] Sakura名/ID-Sakura名/ID \[`\1`\] Sakura名/ID-Sakura名/ID ...<br />
  \[`\1`\] はバイト値1<br />
  例：Emily/0-マリ/1 \[`\1`\] マリ/0-所長たん/1
- **Reference1**: Reference0と同じフォーマットで、状態が変わる前（＝1回前のイベント発生時のReference0）が通知される。
- **Reference2**: `\![move]`・`\![moveasync]`で動いているキャラクターのうち、Reference0かReference1に出てくるもの（Sakura名/ID。複数は \[`\1`\] 区切り。他のゴーストの移動も含む）。動いているキャラクターが関わらない変化では空。\[2.9.45\]
- **Reference3**: Reference2の各キャラクターのうち、受け取るゴースト自身が動かしているものの、その移動の`--event=`のID（Reference2と同じ並び。他のゴーストのキャラクターやIDの無い移動は空要素）。\[2.9.45\]

`\![move]`・`\![moveasync]`が動いている間は、約100ミリ秒周期で判定される（動いていないときは約2秒周期）。移動中に重なり・見切れを検出して、応答のスクリプトの`\![moveasync,cancel]`で止められる。\[2.9.45\]<br />
利用者設定（ghost.nomikire・ghost.nokasanari）で止められているときは発生しないが、`\![move]`・`\![moveasync]`に`--option=force-overlap-events`を付けると、その移動が動いている間だけ、動かしているゴーストに限って発生する（`#kasanari`・`#mikire`の自動再生とプロパティは設定どおり）。\[2.9.45\]

**対応:** SSP / Ninix
