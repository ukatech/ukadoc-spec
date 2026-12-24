このリポジトリは伺か関連の仕様書「UKADOC」（SSP 公式仕様書）の Markdown 版です。1 項目 1 ファイルで書いてあり、人間にも AI Agent にも読み書きしやすい形にしてあります。

**このリポジトリが UKADOC の正本です。** 旧 HTML 版は `ukatech/ukadoc` の `manual/*.html` で、このリポジトリはそのコミット 9eb14c5 時点を変換したものです。しばらくは並存しますが、仕様の追加・修正はこのリポジトリに書きます。並存期間中に旧 HTML 側へ入った変更は、手で Markdown に写してください（`migration/tools/` で再生成すると、このリポジトリでの修正が上書きされるので、使わないこと）。旧 HTML の URL・id から現在のパスを引く表は `migration/id-map.json` です。

## 構成

| ディレクトリ | 内容 |
|---|---|
| `INDEX.md` | 全体の目次（サイトのトップページになる） |
| `manual/` | ファイル構成の解説（1 ページ 1 ファイル） |
| `descript/<種別>/` | 設定ファイルの各項目（`ghost` `shell` `shell-surfaces` `shell-surfacetable` `balloon` `plugin` `headline` `install`） |
| `list/<名前>/` | さくらスクリプト（`sakura-script`）、プロパティシステム（`propertysystem`）、`shiori-event` `shiori-event-ex` `shiori-resource` `plugin-event` |
| `spec/` | 規格（`shiori3` `sstp` `saori-ex` `plugin` `headline` `dll` `fmo-mutex` `update-file` `web`） |
| `dev/` | HowTo |
| `memo/` | 補足とメモ |
| `assets/image/` | 本文で使う画像 |
| `oldstyle/` | サイトのビルド（旧版 UKADOC の見た目を模した静的サイトを作る。`build.py` `check.py`、旧版の CSS・画像・枠の HTML の写し）。原稿ではなく、ビルドの部品 |
| `site_ext/` | サイトのための Pygments レキサー（さくらスクリプトの色付け・ファイル構成の木）。原稿ではなく、ビルドの部品 |
| `migration/id-map.json` | 旧 HTML の `ページ名#id` → 現在のパス・見出しの対応 |
| `i18n/<言語>/` | 翻訳版（`en` `zh-Hant` `zh`）。LLM が `scripts/translate.py` で作る機械翻訳で、原稿と同じ相対パス（枠のテンプレートは `templates/`）。**原稿の正本は日本語**で、ここは手で書かない（「翻訳」を参照）。`i18n/glossary.tsv` は訳語の用語集 |

`descript/` `list/` `spec/` の各ページはディレクトリで、その下にカテゴリのディレクトリ、さらにその下に項目の `.md` が並ぶ。どのディレクトリにも `index.md` があり、`## 一覧` に中身を元の仕様書の順に並べている（この順がサイトの並びにもなる）。

項目の `.md` のファイル名は機械的に作ってある。イベント名・設定のキーは名前そのまま（`OnBoot.md`、`name.md`）、さくらスクリプトは記号を英字にした ASCII のスラッグ（`\![execute,filewatch,...]` → `bang-execute-filewatch.md`）で、同名になる場合は `-2` `-3` を付ける。カテゴリのディレクトリ名も ASCII（`scope` `boot-close-change` `app-kinoko` など）で、日本語のカテゴリ名は各 `index.md` の H1 にある。ファイル・ディレクトリ名に日本語は使わない。項目名の正本は各ファイルの H1 であり、ファイル名ではない。

## 書式

- UTF-8、LF。文体は「だ/である調」（～する。～である。）で統一する
- 項目のページは次の順に書く。無い部分は省く
  1. H1（項目名。さくらスクリプトのタグは `` `\![...]` `` のようにコードスパンで囲む）
  2. `**カテゴリ:** カテゴリ名`（入れ子のカテゴリは ` > ` でつなぐ）
  3. 説明。`<br />` で改行する
  4. パラメータの説明（`- **名前**: 説明` の箇条書き）。さくらスクリプトの省略できる引数には、「省略時は○○。」と、書かなかったときの値か動作を書く
  5. `**既定値:** ...`（項目を省略したときに実際に使われる値を書く。ほかの項目の値を使うなら、その項目へのリンクにする。値がないときは「なし」とし、そのときの動作をかっこ書きで添える。「不明」「動作なし」とは書かない）
  6. `**対応:** SSP 2.7.23 / Ninix`（対応ベースウェアを ` / ` でつなぎ、版があれば名前の後ろに書く。ベースウェア名は `Materia` `SSP` `CROW` `Ninix`）
  7. `## 記述例`（さくらスクリプトは ```` ```sakurascript ```` のコードブロック。省略形の ```` ```ss ```` も同じ言語として使える。タグと環境変数に色が付き、閉じていない `[` などの誤りは波線になる）
- プロパティシステムの項目のうち、対象（ゴースト・シェルなど）を指定する書き方と、その後ろに付くプロパティ名のページには、`**カテゴリ:**` の次の段落に `**型:** [ゴースト情報](type/ghost-info.md)` のように型を書く。型ごとの指定のしかたと使えるプロパティ名は `list/propertysystem/property-system/type/` にまとめてある。汎用プロパティ名のページには、末尾の `## 使えるパス` に、指定のしかたとの組み合わせを `currentghost.name` のような完全な形で並べる（全文検索で当たるようにするため）。指定のしかたかプロパティ名を足したら、型のページと「使えるパス」の両方に足す
- シェルの descript.txt の項目のうちゴースト側にも書けるものには、`[ゴースト側のdescript.txtにも書ける](caption_override.md)。両方に書いたときは、シェル側が優先される。` の段落を置く。上書きの仕組みと例外は `descript/shell/descript-txt/caption_override.md` にまとめてある
- バルーンの descript.txt の項目は、ほぼ全てが個別指定（`balloons0s.txt` など）で上書きできるので、各ページには書かない。上書きできない項目と例外のある項目にだけ注記する。仕組みと例外は `descript/balloon/balloonsoption/caption_override.md` にまとめてある
- 非推奨の項目は、H1 の直後に `!!! warning "非推奨"`（本文は 4 スペース字下げ）を置く
- 注意書き・ヒントは `!!! note "注"` / `!!! tip "ヒント"`（admonition）で書く
- 本文中のさくらスクリプトのタグは `` `\n` `` のようにコードスパンで囲む。コードスパンの外では、バックスラッシュ `\` は `\\`、`*` `[` `]` `<` なども `\*` `\[` `\]` `&lt;` と書かないと表示が崩れる
- リストは `- ` で書き、入れ子は 2 スペース（番号付きは 3 スペース）で字下げする（`mdx_truly_sane_lists` による）
- `- **名前**: 説明` の箇条書きは、サイトでは「名前」「説明」の 2 列の表になる（項目が 2 つ以上のとき。`Reference0` などの名前の項目だけが並ぶ箇条書きは 1 項目でも表になる）。空行を挟むと別の表に分かれるので、入れ子の箇条書きがあっても項目の間に空行を入れない。空行で分けるのは、`Reference0` などの値によって後に続く `Reference` の出方が変わるときの、値ごとのまとまりの間だけにする
- 表の中のコードスパンの `|` は `\|` と書く
- ファイル構成の木（`+-` の行が並ぶもの）のコードブロックは、言語に ```` ```filetree ```` と書く（ファイル名に色が付く。書かなくても表示はされるが、色は付かない）
- 画像は `../../assets/image/ファイル名` のように、ページからの相対パスで参照する

### 頻出パターン

- 非同期処理: 成功は `OnXxxComplete`、失敗は `OnXxxFailure`（識別子に `Failure` を付ける）。`--event` オプションは次の文面にそろえる
  - `--event=イベントまたは識別子……Onではじまる文字列を指定すると、Sakura Scriptの続きを実行しながら処理を続け、終わり次第指定したイベントが起きる。省略時は処理が完了するまでスクリプトの実行は停止する。`
  - Reference0 は `Sakura Scriptの--eventオプションで指定されたイベント識別子。`
- `--event=` と `--async=` は、名前の違いが動作の違いを表すので、片方に揃えない。新しい項目は、同じ系統のコマンドの名前に合わせる
  - `--event=`: 1 つのオプションで同期と非同期の両方を扱う。付けると非同期で、省略すると処理が完了するまで止まる（上の文面）
  - `--async=`: 非同期で動かすことを明示する。http/rss/ical/websocket の系統では、止めて待つ `--sync=` と対になる（`list/sakura-script/misc/notes_executehttp.md`）。SAORI の内蔵モジュール（`internal_*`）では、付けると非同期になる（`spec/saori-ex/async.md`）
  - `\![execute,dumpsurface]` と `\![execute,dumpballoon]` は、`--event=` と `--async=` のどちらでも同じ意味になる
  - `\![move]` と `\![moveasync]`（SSTP の `MoveAsync` も）は、`--event=` と `--async=` のどちらでも同じ意味になる。付けると完了イベント（`OnMoveComplete`）が起きる。付けなくても動き、同期（`\![move]`）は止まって待つ（SSP 2.9.45）
- フルパス指定: 「指定はフルパスで行うこと(相対パス指定不可)」
- セキュリティ上の制限: 「セキュリティ上の観点から、[操作先]は、SSP管理下のフォルダ(ghostフォルダ、balloonフォルダなど「フォルダ」設定で指定した場所)以下への展開に制限される。また、この制限は適宜強化される可能性があるため、ゴースト自身のデータが置かれているフォルダ以下に限定するのが無難。」

## リンク

- 別のページへは相対パスで `.md` まで書く（例: `[OnBoot](../boot-close-change/OnBoot.md)`）。見出しへのリンクは `file.md#見出し`（GitHub と同じく日本語の見出しをそのまま使う）
- 外部サイトへは URL をそのまま書く

## metainfo-standard との関係

[metainfo-standard](https://github.com/ukatech/metainfo-standard)（`.ukagaka` フォルダでゴーストの情報を配る規格。ローカルでは `GitHub/metainfo-standard`）と、このリポジトリの次のページは、内容が連動している。どちらかを直すときは、もう一方に影響しないかを確かめ、必要なら両方を直す。

- `descript/ghost/descript-txt/` の `metainfo.md` `githubrepo.md` `uuid_base.md`（ゴーストの descript.txt に書く項目）
- `descript/shell/descript-txt/metainfo.md` と `descript/balloon/descript-txt/metainfo.md`
- `list/propertysystem/property-system/general-property/` の `metainfo.md` `uuid.md` `uuid_base.md` `githubrepo.md`（UUID の計算手順は規格の手順と同じにする）
- `spec/sstp/method_execute.md` の `GetGhostMetaInfoList` など
- `manual/directory.md`（ゴーストのフォルダ構成の図と、`.ukagaka` の説明）
- `descript/install/narignore-updateignore-narinclude-updateinclude.md` と `spec/update-file/generation.md`（`.ukagaka` を NAR・更新ファイルに含めるときの除外設定）

metainfo-standard 側にも、同じ趣旨の確認手順を `CLAUDE.md` に書いてある。

## 項目を追加・改名したとき

1. 該当カテゴリのディレクトリに項目の `.md` を作る（既存の項目をひな形にする）
2. そのディレクトリの `index.md` の `## 一覧` に、元の仕様書の並びに合う位置でリンクを加える（`[名前](ファイル.md)`）。項目の順序は `## 一覧` が決める（サイトでもこの順に並ぶ）。`index.md` の `## 一覧` に無い `.md` やディレクトリがあると、`prepare_site.py` が止まる
   - 特定のタグ・プロパティの直後に出したい補足（複数の項目に共通するオプションの一覧など）は、`<対象のファイル名（.md なし）>.note.md`（同じ対象にもう 1 つあれば `.note-2.md`）という名前で同じディレクトリに置く。`index.md` の「## 一覧」には書かない。`prepare_site.py` が対象の項目の直後に差し込み、サイトでは「補足」の説明欄（`note-N.md` と同じ見た目）として独立して出る。対象が「## 一覧」に無いとエラーになる（例: `bang-leave-passivemode.note.md`）
   - ディレクトリの先頭やページの頭に置く説明（`notes_escape.md` など）と、カテゴリの末尾にまとめる「補足」（`note-N.md`）は、従来どおり「## 一覧」に書く。見出しに役の class が付く名前は `note-N.md` と `<対象>.note.md` だけで、`notes_*.md` は付かないため、項目の間に置くと直前の項目の本文に取り込まれる。項目の間に置くなら `<対象>.note.md` にする
3. 新しいカテゴリのディレクトリを作ったら、`index.md`（H1 とカテゴリの説明、`## 一覧`）を置き、親の `index.md` の `## 一覧` にも加える。新しいページ（`descript/` `list/` `spec/` の直下のディレクトリ）を作ったときは、左メニュー `oldstyle/templates/sidemenu.html` と、頁の上の目次の表 `oldstyle/templates/menu-header.html` にも加える（出力のファイル名は `oldstyle/build.py` の `out_name()` が決める。旧版のファイル名と食い違うものは `NAME_EXCEPTIONS` に書く）
4. `INDEX.md` の「目次」にページを加える（ページを新設したときだけ）
5. 確認する（下記）
6. 翻訳を回し直す（`python scripts/translate.py`。上の「翻訳」を参照）。新しい項目は、回し直すまで翻訳版では日本語のまま出る

## 確認

`_site_src/` と `_site_old/` は `.gitignore` 済み。

サイトは、旧版 UKADOC（`ukatech/ukadoc` の `manual/*.html`）の見た目を模した自前のビルド（`oldstyle/`。詳細は `oldstyle/README.md`）で作る。以前の Zensical 版は `old-zensical` ブランチに残してある。

```sh
pip install -r requirements.txt   # site_ext/（サイトの部品）も入る（-e なので、直したらそのまま効く）
python oldstyle/build.py         # prepare_site.py（各 index.md の「## 一覧」の検査と _site_src/ への写し）を走らせ、_site_old/ に出力する
python scripts/check_source.py   # 原稿の内部リンク・見出し・画像の切れを、原稿のファイル名と行番号つきで調べる
python oldstyle/check.py         # 出力サイトの内部リンク・アンカー・画像の切れを調べる
python -m http.server -d _site_old   # http://127.0.0.1:8000/ でプレビュー
```

`scripts/check_source.py` と `oldstyle/check.py` が見るのは内部リンクだけ（前者は原稿の位置が出るので、直すときはこちらを使う）。外部リンクは、ときどき `python scripts/check_links.py` で、エラーになるものと別の URL へ転送されるものを洗い出す（`--titles` で、転送されずに 200 を返すものもタイトル付きで並ぶ）。切れているかどうかはスクリプトでは判断しないので、開いて確かめる。切れていたら、元のリンクの後ろに Internet Archive の保存版を「（[アーカイブ](https://web.archive.org/web/時刻/元のURL)）」と添える（添えたリンクは以後の検査から外れる）。

## 翻訳

英語・繁体字中国語・簡体字中国語の版は、日本語の原稿を `scripts/translate.py` で LLM に訳させて `i18n/<言語>/` に置いたもの。サイトでは日本語版の下（`/en/` `/zh-Hant/` `/zh/`）に出る。原稿を書く側が知っておくこと:

- **日本語の原稿を直したら、翻訳を回し直す**: `python scripts/translate.py`。原稿のハッシュ（`i18n/<言語>/.manifest.json`）が変わったファイルだけを、ファイルごと丸ごと訳し直す。結果を `i18n/` ごとコミットする。API の設定はリポジトリ直下の `.env`（`TRANSLATE_API_KEY` `TRANSLATE_BASE_URL`。`.gitignore` 済み）。費用は全言語・全ファイルで 1 ドル弱。まず `--dry-run` で量を見られる
- 訳文は構造を自動で検査する（見出しの数とレベル、リンク先、コードブロック、表、箇条書き、**構造の判定に使う日本語の語**）。通らないファイルは置かず、そのページは日本語のまま出る。**訳文に残す日本語の語**: `**カテゴリ:**` `**対応:**` `**既定値:**`、`## 記述例`（で始まる見出し）`## 目次` `## 一覧`、`!!! warning "非推奨"`。表示のときだけ `oldstyle/build.py` の `LABELS` で言語ごとの語に置き換わる。コードブロックの中は訳さない
- 見出しの id は日本語の原稿から作るので、訳した見出しでもリンクの `#見出し` は切れない。リンク先の見出しを日本語側で改名したら、翻訳も回し直す
- 訳語がぶれる語は `i18n/glossary.tsv`（`ja` `en` `zh-Hant` `zh` の列。タブ区切り）に足し、`python scripts/translate.py --force` で訳し直す。検査器を直したときは `--recheck` で、書き出し済みの訳文に今の検査を当て直せる
- `i18n/` の訳文を手で直してもよいが、日本語の原稿が変わると次の翻訳で上書きされる。恒久的に直したいことは、用語集か `translate.py` のプロンプトに書く（日本語以外が原文のファイルの、その言語の版は例外で、`i18n/<言語>/` が正本。次の項を参照）
- 翻訳版のサイトの検査: `python oldstyle/check.py --lang=en`（`scripts/check_source.py` は `i18n/` を調べない）
- **日本語以外が原文のファイル**: 英語コミュニティ由来の項目（`list/shiori-event-ex/` の Spectre・Weather Station・Hydrate・Needle・Music player の 13 件）は、英語の原文を `i18n/en/<同じパス>` に人の手で置き、`i18n/originals.json` に原文の言語（`"lang": "en"`）つきで登録してある。日本語の原稿は、その原文から訳したもの。中国語（`zh` / `zh-Hant`）が原文の項目も、`"lang": "zh"` で同じように登録できる
  - 原文の言語の版は**機械翻訳しない・上書きしない**（`translate.py` が飛ばす。`--force` でも同じ）。原文の言い回しがそのままその言語の版になる。`**カテゴリ:**` の値をその言語にすることと、他の項目・見出しへのリンクの `#断片` を日本語の見出しにすること（翻訳版の見出しの id は日本語の原稿から作る）以外は、原文のまま保つ
  - ほかの言語は、日本語の原稿を訳す（構造の検査の基準）が、同じリクエストに原文を参照として添え、意味・語調・用語は原文から取らせる。原文を直しても訳し直しの対象になる
  - 日本語の原稿か原文を直したら、`translate.py` が警告を出す。もう一方を合わせて直し、`python scripts/translate.py --sync-originals` で「突き合わせ済み」と記録する。そのあと通常どおり `python scripts/translate.py` を回す
  - 新しく日本語以外が原文の項目を足すときは、原文を `i18n/<言語>/` に置き、日本語の原稿を訳して書き、`originals.json` にキーと言語を加えて `--sync-originals` する
  - サイトでは、原文の言語の版でその項目の見出しに「原文」の印（`.ukadoc-orig-badge`）が付き、頁頭の機械翻訳の帯に「印の付いた項目は原文」の一文が足される（`prepare_site.py` が見出しに `orig-lang` を付け、`build.py` の `ORIG_BADGE` と `lang.js` の `NOTICE` が表示する）。印はまとめた頁（`descript/` `list/` `spec/`）の項目と分類に付く。ディレクトリを持たない 1 ファイル 1 頁（`manual/` など）は未対応

## GitHub Pages

`main` に push すると GitHub Actions（`.github/workflows/pages.yml`）が `oldstyle/build.py` でビルドし、https://ukatech.shillest.net/ukadoc-spec/ に公開する。ビルドの仕組み（`prepare_site.py` の変換、`build.py` の組み替え、色付け、翻訳ボタン、サイト内検索、`llms.txt`・オフライン zip・生の原稿の置き場）は [`oldstyle/README.md`](oldstyle/README.md) に書いてある。原稿を書くうえで知っておくことは次のとおり。

- 旧 HTML 版で 1 ページだったもの（`descript/<名前>/`、`list/<名前>/`、`spec/<名前>/` の各ディレクトリ）は、サイトでは 1 ページ（`<ディレクトリ>/index.html`）にまとめて出す。原稿は 1 項目 1 ファイルのまま書き、リンクも `../scope/s-ID.md` や `file.md#見出し` と従来どおり書く（飛び先の見出しが無いとビルドが止まる）。`**カテゴリ:**` の行は、親の見出しが示すのでサイトでは省かれる
- `manual/` `dev/` `memo/` と、ディレクトリを持たない `spec/*.md` は、1 ファイル 1 ページのまま
- 章立て（左メニュー・上の帯・頁の上の目次の表）は、旧版の HTML の写しを直接書く。ページを足したときは、上の「項目を追加・改名したとき」の 3 のとおり足す
- 狭い画面（720px 以下）では 1 段組みにし、左メニュー（list / spec の頁は、頁の上の目次の表も）を畳んで、左上のボタン（`oldstyle/static/menu.js`）で開く引き出しにする。仕組みは `oldstyle/README.md` の「旧版からの差」
- `llms.txt`（AI エージェント向けの探し方の案内。`INDEX.md` と各ディレクトリの入口だけを書く）はサイトのルートに置かれる。ページごとの一覧は載せないので、ページを足しても直さなくてよい。ディレクトリを足したときは「構成」に 1 行足す
