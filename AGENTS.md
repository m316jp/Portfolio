# サイト更新の記録

- サイトを大きく更新するときは、変更前と変更後のスクリーンショットを保存する。
- スクリーンショットのタイトルとファイル名には必ず撮影日（YYYY-MM-DD）を入れる。
- `screenshots/YYYY-MM-DD/` に、PC・スマホの表示と変更箇所が後から比較できる形で残す。
- 同日の記録は上書きせず、必要に応じて時刻や変更内容を付ける。

# ファイル配置

- 公開画像は `assets/images/` 以下に用途別・内容のわかる名前で保存する。移動・改名時はHTML・CSS・JSON-LD・サムネイル原稿の参照も更新する。
- 未公開原稿は `drafts/`、元写真は `archive/source-images/`、生成画像は `design/exports/` に保管する。これらはGit対象外。
- 記事の公開URLは `articles/<slug>/`、書籍ページは `book/` を維持する。
- ファイルの移動後は `python3 scripts/check_site.py` で参照を確認する。
- 詳細は `README.md` と `docs/2026-09-05-file-organization.md` を参照。
- 公開済み記事の本文は、`drafts/portfolio/` の下書き（フロントマターに `slug:`）を編集し、`python3 scripts/sync_draft.py <下書き> [--updated]` で `articles/<slug>/index.html` の本文と `index.md` に反映できる。タイトル・説明文・関連記事は対象外なので手で直す。書き方はスクリプト冒頭のコメントを参照。

# 新しい記事を公開するときのチェックリスト

新規記事は `articles/what-to-ask-generative-ai/index.html` を正のテンプレートとしてコピーして作る（フィールドを個別に手打ちしない）。過去に実際抜けていた項目ばかりなので、公開前に必ず全部確認する。

- [ ] `<title>` は本文見出し（H1）とは別に、他記事と同程度の長さ（15〜36文字程度）で作る。H1をそのままコピーすると長くなりすぎて検索結果で切れる。
- [ ] `<meta name="description">` は120〜160文字程度。**文字数を確認する時は `wc -m` ではなく `python3 -c "print(len(open('f').read()))"` を使う**（このリポジトリのシェル環境は `LANG=C` なので `wc -m` は日本語をバイト数で数えてしまい、実際の3倍近い数字が出て見誤る）。
- [ ] 冒頭の2〜3段落だけで「読者の問い → 宮崎真理の一次体験に基づく答え → この記事でしか読めない発見」が分かるようにする。情景や問題提起だけで始めず、答えを本文後半まで隠さない。
- [ ] 冒頭で示した答えは、本文の実例が実際に支えている範囲に限定する。「誰が・いつ・どのような条件で」のうち必要な情報を含め、製品の一般機能と本人の体験を混同しない。
- [ ] 冒頭で問いと答えを明示した後は、本文中で同じ説明を言い直さない。後半の各節には、実例、理由、比較、変化など別の役割を持たせる。
- [ ] OGP一式（og:site_name / og:type=article / og:locale / og:title / og:description / og:url / og:image / og:image:width,height / article:published_time / article:modified_time / article:author）と、Twitterカード一式（twitter:card / title / description / image）。
- [ ] `<link rel="alternate" type="application/rss+xml" href="/articles/feed.xml" title="暮らしとAIの話">` をheadに入れる。
- [ ] JSON-LD `Article`：headline / description / inLanguage / articleSection / wordCount / about / datePublished / dateModified / image / **author（@id, @type, name, url, jobTitle, sameAsを4件フルで入れる。名前とurlだけの省略形にしない）** / publisher / mainEntityOfPage。author.sameAsの4件は `https://x.com/m316jp2`, `https://note.com/m316jp2`, `https://withonline.jp/authors/9miIK`, `https://shueisha.online/list/persons/698d552bb5762297e9000000`（**twitter.comではなくx.com**）。sameAsに入れるのは「宮崎真理」の人物プロフィールとして成立しているページのみ（経歴・肩書き等の人物情報が主体）。単なる記事一覧・タグ一覧や、サイト全体のコンテンツが大半を占めるページは外す。
- [ ] JSON-LD `BreadcrumbList`。
- [ ] 本文末尾に「Xでシェア」ボタン（`<p class="article-share">`）。
- [ ] 著者アイコン画像は `alt="宮崎真理"`（`alt=""` にしない）。
- [ ] `articles/feed.xml` に新しい `<item>` を先頭に追加し、`lastBuildDate` も更新する。
- [ ] `articles/index.html` に記事カードを追加し、JSON-LD `CollectionPage.mainEntity.itemListElement` にも追加して `numberOfItems` を更新する。
- [ ] `articles/index.html` は日付順ではなく、読む人の状況別の棚（`section.shelf`：はじめての人へ／家事・暮らしに使う／家の仕組みを自分でつくる／子育て・家庭学習／AIとの付き合い方／ランニングとデータ／書いている人のこと。2026-12-17に、問いの形の棚名ではどれを読めばいいかわからないと言われて変更。2026-12-26に「家事・暮らしに使う」が7本になったため、AIで仕組みを作った話（最先端のテクノロジー・アレクサの換気・図書館）を「家の仕組みを自分でつくる」に分けた（本人が選択））で並べている。2026-12-18に、上部を黄色の帯（`.band`）にし、その下に「まず読んでほしい3本」（`.picks`、サムネイル付き。現在は「AIがどれだけ賢くなっても、知りようがないこと」（2026-12-21に課金の記事から本人の希望で差し替え）・CO2とアレクサ・スキマ時間）、続いて2列の棚（`.shelf-item`はタイトルとタグのみ、日付・説明文なし）という形に作り直した（本人が3案から選んだ）。新記事は最も自然な1つの棚に、読んでほしい順の位置で追加し、件数（`.shelf-count`）も直す。新着の告知はRSSが担うので、一覧に新着枠は置かない。3本を差し替えるときは、同じテーマが重ならないようにする。トップページ（`index.html`）のプレビュー3本とは、原則として別の記事にしている（2026-12-18に本人が確認。2026-12-21に「知りようがないこと」だけは本人の希望で両方に置いた）。1つの棚が5本を超えたり、どこにも合わない記事が続いたりしたら、棚自体を見直す。
- [ ] 新記事本文には、読者が次に持つ疑問に沿った文脈内リンクを1〜2本入れる。リンク数を増やすための不自然な追記はせず、主張を深掘りする既存記事だけを選ぶ。
- [ ] 新記事の末尾に、理由を先に示す「次に読むなら」を2本置く（`.related-thumb`＋`.related-question`＋`.related-title`。2026-10-21に「この続きを読む」から改名し、サムネイル付きカードにした）。リンク先のサムネイルは `assets/images/articles/<slug>-thumb.webp`（カバー画像から800×420で作る）。新記事を公開したら、そのサムネイルも作る。長い関連記事一覧や、同じリンクを別の導線で重複表示しない。
- [ ] 新記事から既存記事へつなぐだけでなく、関係が強い既存記事1〜2本から新記事へもリンクを返し、HTML版とMarkdown版をそろえる。更新した既存記事の`dateModified`・表示上の更新日・`sitemap.xml`の`lastmod`も合わせる。
- [ ] `llms.txt` の「暮らしとAIの話」に新記事を追加し、本人の一次体験と記事固有の発見が分かる説明を付け、冒頭の「最終更新」日も更新する。
- [ ] 記事のMarkdown版（`index.md`）のフロントマター（`date` / `updated`）と冒頭の「公開・更新」表記を、HTML版の `datePublished` / `dateModified` とそろえる。
- [ ] `python3 scripts/build_llms_full.py` を実行して `llms-full.txt` を再生成する（記事や `llms.txt` を変更したときは毎回）。
- [ ] `sitemap.xml` に新しいURLを追加し、既存ページの `lastmod` も実際の更新日に合わせる。
- [ ] `index.html` の「暮らしとAIの話」プレビューは新着順ではなく、読んでほしい記事を厳選して載せている（2026-10-20に、マラソン系ばかり並んでいたため変更。現在は、AIに渡す記録の話「AIがどれだけ賢くなっても、知りようがないこと」（2026-12-21に本人の希望で「生成AIは課金したほうがいい？」から差し替え。記事一覧の「まず読んでほしい3本」とも重なるが、本人がどちらにも置くと決めた）、家事と子育ての例でこれからのAIへの期待を書いた「家事と子育てで、私がAIに期待すること」（2026-11-27に子どもの学習の「小さな障壁」から差し替え。子どもの話をトップに残すため、新記事「AIの記憶」ではなくこちらを選んだ）、図書館の予約と選書をAIエージェントに任せた「いまある図書館も、AIでもっと使えるようになる」（2026-12-06に、同じAIエージェントの話の「画面の中の家事」から差し替え））。新記事を入れるかは内容で判断し、同じテーマが重ならないようにする。新着の告知はRSSと記事一覧が担う。カードはサムネイル付き（2026-10-20に文字だけの一覧から変更）。記事を差し替えるときはカバー画像から800×420のwebpを `assets/images/articles/<slug>-thumb.webp` として作り、リンクに `data-cta="article-<slug>"`（GA4の `cta_click` で計測）を付ける。
- [ ] 公開後は `python3 scripts/check_site.py` を実行し、リンク切れ・JSON-LD構文エラーが無いことを確認する。
- [ ] pushしてサイトに反映されたら `python3 scripts/indexnow.py --since YYYY-MM-DD`（その日の日付）を実行し、新規・更新URLをBing等にIndexNowで通知する（ChatGPT検索はBingの索引を使うため）。キーファイルはルートの `d7f030e362a06eb79f8170c52aa44321.txt`。消したり改名したりしない。

# 新しいHTMLページ全般（記事に限らず）で必須のもの

- [ ] `</head>` の直前（ページ内の `<style>` や `article.css` より後）に `<link rel="stylesheet" href="/assets/css/site.css">` を入れる。日本語の文字組み（文節改行・約物詰め・禁則・和欧間）と、選択色・フォーカス表示・ページ遷移を全ページ共通で管理している。faviconの下に `<link rel="manifest" href="/site.webmanifest">` と `<meta name="theme-color">` も入れる。見出し・タイトル用のクラスを新しく作ったら、このCSSの対象セレクタにも追加する。

- [ ] 見出し・タイトルを書いたり直したりしたら `python3 scripts/add_wbr.py` を実行する（BudouXで文節の切れ目に `<wbr>` を入れる。Safariは文節改行に未対応で、入れないと「モデ／ル」のように単語の途中で見出しが折り返す。`pip install budoux` が必要）。`sync_draft.py` は反映時に自動で実行する。新しい見出し用クラスを作ったら、`site.css` の `@supports not (word-break: auto-phrase)` と `add_wbr.py` の `TARGET_CLASSES` にも足す。
- [ ] Google Analytics（`G-1WMFC152MS`）のタグをheadに入れる。過去にトップページ以外の全ページ（記事・書籍・404・privacy）で丸ごと抜けていて、記事へのアクセスがGA4に一切計測されていなかったことがある。新規ページは必ず入っているか確認する。タグは既存ページからそのままコピーし、`function gtag(){...}` の直後にある本人除外の1行（`?notrack=1` で除外、`?notrack=0` で解除）も一緒に入れる。
- [ ] `<meta name="description">` は上記と同じく実文字数で120〜160文字程度（`wc -m`は使わない）。

# メディア実績（プレスカバレッジ）を追加するときのチェックリスト

「〇〇に掲載された／取材された」系の実績を追加するとき。全件の一覧は `media/index.html`（実績ページ）、トップの `index.html` の `#media` は要約（受賞・テレビ・動画・イベント・雑誌・Web記事のPick Up）だけを置く。

- [ ] まず `media/index.html` に追加する。テレビ・雑誌・受賞・Pick Upの変更は、トップの `index.html` の `#media` にも同じ内容を反映する（2ページで内容をそろえる）。トップの「動画・イベント」は、実績ページの「イベント・ライブ配信」から影響の大きいものを3件だけ選んで載せる（2026-11-07に2件で追加、2026-11-12に3件へ。2026-12-20にWOMAN AI UPDATE 2026登壇をWOMAN AI VILLAGEアンバサダーウェビナーに差し替え（同じWOMAN AI系が重ならないように）。現在はアンバサダーウェビナー、Re|vent（Sansan）のインタビュー動画、KIDSNA STYLEのくわばたりえさん対談）。媒体別のWeb記事一覧・コラム連載は `media/index.html` だけに置く。トップの雑誌欄は雑誌だけにし、広報誌（広報いちのせき等）は `media/index.html` だけに置く（2026-12-03）。トップのWeb記事Pick Upは3件までで、「動画・イベント」と同じものは重ねて載せない（2026-12-03）。
- [ ] トップの「最新情報」（`#news`）に載せる場合は新しい順に5件までにし、古いものから外す。
- [ ] 開催前のイベントは、トップの `#news` に `.news-featured-event` の告知カードを置ける。カードには `data-end="YYYY-MM-DDTHH:MM:00+09:00"`（終了日時）を必ず付ける。過ぎると `home.js` が自動で隠すが、HTMLからも後で外す。

- [ ] リンクは可能な限り配信元（集英社オンライン・ESSE online・with class など）の直リンクを使う。**Yahoo!ニュース等の転載・シンジケーション先のURLは数ヶ月で消えて404になることがある**ので、転載先しか無い場合も配信元の直リンクを優先して探す。既に転載URLしか手元に無いときは、あとで配信元URLが見つかったら差し替えられるようメモを残す。
- [ ] 掲載・寄稿記事のJSON-LD `NewsArticle` は `media/index.html` の `ItemList` に追加し、件数と順番をそろえる。`publisher.name`は実際の配信元名にする（「〇〇 / Yahoo!ニュース」のような転載併記はリンクを直リンクに変えたら外す）。トップの「Web記事 Pick Up」を差し替えたときは、`index.html` の `#featured-press` の記事名・URL・順番も表示に合わせる。
- [ ] `profile/index.html` の「経歴」年表は節目だけにし、出演・掲載は `media/index.html`（実績ページ）だけに載せる（2026-12-22に本人が決定）。節目は、受賞・書籍の出版・連載開始・アンバサダー就任など。テレビ・雑誌・Web記事・対談・登壇の1件ずつは年表に足さない。
- [ ] 節目を年表に足したときは、冒頭の「情報は〇〇時点」とJSON-LDの `dateModified` も更新する。節目と大きな出演・掲載は `llms.txt` にも反映し、`python3 scripts/build_llms_full.py` を実行する。
- [ ] 新しい媒体（今までこのサイトに登場していない媒体名）を追加したときは、Web記事セクションの `<p class="web-media-lead">執筆コラムから取材記事まで、これまでにX媒体・50本以上。</p>` の媒体数（X）を `index.html` と `media/index.html` の両方で、媒体名の並び（`.media-outlets`）を `media/index.html` で実際の数に更新する（2026-12-03にトップからは媒体名の並びを外した）。目立たせなくていい実績は、`media/index.html` の「媒体別の記事一覧」内に追加すればよい。

# やって裏目に出たこと（繰り返さない）

- 画像`<img>`タグにHTML属性で`width`/`height`（CLS対策）を一括追加したところ、表示が崩れると指摘されすぐ元に戻した。**原因は未調査のまま**。再度やるなら、まずCSS側（`width:100%`だけで`height:auto`が無い、`aspect-ratio`との衝突など）を確認し、1枚だけ試してから全体に広げる。
