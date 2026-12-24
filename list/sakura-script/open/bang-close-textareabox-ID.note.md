# InputBoxオプション

`--名前=値`の形で指定する。どれも省略できる。

- **--option=(noclose|noclear)**: noclose:入力後、inputboxを閉じないで表示し続ける。<br />
  noclear:入力後、入力内容を初期化せずにそのまま表示し続ける。<br />
  nocloseと同時に指定する(例：`\![open,inputbox,入力内容,--option=noclose,--option=noclear]`)。<br />
  省略時は、入力後にinputboxを閉じる。<br />
  noclearは文字を入力しないinputbox(sliderinput,dateinput,timeinput,ipinput)では意味を持たない。
- **--text=デフォルト表示**: 最初から表示すべき文字列。<br />
  sliderinputでは現在値,最小,最大/dateinputでは年,月,日/timeinputでは時,分,秒/ipinputでは4つの数。カンマを含むので、`"--text=50,0,100"`のように全体を"で囲む。<br />
  省略時は空欄。sliderinputでは0,0,100、dateinputとtimeinputでは現在の日時、ipinputでは0.0.0.0。
- **--placeholder=案内文 \[2.9.10\]**: 入力欄が空のときだけ薄く表示し、何を入力すればよいかを示す文字列(HTMLのplaceholderに相当)。文字を入力すると消え、空に戻すと再び表示される。<br />
  --text=と違い入力内容には含まれず、--limit=の文字数にも数えない。<br />
  文字色はバルーンの[communicatebox.placeholder.color](../../../descript/balloon/descript-txt/communicatebox.placeholder.color.r.md)で指定できる。指定が無ければ入力欄の文字色を背景色へ寄せ、さらに彩度を落とした色になる。<br />
  inputbox・passwordinput・textareaboxで有効(passwordinputでも伏せ字にせずそのまま表示する)。textareaboxでは`\1`で改行を表す。
- **--timeout=タイムアウトミリ秒**: 入力ボックスを自動的に閉じるまでの時間。省略時とゼロ以下の指定では、自動的に閉じない。
- **--balloon=ID**: balloonc?.png/txtの?のところに入るIDを指定すると、そのIDに対応した画像を利用する。<br />
  省略時は入力ボックスの種類で決まり、communicateboxは1、teachboxは2、textareaboxは5、ほかは3。その画像がないバルーンでは0になる（textareaboxを除く。[`\![open,textareabox]`](bang-open-textareabox-ID.md)を参照）。 (SSP 2.6.23)
- **--limit=文字入力制限長さ**: 入力ボックスに入れられる文字数を制限する。省略時とゼロ以下の指定では、制限しない。
- **--reference=追加情報**: OnUserInputのReference3、またはOnではじまる指定イベントのReference2以降に指定した追加情報を追加する。繰り返すと、順に次のReferenceへ入る。省略時は追加しない。
