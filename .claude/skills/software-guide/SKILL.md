---
name: software-guide
description: 指定したソフトウェアを、ジュニアエンジニア向けに解説する Markdown と図解画像を作る。一次情報の調査、レビュー、yomiyasu の添削まで通す。
disable-model-invocation: true
---

# software-guide

起動: `/software-guide <ソフトウェア名> [出力先ディレクトリ]`

ソフトウェア 1 つについて、ジュニアエンジニアが一読で全体をつかめる入門ガイドを作る。成果物は次の 4 つで、すべて出力先ディレクトリに置く。

- `<slug>-guide.md`: 本文
- `images/<slug>-overview.svg` と `images/<slug>-overview.png`: インフォグラフィック
- `research-notes.md`: 出典付きの調査メモ

`<slug>` はソフトウェア名を英小文字ケバブケースにしたもの（例: `Grafana` → `grafana`、`Apache Kafka` → `apache-kafka`）。出力先ディレクトリの既定は、作業ディレクトリ直下の `<slug>/`。ソフトウェア名が引数に無ければ、何を対象にするかだけ聞いてから始める。

## 1. imozuru で調べる

この skill の `research-plan.md` を読む。`{{NAME}}` は対象、`{{OUT_DIR}}` は出力先の絶対パス、`{{DATE}}` は今日の日付に読み替える。

`imozuru:imozuru` を起動し、その手順どおり原文を集めて Gear 3 まで進める。`frontier.py init` に `--gear 2 --insight-requested` を付けて始め、原文の収集が飽和したら確認を待たずに Gear 3 へ上げる。置き場は `<出力先>/research/` にする。調査の論点は、`research-plan.md` の「調べる項目」から作る。

imozuru が止まったら、続けて `research-plan.md` に従って `research-notes.md` を出力先に書く。止まる地点は 2 つある。Gear 3 を閉じたとき（`audit.py verdict` が `PASS` か `PASS_WITH_DISCLOSURE` を返し、`view.html` ができたとき）は、`article.md` と台帳の照合済みの事実を根拠に使う。予算の天井で Gear 3 へ上がれなかったときは、上がれなかった理由と残った論点を `research-notes.md` に書く。imozuru がユーザーに返す報告と「感覚と合った？」の問いは、ステップ 6 の報告にまとめる。`research-notes.md` ができたらこのステップは完了。

## 2. 図解画像を作る

`research-notes.md` を全部読んでから作る。図は 1 枚の SVG で、1200×800 を基準にする。構成と見た目は `assets/overview-example.svg`（Grafana で作った実例）に合わせる。

- 上段: 対象ソフトウェアを中央に置き、左に入力（データソース、接続先、利用者の操作など）、右に出力（画面、通知、生成物など）を置いて矢印でつなぐ。入力と出力の中身は、調査メモの「概要」と「使い方」から取る。
- 下段: 「はじめて使うときの流れ」を 4 ステップで並べる。本文の「使い方」の 4 つの見出しと同じ順・同じ名前にする。
- 文字は図のラベルなので、短い言い切りや体言止めでよい。フォントは `'Hiragino Sans', 'Hiragino Kaku Gothic ProN', 'Noto Sans JP', sans-serif`。

SVG をヘッドレス Chrome で PNG にする。

```sh
cd <出力先>/images && "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=2 \
  --window-size=1200,800 --screenshot=<slug>-overview.png "file://$PWD/<slug>-overview.svg"
```

`CVDisplayLinkCreateWithCGDisplay failed` のエラー行は出ても無視してよい。できた PNG を Read で開いて目で確かめ、文字のはみ出し、重なり、枠からの欠けが 1 つも無くなるまで SVG を直して再出力する。

## 3. 本文を書く

`guide-template.md` の見出し構成をそのまま使い、`<slug>-guide.md` に書く。コメント（`<!-- -->`）は各節に書く内容の指示なので、書き終えたら消す。

書き方の決まり:

- 文体は「です・ます」。読者はジュニアエンジニアで、専門用語は初出で一言説明する。
- 見出しの直後から本文を始める。ガイドの目的や対象読者を述べる前置きの段落は書かない。
- 事実、数値、バージョン、日付、コマンドは `research-notes.md` にあるものだけを使う。メモで「未確認」になっている事柄は本文に書かない。
- コマンドに前提条件（別のソフトウェアが動いていること等）があれば、コマンドの直前に書く。
- 太字は本文全体で 1〜2 箇所。画面のボタン名やメニュー名は「」で囲む。
- 箇条書きは並列の項目（機能一覧、選び方の目安、参考リンク）に限り、理由や条件を含む説明は地の文にする。
- 表の区切り行は `| --- | --- |` の形にする（markdownlint の MD060 対策）。
- 日本語と英単語・数字の間には半角空白を入れる（例: 「Grafana は」「2026 年」「50GB」）。句読点と括弧の隣には入れない。図のラベルも同じ。

## 4. レビューする

書いた本文を `research-notes.md` と突き合わせる。次の全項目を確かめ終えたら完了。

- 本文の数値・バージョン・日付・ライセンス名がすべて調査メモと一致している。
- 調査メモに無い主張が本文に 1 つも無い。
- 各コマンドが、書かれた前提条件のもとで実際に動く形になっている。
- 「使い方」の 4 つの見出しが図の下段と一致している。
- 比較表の各行が、調査メモで landscape 掲載を確認できたものになっている。
- リポジトリの直下に markdownlint の設定があればそれで、無ければ `npx -y markdownlint-cli2 --config ~/.config/markdownlint/.markdownlint-cli2.jsonc <本文>` で、指摘が 0 件になっている。

見つけた問題はその場で直す。

## 5. yomiyasu で添削する

本文の写しをスクラッチパッドに取ってから、Skill ツールで `yomiyasu:yomiyasu` を呼ぶ。引数には本文の絶対パスと「技術文書」を書き、本文のファイルを更新する依頼として渡す。検査には `--stance=説明` を付ける。

yomiyasu の検査（`run`、`verify`）がパスで読むのは、カレントディレクトリの中にあり、道筋に点で始まるフォルダを含まないファイルだけ。写しは原文として標準入力から渡す（`run --source - --final <本文> … < <写し>`、照合は `verify --final <本文>`）。本文がパスで読めない場所にあるときは、`run --stdin` に `<<<yomiyasu:original>>>` と `<<<yomiyasu:final>>>` の行で区切った 1 つの入力を渡し、照合は最終稿だけを標準入力から `verify --final -` へ渡す。

書き直しは一括で受け入れず、変更ごとに採否を決める。「です・ます」調では、同じ文末が 3 回続くという警告が出やすい。文が自然に読めているなら、警告を消すためだけの言い換えはしない。英単語の前後の半角空白を消すよう求める警告には従わない。

## 6. 報告する

ユーザーには次の点だけを短く伝える。

- 作ったファイル（本文、画像、調査メモ）のリンク
- レビューと yomiyasu で直した主な点
- 調査メモで「未確認」のまま残った事柄
- imozuru の報告と「感覚と合った？」の問い。答えは imozuru の手順どおり `log.md` に残す
