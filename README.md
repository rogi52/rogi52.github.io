# rogi52.github.io

公開ページ: https://rogi52.github.io/

GitHub Pages の Jekyll でページを組み立てています。HTML は触らずに、下の `.yml` と `.md` を書き換えて push すれば、1〜2 分でサイトに反映されます。

## どこを書き換えればいいか

| 変えたいもの | ファイル |
| --- | --- |
| News（Home） | `_data/news.yml` |
| 論文（Publications） | `_data/publications.yml` |
| 国内発表（Publications の最後の Domestic Conferences） | `_data/talks.yml` |
| 学歴・フェローシップ（CV） | `_data/cv.yml` |
| 名前・所属・メール・ORCID などのリンク | `_data/profile.yml` |
| Home の自己紹介文 | `index.md` |
| Publications ページの一番下に足す一文（今はなし） | `publications.md` の 2 つ目の `---` の下 |
| フッターの「Last updated」、Home に出す News の件数 | `_config.yml` |

## よくある更新の例

### News を足す

`_data/news.yml` の一番上に足します。日付と本文は `"` で囲んでください（`2026.10` を囲まないと数字の `2026.1` になります）。

```yaml
- date: "2027.03.15"
  text: "Presented our paper at [EMO 2027](https://www.emo2027.org/)."
```

リンクは学会のサイト、DOI、arXiv などの公式ページに向けてください。

### 論文を足す

`_data/publications.yml` の該当セクションの `papers:` の一番上に、既存の論文をコピーして書き換えます。

```yaml
    - id: C4
      title: Paper Title
      authors: K. Korogi and R. Tanabe
      venue: "In *Proceedings of ...*, 2027."
      description: |
        カードを押すと出てくる説明（Markdown）。
        空行を入れると段落が分かれます。
      links:
        - name: arXiv
          url: https://arxiv.org/abs/xxxx.xxxxx
```

- `links` は、いつもカードに出ます。
- `description` は書かなくてもかまいません。書いた論文だけカードに [+] が付き、押すと説明が開きます。
- `id` はページには出ません。`publications.html#C4` のようなリンクで、そのカードに飛んで開けます。
- `authors` に `_data/profile.yml` の `me`（K. Korogi）があると、自動でピンクの下線が付きます。
- セクションに `style: plain` を付けると、点線の枠になります（Preprints で使っています）。
- まだ採録前で arXiv しかない論文は Preprints に入れ、採録されたら国際会議・ジャーナルのセクションに移してください。

### 国内発表を足す

`_data/talks.yml` の該当する年の `talks:` の一番上に足します。新しい年なら、年ごと一番上に足します。

```yaml
- year: 2027
  talks:
    - id: T9
      authors: 興呂木啓祐，田邊遼司
      title: 発表題目
      venue: 進化計算学会研究会，〇〇大学，2027年3月．
```

## 書くときの注意

- `.yml` はインデント（行頭のスペース）で構造を表します。タブは使わず、既存の行とスペースの数をそろえてください。
- 本文の途中に「`: `」（コロンとスペース）が入るときは、全体を `"` で囲んでください。
- Markdown は `*斜体*`、`**太字**`、`[リンク](https://...)` が使えます。`IGD<sup>+</sup>` のような HTML もそのまま書けます。
- push しても反映されないときは、GitHub のリポジトリの Actions タブで「pages build and deployment」が赤くなっていないか見てください。赤いときは、たいてい `.yml` のインデントか `"` の閉じ忘れです。

## 消すとき

データの行を消すだけで済むもの:

| 消したいもの | すること |
| --- | --- |
| News・論文・発表・学歴の 1 件 | `- ` で始まる行から、次の `- ` の手前までを消す |
| 論文の説明（[+] も消える） | `description:` とその下の段落を消す |
| リンクボタン | 1 つなら `- name:` と `url:` の 2 行、全部なら `links:` から下 |
| Preprints などのセクションごと | `- section: Preprints` から次の `- section` の手前まで |
| Publications の Domestic Conferences | `_data/talks.yml` を削除（見出しも消えます） |
| メール・リンクの 1 つ | `_data/profile.yml` の該当行 |
| ページ下の「Next page →」 | 各 `.md` の `next:` とその下 3 行 |
| 名前の横のインク飛沫 | `_includes/header.html` の `{% include splat.svg %}` の部分（その行の名前は残す） |
| 以前のアドレスからの転送 | `research.html`、`index-ja.html`、`research-ja.html`、`cv-ja.html` を削除（古いリンクは「見つかりません」になる） |
| Google Analytics | `_config.yml` の `google_analytics:` の行を削除 |

見出しごと消すもの（データを空にしても見出しが残るので、テンプレートの行も消す）:

| 消したいもの | 消す範囲 |
| --- | --- |
| Home の連絡先 | `_layouts/home.html` の `{% include contact.html %}` の行 |
| Home の News | `_layouts/home.html` の `{% include band.html num="02" title="News" %}` から最後の `</ul>` まで |
| CV の Fellowships | `_layouts/cv.html` の `<h2 class="label">Fellowships</h2>` から `</dl>` まで |

ページごと消す（例: CV）:

1. `cv.md` を削除（`_layouts/cv.html` と `_data/cv.yml` も不要なら削除）
2. `_data/navigation.yml` から cv の 3 行を消す
3. そのページへの「Next page →」を直す（CV なら `publications.md` の `next:`）

## 完成図を見る（自分の Mac で）

VS Code の Markdown プレビューや Live Server では組み立て前の状態しか見えません。Jekyll を入れると、手元で完成図を見られます。

最初の 1 回だけ（ターミナルで。`ruby-install` は数分〜十数分かかります）:

```sh
# Homebrew が入っていなければ先に入れる
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

brew install chruby ruby-install
ruby-install ruby 3.4.1
echo "source $(brew --prefix)/opt/chruby/share/chruby/chruby.sh" >> ~/.zshrc
echo "source $(brew --prefix)/opt/chruby/share/chruby/auto.sh" >> ~/.zshrc
echo "chruby ruby-3.4.1" >> ~/.zshrc
# ターミナルを開き直して ruby -v が 3.4.1 になっていたら
gem install jekyll jekyll-sitemap
```

毎回:

1. VS Code でこのフォルダを開き、ターミナルを出す（Control + `）
2. `jekyll serve --livereload` を実行
3. ブラウザで http://localhost:4000 を開く

保存するたびにブラウザが自動で更新されます。`_config.yml` を変えたときだけ、Control + C で止めて起動し直してください。`.yml` の書き間違いは、ターミナルにファイル名と行番号つきで出ます。組み立てでできる `_site/` と `.jekyll-cache/` は `.gitignore` で push されないようにしてあります。

## ライト / ダーク

- メニューの右端のボタンで切り替えられます。選んだほうはブラウザに記憶されます。
- 初めて開いたときは、ライトで表示します。
- 色は `assets/css/style.css` の先頭（`:root` がライト、`[data-theme="dark"]` がダーク）でまとめて変えられます。

## ファイル構成

```
_config.yml          サイト全体の設定（Google Analytics の ID、Last updated など）
_data/               中身のデータ（上の表）
index.md など         各ページ（本文と、ページ番号・次のページなどの設定）
_layouts/            ページの組み立て（ふだんは触らなくて OK）
_includes/           ヘッダー・フッターなどの部品（同上）
assets/css/style.css デザイン
font/  pdf/          フォントとスライドなどの PDF（以前のまま）
research.html, *-ja.html  以前のアドレスから新しいページへ転送するだけのファイル
```
