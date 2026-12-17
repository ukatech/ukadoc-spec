# system.holiday.(キー)

**カテゴリ:** プロパティシステム

今日の祝日の情報。(キー)に入る文字列は以下の通り。

- **name**: 今日の祝日名。祝日でない日や、名前の載っていない祝日表の場合は空。(元日、Christmas Day など。振替休日は「振替休日」や「Christmas Day (substitute day)」のようになる)
- **country**: 読み込んだ祝日表の国コード(ISO 3166。holidays-GB.txtならGB)。国別でない既定の表(holidays.txt)なら空。

SSPの言語フォルダにある祝日表(holidays.txt、地域設定の国別の表があればholidays-XX.txt)から取る。祝日表は、言語や地域設定が変わらないあいだは読み直さない(ファイルを書き換えただけでは反映されない)。<br />
「今日」はSSPの「現在時刻の仮想的変更」(タイムマシン)の影響を受ける。<br />
値は[OnNotifyHolidayInfo](../../shiori-event/notify/OnNotifyHolidayInfo.md)のReference0・2と同じ。日付(Reference1)は[system.year・month・day](system.year.md)で読める。ただしこのイベントは祝日の日だけ送られるが、プロパティは祝日でない日も読め、その場合のnameは空になる。

**対応:** SSP 2.9.51
