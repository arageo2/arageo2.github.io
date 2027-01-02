# あらじお蔵 作業ルール（Claude 向け）

このリポジトリは GitHub Pages で公開している教材サイト「あらじお蔵」です。
Claude Code でも、チャットの Claude でも、**作業を始める前にこのファイルを読み、ここに書かれたルールに従ってください。**

## 1. 基本方針

- 応答・コミットメッセージ・PR の説明は日本語で書く。
- main に直接コミットしない。作業用ブランチを作り、PR を作成する。マージするかどうかは先生（リポジトリ所有者）が決める（「マージまで」と指示されたときだけ Claude がマージしてよい）。
- 公開中の URL は変えない。版を上げるときは、同じ場所の `index.html` を上書きする。
- PR がマージされたら、使い終わった作業用ブランチは削除する。

## 2. フォルダ構成

| 場所 | 内容 |
|---|---|
| `/index.html` | トップページ（教材カード一覧） |
| `/thematic/<名前>/index.html` | 個別教材（1ページ完結） |
| `/geography-basic/` | 地理総合 総合資料 |
| `/geography-advanced/` | 地理探究（系統地理編 `systematic`／地誌編 `regional`） |
| `/rekishi/` | 歴史総合 ラボ（サブサイト） |
| `/vendor/` | 教材で使うプログラム部品（three.js・D3.js など）。一覧は `/vendor/README.md` |

新しい個別教材は `/thematic/<英小文字とハイフンの名前>/index.html` に置く。

## 3. ページの決まりごと

1. **タイトル**：`<title>教材名｜あらじお蔵</title>`
   - 末尾は必ず「｜あらじお蔵」。「地理総合 ラボ」「あらじお地理教材ラボ」などの旧名は使わない。
   - 例外として、歴史総合のページは既存の表記に合わせる。
2. **TOP へ戻るリンク**：リンク文言は「← TOPに戻る」、リンク先は `/`。
   - 通常のページでは、`<body>` の直後に次のバーを置き、CSS は `</head>` の直前に置く。
     ```html
     <style>
     .arg-home{background:#16271c;font:500 13px/1.4 "Zen Kaku Gothic New","Hiragino Kaku Gothic ProN","Yu Gothic",Meiryo,sans-serif;letter-spacing:.04em}
     .arg-home a{display:inline-flex;align-items:center;min-height:34px;padding:0 16px;color:#dbe6d6;text-decoration:none}
     .arg-home a:hover{color:#fff;text-decoration:underline;text-underline-offset:3px}
     .arg-home a:focus-visible{outline:2px solid #9fd0bb;outline-offset:-2px}
     @media print{.arg-home{display:none}}
     </style>
     ```
     ```html
     <div class="arg-home" role="navigation" aria-label="サイト"><a href="/">← TOPに戻る</a></div>
     ```
   - 全画面で動くアプリ（地図・3D・ゲームなど）では、バーが画面を隠すことがある。その場合は画面の隅のボタン群などに、同じ文言のリンクを置く。ほかの要素の下に隠れないことを必ず確かめる。
   - 歴史総合のページは `/rekishi/` に戻る（「← 歴史総合 ラボ TOPに戻る」）。
3. **アニメーションの設定（arg-motion）**：アニメーションを使う教材では、`<meta charset>` の直後に `/_templates/arg-motion.html` の中身をそのまま入れる。
   - 業務用PCなどで Windows の「アニメーション効果」がオフ（＝「アニメーションを減らす」設定）だと、`prefers-reduced-motion` を見て動きを止める教材が、再生ボタンを押しても動かなくなるため。
   - これを入れると、その設定の端末でも教材の動き（JavaScriptで動かすもの、ボタン操作で変わるCSSのtransition）は表示し、飾りのCSSアニメーション（animation）は止めたままにする。画面左下に案内が出て、「すべての動きを止める」を選ぶと従来どおり止まる（`localStorage` の `arageo-motion`・`arageo-motion-note` に保存）。
   - **教材を新しい版に差し替えるときは、このブロックが消えやすい。** 差し替え後に `arg-motion v1` の文字がページにあるか必ず確かめる。
   - `/_templates/` は、名前が `_` で始まるので公開サイトには出ない。
4. **サイト名の表記**：本文やフッターでは「あらじお蔵」と書く。
5. **ライセンス表記**：フッターに「© Takayuki Arai　CC BY-NC 4.0」の形で書く。

## 4. トップページのカード

トップページの構成：ヘッダー（地理総合・地理探究・地理ゲーム・ツール・総合資料・歴史総合の6項目＋検索）→ 冒頭（おすすめ教材10件のカルーセル）→ 授業から探す（科目×単元）／新着の教材 → 教材一覧（地理総合・地理探究の各単元 → 地理ゲーム → ツール → 総合資料）→ フッター

- 「作者について」（`#profile`）、「サイトポリシー」（`#site-policy`）、「プライバシーポリシー」（`#privacy`）は、同じ `/index.html` の中で切り替えて表示する。フッターから開く。
- 作者ページの画像は `/assets/author/` に置いている。

すべてのカードは `/index.html` の **カード置き場 `<div id="pool" hidden>`** に置く。置く位置はどこでもよい。JavaScript が属性を読んで、授業教材の各単元・地理ゲーム・ツール・総合資料の一覧、件数、新着、検索を自動で作る（教材の情報をスクリプトに書き足す必要はない）。教材は同じタブで開く（外部サイトへのリンクは別タブ）。

### 授業教材（テーマの中に番号付きカードで並ぶ）

```html
<a class="card" href="/thematic/<名前>/" data-role="lesson" data-theme="sogo-1" data-order="6" data-date="YYYY-MM-DD" data-field="交通・通信">
  <span class="kind">授業教材</span>
  <h3>教材名</h3>
  <p>紹介文（1〜2行。何ができる教材かを短く書く）</p>
</a>
```

- `data-theme`（テーマ）：
  - 地理総合：`sogo-1` グローバルにつながる世界（前期中間）／`sogo-2` 世界の人々のくらし（前期期末）／`sogo-3` 地球的課題の解決（後期中間）／`sogo-4` 自然環境と防災（後期期末）
  - 地理探究：`tankyu-1` 農林水産業（前期）／`tankyu-2` 鉱工業（前期）／`tankyu-3` 第三次産業・観光（後期）／`tankyu-4` 村落・都市と都市問題（後期）
- `data-order`：テーマ内の授業の順番。小さい順に並び、カードの番号（1, 2, 3…）になる。
- 教材のない単元には「準備中」の案内が自動で出て、件数の欄は「総合資料」になる。案内先の総合資料の単元は、スクリプト冒頭の `SUBJECTS` の `empty` で指定する（いまは `tankyu-3` の `#p124`・`#p133`）。教材を入れると案内は自動で消える。
- 単元（テーマ）を増やす・名前を変えるときは、スクリプト冒頭の `SUBJECTS` を編集する。単元の `id`（`sogo-1` など）は #リンク（例 `/#sogo-4`）なので、むやみに変えない。

### ツール（ツール欄にカードで並ぶ）

```html
<a class="card" href="/thematic/<名前>/" data-role="tool" data-type="シミュレーター" data-order="7" data-name="短い名前" data-related="sogo-4 tankyu-4" data-date="YYYY-MM-DD" data-field="自然環境">
  <span class="kind">シミュレーター</span>
  <h3>ツール名</h3>
  <p>紹介文（1〜2行）</p>
</a>
```

- `data-type` と `kind`（種類）は次のどれか：地図／シミュレーター／3D／ゲーム
- `data-type="ゲーム"` のツール（ノリツギマスター）は、ツール欄ではなく地理ゲーム欄に出る。
- `data-related`：「関連ツール」として名前を出す単元の id（空白区切りで複数可）。単元の教材一覧の下に文字リンクで出る。`data-name` がそのリンクの文字になる（地理ゲームのカードも同じ）。
- `data-order`：ツール欄での順番。

### 冒頭のおすすめ教材（カルーセル）

冒頭の右側に、おすすめの教材を10件まで、7秒ごとに切り替えて出す。出す教材と順番は、カード置き場のカードに付けた属性だけで決まる（スクリプトに教材名は書かない）。

```html
<a class="card" href="/thematic/<名前>/" … data-featured="3" data-preview="/assets/featured/<名前>.webp" data-catch="短い紹介（16字くらいまで）">
```

- `data-featured`：順番（`1`〜`10`）。番号の重複・範囲外・同じ教材の2回目は使わず、ブラウザのコンソールに警告が出る。
- `data-preview`：画像。教材の実際の画面を撮って、横長（約1.8：1、1440×800px）の WebP にして `/assets/featured/` に置く。他人の写真・図版が写る画面は使わない。
- `data-catch`（任意）：教材名の横に出る短い紹介。ないときはカードの紹介文を使う。教材名は `data-name`、なければ `<h3>` の「 ― 」より前。
- `data-position`・`data-zoom`（任意）：画像の位置（例 `50% 85%`）と拡大（例 `184%`）。
- 入れ替えるときは、外す教材のカードから4つの属性を消し、新しい教材のカードに同じ番号で付ける。
- 切り替えの秒数と最大件数は、スクリプト冒頭の `FEATURED_INTERVAL`・`FEATURED_MAX`。
- スクリプトが動かないときは、HTML に書いた まちラボ のリンク（`<a class=preview>`）がそのまま出る。
- 端末の「アニメーションを減らす」設定がオンのときは、自動再生しない（再生ボタンで動く）。トップページには arg-motion を入れない。

### 地理ゲーム（まちラボ）

- カード置き場の `data-role="game"` のカードは、地理ゲーム欄・新着・検索に使う。冒頭のカルーセルの1枚目は まちラボ（画面 `/thematic/machilabo/screen-play.jpg`）。
- まちラボの施設数・モードの内容が変わったら、カードの紹介文と、まちラボ本体の `description`・OGP の文をそろえて直す。

### 総合資料（総合資料欄にカードで並び、検索にも出る）

```html
<a class="card" href="/geography-basic/" data-role="lab" data-order="1">
  <span class="kind">総合資料</span>
  <h3>地理総合</h3>
  <p>紹介文（1〜2行）</p>
</a>
```

### 共通

- `data-date`：公開日。新着欄（新しい順に5件ずつ）と「NEW」（公開日から30日後まで。日本時間で数え、未来の日付には付けない）に使う。
- `data-field`（分野・カードの色）：自然環境／資源・産業／交通・通信／人口・都市／生活文化／地球的課題
  - ツール・地理ゲームのカードには分野の名前（タグ）も出る。授業教材のカードは単元で分けているので、タグは出さず色だけに使う。色は `/index.html` の CSS の「分野の色」で決めている。
- `data-keywords`（任意）：検索で見つけたい言葉（例 `data-keywords="河川地形"`）。画面には出ない。検索は教材名・紹介文・科目と単元の名前・この言葉から探す。
- 版を上げただけのときは、カードは基本的にそのままにする（内容が大きく変わったときだけ紹介文を直す）。
- 巡検しおり・マイクラノートはトップページに載せない。
- 巡検しおり（いちょう団地、`/junken-icho/`）は、他者の写真・図版と長い引用を含むため、2026年12月31日に非公開にした（ファイルは削除。過去の版はリポジトリの履歴に残る）。もう一度公開するときは、写真と図を差し替え、引用を短くした版にする。

### #リンク

- トップページ：`/#sogo`・`/#tankyu`（科目）、`/#sogo-1`〜`/#tankyu-4`（テーマ）、`/#game`・`/#tools`・`/#labs`、`/#lessons`（授業から探す）・`/#latest`（新着）、`/#profile`（作者について）、`/#site-policy`・`/#privacy`（ポリシー。各節は `#site-policy-1`・`#privacy-1` など）
  - 旧トップページの `/#about` は `#profile` へ、`/#policy` は `#site-policy` へ、`/#materials` は `#lessons` へ切り替わる。
- 総合資料：単元のボタンの `data-page` がそのまま #リンクになる（例 `/geography-basic/#p222`、`/geography-advanced/#p143`、`/geography-advanced/regional/#r6b`）。タブ（編・章・地域）は `#u1`・`#u2`…で開ける。

## 5. 公開前の点検項目

- [ ] タイトル末尾が「｜あらじお蔵」になっている
- [ ] 「← TOPに戻る」リンクがあり、ほかの要素に隠れていない
- [ ] 外部への送信がない：`fetch` / `XMLHttpRequest` / `sendBeacon` / `WebSocket` / アクセス解析タグ / 外部の `<script src>` / `<iframe>`
  - Google Fonts の読み込みと、出典としての外部リンク（地理院地図など）は可。
  - three.js・D3.js などのプログラム部品は、cdnjs・jsDelivr などから読み込まず、`/vendor/` に置いたものを使う（例 `<script src="/vendor/three-0.128.0/three.min.js"></script>`）。学校のネットワークで外部の配信サービスが止められていても動くようにするため。チャットの Claude が作った教材は CDN を使っていることが多いので、公開前に置き換える。`/vendor/` にない部品や版は、npm の公式パッケージから取り出して追加し、`/vendor/README.md` の表に足す。
  - 外部リンクの `target="_blank"` には `rel="noopener"` を付ける。
- [ ] アニメーションを使う教材に `arg-motion v1` のブロックが入っている（3-3）
- [ ] `localStorage` を使う場合は、キー名を教材名で始める（例 `machilabo-…`。サイト共通の設定は `arageo-…`）。個人情報は保存しない。
- [ ] **著作権**：教科書・副教材・市販スライド・他人のサイトの図版や文章をそのまま載せない。
  - リポジトリが公開なので、「URL を知っている人だけ」「noindex」にしても公開と同じ扱いになる（著作権法35条の授業目的の例外は、このサイトには当てはまらない）。
  - 地図・統計・図は、出典（データ名・提供元）を明記したうえで、自作したものを使う。
- [ ] 他の人が作った内容を含むファイルは、全体を読んでから公開する。
- [ ] スマホ幅（375px）とPC幅（1280px）で、横にはみ出さず、エラーが出ない（Claude Code で確かめられる）。

## 6. チャットの Claude と Claude Code の使い分け

- チャットの Claude で十分な作業：教材1ページの新規追加＋カード1枚、既存ページの差し替え、文言の小さな修正。
- Claude Code を勧める作業：1MBを超える大きなファイル（まちラボなど）、複数ページにまたがる修正や表記統一、ブラウザでの表示・動作の確認、著作権の点検。
