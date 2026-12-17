# OnExecuteHTTPSSLInfo

**カテゴリ:** その他通信イベント

取得失敗(HTTPレスポンスが200以外)でも、SSL/TLSレベルでは接続に成功しているので通知される。

--async・--syncでOnから始まるIDを指定した場合でも、イベント名は置き換わらず常に本イベントで通知される。どのリクエストのものかはReference0で判別すること。

\[2.9.47\] 最後に接続した相手のTLSの情報を通知する。リダイレクトでTLSでない接続に替わったときは通知されない。それ以前は、取得を終えて接続を閉じたあとに通知の準備をしていたため、https接続でも通知されなかった。証明書の検証に失敗した接続でも、相手の証明書の情報(Reference3以降。取れたもの)が通知される。このときのReference2は`sslverify`で、続けて[OnExecuteHTTPFailure](OnExecuteHTTPFailure.md)が通知される。

- **Reference0**: async ID (無ければからっぽ)
- **Reference1**: 取得URL
- **Reference2**: httpレスポンスコード (エラーでも通知される)。証明書の検証に失敗してTLSの接続が成立しなかったとき(\[2.9.47\])は、レスポンスが無いので`sslverify`が入る。理由は[OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)の`errormsg`に入る(`--info`を付けたとき)
- **Reference3**: 通信バージョン。使われた暗号スイートが使えるTLSの最低のバージョンで、"TLSv1.2"や"TLSv1.3"などが入る。交渉された実際のバージョンではない(交渉されたバージョンは[OnExecuteHTTPInfo](OnExecuteHTTPInfo.md)の`ssl_version`で分かる)。
- **Reference4**: 暗号化方法<br />
  例：TLS_AES_256_GCM_SHA384、ECDHE-ECDSA-AES256-GCM-SHA384
- **Reference5**: 発行先 名前を確認したい場合は、/O=の後に続く文字列を抜き出すと良い<br />
  プログラマさん向け：OpenSSLのX509_NAME_onelineに通した結果が入る<br />
  例：/1.3.6.1.4.1.311.60.2.1.3=US/1.3.6.1.4.1.311.60.2.1.2=Delaware/businessCategory=Private Organization/serialNumber=4337446/C=US/postalCode=94107/ST=California/L=San Francisco/street=795 Folsom St, Suite 600/O=Twitter, Inc./OU=Twitter Operations/CN=twitter.com
- **Reference6**: 有効期限開始日時 年,月,日,時,分,秒<br />
  例：2011,7,7,9,0,0
- **Reference7**: 有効期限終了日時 年,月,日,時,分,秒<br />
  例：2012,7,28,8,59,59
- **Reference8**: 発行者 名前を確認したい場合は、/O=の後に続く文字列を抜き出すと良い<br />
  プログラマさん向け：OpenSSLのX509_NAME_onelineに通した結果が入る<br />
  例：/C=US/O=VeriSign, Inc./OU=VeriSign Trust Network/OU=Terms of use at https://www.verisign.com/rpa (c)06/CN=VeriSign Class 3 Extended Validation SSL CA
- **Reference9 (2.4.51～)**: 証明書チェーン CommonName(CN)をカンマ区切りで順番に列挙
- **Reference10 (2.9.50～)**: 証明書のシリアル番号。大文字の16進数で、区切りは入らない<br />
  例：FB3A17E4DCC74B6810C9B065269B22B4
- **Reference11 (2.9.50～)**: 証明書(DER)のSHA-256フィンガープリント。大文字の16進数64桁
- **Reference12 (2.9.50～)**: 証明書(DER)のSHA-1フィンガープリント。大文字の16進数40桁
- **Reference13 (2.9.50～)**: 証明書のSCT(Signed Certificate Timestamp。証明書がCTログに登録された証拠)の一覧。1件は「ログID\[バイト値1\]タイムスタンプ\[バイト値1\]出どころ」で、件と件の間はバイト値2で区切る。SCTが無いとき(自己署名の証明書など)はからっぽ。
  - ログID: CTログの識別子(32バイト)をBase64にしたもの。CTログの一覧(log_list.json)のlog_idと同じ形
  - タイムスタンプ: CTログが受け付けた日時。UTCの1970年1月1日0時からのミリ秒
  - 出どころ: embedded(証明書に埋め込まれていた)、ocsp(OCSPステープリングの応答に入っていた)。ほかの値が増えることがある

  例：ABpdGhwtk3W2SFV4+C9xoa5u7zl9KXyK4xV7yt7hoB4=\[バイト値1\]1796031425359\[バイト値1\]embedded\[バイト値2\]jspHC6zeavOiBrCkeoS3Rv4fxr+VPiXmm07kAkjzxug=\[バイト値1\]1796031425924\[バイト値1\]embedded

Reference10～13は、証明書をCT(Certificate Transparency)ログと突き合わせるためのもの。CTログには、最終的な証明書ではなく事前証明書(precertificate)だけが登録されていることが多い。このため、Reference11やReference12のフィンガープリントで探して見つからないときは、Reference10のシリアル番号とReference8の発行者で探すとよい。

- **Reference14 (2.9.51～)**: Windowsで確かめた証明書の失効状態。チェーンの証明書(ルートを除く)について、WindowsがCRLやOCSPを取りにいって確かめた結果が入る。確かめていないとき(Windows 7以前、`--insecure`で初めて接続したときなど)はからっぽ。確かめた結果は証明書ごとに1時間覚えているので、セッションを再開した接続や、`--insecure`を付けた接続でも、その間に確かめた結果が入る。
  - good: 失効していない
  - revoked: 失効している
  - distrusted: Windowsの「信頼されていない証明書」に入っているなど、明示的に信頼されていない
  - unknown: オフラインやタイムアウトで、失効状態を確かめられなかった
- **Reference15 (2.9.51～)**: OCSPステープリング(サーバーがTLSの握手で一緒に送ってくる、失効状態の証明)の中身。サーバーが送ってこなかったとき(送らないサーバーが多い)と、`--insecure`を付けたときはからっぽ。
  - good: 失効していない
  - revoked: 失効している
  - unknown: 応答者(OCSPレスポンダー)がこの証明書を知らない
  - invalid: 応答が使えない(署名を確かめられない、この証明書についての応答が無い、有効期間の外など)
- **Reference16 (2.9.51～)**: Reference15がrevokedのときの失効日時 年,月,日,時,分,秒。ほかはからっぽ
- **Reference17 (2.9.51～)**: Reference15がrevokedのときの失効の理由。keyCompromise(秘密鍵の漏洩)、superseded(置き換え)、cessationOfOperation(運用の終了)など、RFC 5280のCRLReasonの名前が入る。応答に理由が無いとき、ほかはからっぽ
- **Reference18 (2.9.51～)**: OCSPステープリングの応答の作成日時(thisUpdate) 年,月,日,時,分,秒。Reference15がからっぽのときはからっぽ
- **Reference19 (2.9.51～)**: OCSPステープリングの応答の有効期限(nextUpdate) 年,月,日,時,分,秒。応答に無いとき、Reference15がからっぽのときはからっぽ

失効している証明書のサイトは、証明書の検証に失敗するので接続できない。このとき、Reference2は`sslverify`で、Reference14かReference15にrevokedが入る。Reference14とReference15がどちらもからっぽのときは、失効していないことではなく、確かめられなかったことを表す。

**対応:** SSP
