# rogi52.github.io — 作業メモ（Claude Code 向け）

興呂木啓祐（Keisuke Korogi）の研究者ホームページ。横浜国立大学 田邊研究室の博士課程の学生。
公開先は https://rogi52.github.io/ で、GitHub Pages の Jekyll で組み立てている（リポジトリは rogi52/rogi52.github.io）。
このメモは、claude.ai のチャットで作ったサイトを Claude Code に引き継ぐためのもの。
本人とのやりとりは日本語。

## 最初にやること

1. このファイルが公開サイトに出ないように、`_config.yml` の `exclude:` に `- CLAUDE.md` を足す（README.md と同じ扱い）。
2. 実際のファイルを読んで、下の「今の状態」と合っているか確かめる。本人が途中まで手で直している箇所がある。
3. `jekyll serve --livereload` が動くか確かめる（下の「プレビュー」）。

## 守ること

- commit と push は、本人に頼まれたときだけ。
- デザインは変えない。変えるのは頼まれた箇所だけ。
- 斜めに傾けた要素（skew や rotate）は使わない。「Evidence」「CHAPTER」「RESEARCH NOTES OF」「THE END?」「In short:」のような、内容と関係のない飾りの文字は入れない。
- サイトは英語。国内の論文・発表は日本語で書く（Publications の最後の Domestic Conferences。以前の Talks ページは本人の希望でまとめた）。
- 国内の学会名は、日本語の正式名称で書く（例：進化計算シンポジウム2026、第34回インテリジェント・システム・シンポジウム（FAN2026））。
- News のリンクは、サイト内の論文・発表（`publications.html#C3` など）ではなく、公式ページ（学会サイト、DOI、arXiv）に向ける。
- `.yml` を直したら、`jekyll serve` のエラーと、ブラウザでの見た目（ライト・ダーク、パソコン幅・スマホ幅）を確かめる。

## デザイン

「③ chapter bands」と呼んでいる形で、ダンガンロンパの配色を使っている。
- ピンク #FF008D、白、黒。白地のピンクの文字は #C4006C。
- 本文は Computer Modern（`font/cmun*.ttf`）。日本語は Noto Serif JP（`font/NotoSerifCJKjp-*.min.ttf`）。
- 見出しは Google Fonts の Anton と Dela Gothic One。
- 黒い帯の見出しに番号が付く：Home の 01 About・02 News、Publications 03、CV 04。
- 文字の大きさは全ページ共通（本人の希望）。`style.css` の `:root` の `--text` 21px（本文・論文名・日付・年）、`--heading` 24px（JOURNAL PAPERS などと帯の番号）、`--band` 28px（黒い帯と Next page）。名前は全ページ 56px（76px は大きすぎると本人。スマホでは 36px で1行に収め、血しぶきを少し名前に重ねて画面からはみ出さないようにしている）、フッターだけ 16px。帯のすぐ下の文や見出しは、帯から 40px あける。
- ピンクの血しぶき（`_includes/splat.svg`）は、名前の最後の単語（Korogi）の右肩に付けている（本人の希望）。名前が2行に折り返すスマホでも、名前についていく。組み立ては `_includes/header.html`。
- 左右の位置（本人の希望）：黒い帯、論文カード、Next page、区切り線は本文の列の幅いっぱい。線の付いた見出し（JOURNAL PAPERS などと国内発表の年）も列の端から始め、下のカードと左端をそろえる。それ以外の文字は、箱の中も外も、列の端から `--inset`（24px）の位置で始まる。新しい部品を足すときもこれに合わせる。
- 本人は Home の本文を「小さく薄い」と感じていた。Computer Modern は線が細いので、`.site` に `-webkit-text-stroke: .3px` をかけて少し濃くしている。
- `head.html` の `style.css?v={{ site.time }}` は消さない。これがないと Chrome が古い CSS を使い続け、新しいページと混ざって崩れる（実際に起きた）。
- 論文はカード。リンク（arXiv、DOI など）はいつも見える。[+] で開くのは説明（description）がある論文だけ（本人の希望。今は説明がないので [+] は出ない）。開く部分は `<details>`。C3 から JSAI 2025 版（J-STAGE）へのリンクは本人の希望で外した。説明は Claude が書いたものを本人の希望ですべて消した。本人が書くときだけ入れる（Claude は書かない）。カードの左上のタグ（J1・C3 の番号や Journal などの種類）は、本人の希望で出さない。
- 国内発表にも T1 のような番号は出さない。`id` は、`publications.html#C3`・`publications.html#T8` で直接飛ぶためだけに残している。
- News の会議名は普通の文字で書く（日付と同じピンクの Anton にするのを一度試したが、本人がやめた）。雑誌名は略称でよい（IEEE TEVC）。
- メニュー右端のボタンでライト／ダークを切り替える。
  - `<html data-theme="dark">` を切り替え、選んだほうを localStorage の `theme` に保存する。
  - 初回はライト（本人の希望。端末の設定には合わせない）。
  - 最初の描画前に色を決める処理は `_includes/head.html`、ボタンの処理は `_includes/footer.html` にある。
- 色はすべて `assets/css/style.css` の変数。`:root` がライト、`[data-theme="dark"]` がダーク。

## ファイルの役割

| 変えたいもの | ファイル |
| --- | --- |
| 名前、所属、メール、ORCID・GitHub のリンク | `_data/profile.yml`（`me: K. Korogi` と `me_ja: 興呂木啓祐` は、著者名の中で自動でピンクの下線になる） |
| Home の自己紹介 | `index.md` |
| News | `_data/news.yml`（新しい順。Home には `_config.yml` の `news_on_home` 件まで出る。今は 20 で全件出る） |
| 論文 | `_data/publications.yml`（区分 → papers。`id` `title` `authors` `venue` `description` `links`。区分に `style: plain` で点線の枠） |
| 国内発表 | `_data/talks.yml`（Publications の最後に出る。年 → talks。`id` `authors` `title` `venue` `links`） |
| CV | `_data/cv.yml`（education、fellowships。Contact と Research Interests は本人の希望で消した） |
| メニュー | `_data/navigation.yml`（`id` は各ページの `nav:` と合わせる） |
| フッターの Last updated、GA の ID | `_config.yml` |
| ページの組み立て | `_layouts/`（default、home、publications、cv） |
| 部品 | `_includes/`（head、header、footer、band、page-band、contact、splat.svg） |

- 変えてはいけないもの：
  - `googleea3a6f5931df2a49.html`（Google の所有確認ファイル）
  - `_config.yml` の `google_analytics: G-N5JDZ11C0J`
  - `font/` と `pdf/` の中身
- `research.html`、`index-ja.html`、`research-ja.html`、`cv-ja.html` は、古いアドレスから新しいページへ転送するだけのファイル。
- `.yml` の注意：
  - 文章は `"..."` で囲む（`: ` を含むと壊れるため）。
  - 日付も `"2026.10"` のように囲む（囲まないと数字の 2026.1 になる）。
  - 字下げはスペースのみ。

## プレビュー

- 本人の Mac は Apple Silicon。chruby の Ruby 3.4.1 と Jekyll 4.4.1（`~/.gem/ruby/3.4.1/bin/jekyll`）が入っていて、2026-12-13 にエラーなしで組み立てられることを確かめた。
- 動かないときは次を順に確かめる。
  1. `ruby -v` が 3.4.1 か。違うなら、`~/.zshrc` に chruby の3行があるかを見る。
  2. `which jekyll` で見つかるか。なければ `gem install jekyll jekyll-sitemap`。
- 本人が自分のターミナルで `jekyll serve` を動かしていることがある（ポート 4000）。止めずにそれを使う。エラーの確認だけなら `jekyll build --disable-disk-cache --destination <一時フォルダ>` で別に組み立てる。
- 起動は `jekyll serve --livereload` で、http://localhost:4000 を開く。`_config.yml` を変えたときは起動し直す。
- `_site/` と `.jekyll-cache/` は `.gitignore` 済み。
- GitHub Pages 側は手元と違う Jekyll 3 系で組み立てる。push のあとは、GitHub の Actions の「pages build and deployment」が緑か確かめる。

## 済んだこと（2026-12-13）

- Home の肩書きを削除、About を1文に、分野別カードと `_data/research.yml` を削除（本人が手で）。
- News のリンクを公式ページ（学会サイト、DOI、arXiv）に向けた。
- Home に論文ごとのカードを一度戻したが、本人の希望で消した（About は1文と連絡先だけ）。`publications.yml` の `short:` と `.cards`・`.rcard` も削除済み。
- 論文・発表に `id` を付け、`publications.html#C3` で飛ぶとピンクの枠が付き、説明があれば開く（`_includes/footer.html`）。
- 初回をライトに固定、Publications・国内発表の番号を削除、論文のリンクを開く部分へ移動、TEVC を略称に、News を Home に全件表示。
- 使っていなかった `.site-position`、`.rcard__text`、`profile.yml` の `position:` を削除。
- Publications の左上のタグと `kind:` を削除。Talks ページをなくし、国内発表を Publications の最後へ移した。CV の Contact と Research Interests を削除。About の文と帯の間をあけた（`.band + .prose`）。

## 本人に確かめた経歴（2026-12-13）

- 博士課程は 2025年10月の秋入学（`cv.yml` は 2025.10 – Present）。修士は 2023.04 – 2025.03 で、そのあと半年あいている。
- YNU-BOOST（JST BOOST）：2025.10 – 2026.03 に実際に支援を受けた（秋入学から DC1 開始まで）。
- YNU-SPRING（JST SPRING）：採択されたが、BOOST と重複できず BOOST が優先されたので受けていない。
- 書き方は本人の指定どおり：CV の Fellowships には期間のある YNU-BOOST だけを書く。News には「2025.09.26 両方に採択」とだけ書く。
- DC1 は 2025.09.30 に採用内定、2026.04 から採用。
- 学位：学士（工学）→ Bachelor of Engineering、修士（情報学）→ Master of Informatics。博士は在学中なので Doctoral Program。略称（B.Eng. など）は使わない（本人の希望）。

## 本人に確かめてほしい事実

チャットで調べて書いたもののうち、推測が混じっているもの。

- `_config.yml` の `last_updated`。
