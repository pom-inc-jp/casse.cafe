# いまの状況（casse.cafe）

新しいチャットで作業を始めるときは、まずこのファイルを読む。作業が終わったら、この表を最新に書き換える。

最終更新：2026-12-25

## トップの動画

日英で、いまの写真と縦の動画を交互に見せる。動画は `src/static/top-video-v1/`（mp4 と同じ名前の jpg）、説明と位置は `site.json` の `hero.movies`、並びは PC が `moviesPc`（3本で1組）、スマホが `moviesPhone`（写真1枚のあとに1本ずつ3回。本数は3の倍数）。繰り返さず、動画が終わると次へ進むので、PC の同じ組の3本は長さをそろえる。動画を替えるときは、置き場の名前の番号も上げる（公開フォルダの mp4 入りのフォルダは上書きされないため）。

## トップ・ガイドのフォント
src/assets/fonts の WOFF2 は公開ページとガイド原稿に使う文字を含む。未収録の文字は端末の書体で表示。文字追加時は原稿から文字集合を作り、@expo-google-fonts の同じウェイトの TTF を pyftsubset --no-hinting と wawoff2 で再圧縮する。ファイル名の版と src/assets/fonts/local-v2.css の参照、src/_partials/localFonts.html のCSSの版を合わせて更新し、OFL を残す。

2026-12-25　確認用のガイド4記事＋追加1記事（record-or-cassette）を見直し（draft/cafe-guides-v4、未公開）。公開中の記事と重なっていた写真を差し替え（新しい切り出しは /guide-photo-v6/）、営業日のお知らせを期間限定でガイドの冒頭に出すしくみを追加（news.json の guide。書き方は README。公開中の記事にも出る）、書体に足りない文字を足して v2 に更新。料金を本文に直接書いている記事（shibuya-takeout・record-or-cassette）は、料金を変えたら本文も直す。写真・動画の右クリック・長押し・ドラッグでの保存メニューを出さない設定を全ページに追加（画面の写しなどは防げない）。公開は川浦さんの確認後。

2026-12-21　来店前の疑問に答えるガイドを確認用に追加（shibuya-takeout）。本番への移行は記事と一覧の差分のみ。公開時に料金・利用条件を再確認し、最新のmainの表示速度対策を維持する。

## 過ごし方ガイド（第3版）
12月21日追加分を含む3記事は確認用。公開済み1記事と分けて管理。新規記事の動画は /guide-video-v5/ に配置し、確認後に公開する。

第3版を /guide/ に追加。お知らせ・RSSとは別管理。記事内のリンクはサイト内のみ。人物の動きが伝わる短い無音動画を追加。動画は /guide-video-v3/ と /guide-video-v4/ に分けて配置。

## 公開の状態

| 項目 | 状態 |
| --- | --- |
| 本番 | 2026年11月に WordPress から切り替えて公開中。`CASSE_LIVE` が true で、`main` に入るたび、と毎日 3:10（日本時間）に反映 |
| 公開のしくみ | site-tools の共通ワークフロー（`deploy-static.yml@v1`）。接続情報は組織の Secrets |
| 残すもの | `casse_movie_app/` など `_movie_app` で終わるフォルダ、`casse_app/`、`movie/`・`movie_app/`、mp4 の入ったフォルダ、`.well-known/`、`wp-content/uploads/`、Search Console などの確認ファイル |
| ページ | トップ・`/menu/`（日英）・`/news/`・`/en/`・`/shooting/`（撮影・取材） |
| 共通の部品 | 右下の「上へ戻る」丸ボタン（全ページ。操作が止まって1秒後に表示）、薄い水色のフッター（住所・営業時間などの一覧。JASRAC番号はフッターに出さない）、スマホのカセットのメニュー（押すと裏返って全画面メニュー、閉じるたびにA面/B面が入れ替わり、面はブラウザに記憶）。RECOCO と同じ形。リンクはサイト全体で下線なし（マウスを乗せると水色、文中のリンクは太字。アイコンのないリンクには細い線の矢印（→、外部サイトは ↗）を付ける。メニューの今いるページ印だけ下線） |
| お知らせ | 最新は 2026-12-24「特別営業期間のお知らせ 2026冬」（id `20261224-special-period`。冬休み期間 12/24〜12/28、チャージ料金は土日祝日料金と同額。日英、画像なし）。その前は 2026-11-26「12月1日（火）臨時休業のお知らせ」（日英、終日撮影のため。カレンダーは `src/assets/img/news/20261126-temporary-closure-calendar.png`、受け取った画像のまま）と、同じ日の「年末年始休業のお知らせ」（日英、営業カレンダーは `src/assets/img/news/20261126-new-year-holiday-calendar.webp`。受け取った画像の端の白い帯と線だけを切ったもの。休業明け以降も残す。11-20 に出した同じお知らせ（12/1の臨時休業の一文入り）は依頼者の指示で削除した）。`/news.json` を公開し、announce 以外を pom-inc.co.jp が取り込む（`newsSources` 追加済み）。`campaign` は「イベント」と表示 |
| 計測 | GTM `GTM-MGV4V8R6`（公開バージョン2）に GA4 の Google タグ（`G-Q9Y1B6JZJW`、GA4 は株式会社ポム／casse.cafe プロパティ 514856526）と、`click_cta`・`link_click` の GA4 イベントタグを入れた。サイト側は dataLayer に送るだけで、gtag は直接入れていない。GA4 にカスタム定義（cta_name・cta_label・cta_place・link_type・link_place）と探索レポート「ボタン別クリック数（click_cta）」あり |

## やりかけ・次にやること

- [ ] 二重計測：旧 WordPress（Site Kit）のタグ `GT-TWRW7L9` が RECOCO の GA4 に CASSE を送っていた。静的サイトには入れていないので、GA4 のリアルタイムで RECOCO 側に CASSE のページが出なくなったか確認する（まだ出る場合は、旧 WordPress がどこかで動いていないか調べる）
- [ ] Search Console でサイトマップ `https://casse.cafe/sitemap.xml` を送信する（済んでいたらこの行を消す）
- [ ] menu.json の `showPhotos`：写真がそろったら true にする

## 決めたこと

- アクセスの表記は「渋谷駅C1出口から徒歩4分」にそろえる（英語は 4 minutes' walk from Shibuya Station Exit C1）
- 色は黒・白・水色が基本。紫は取材側だけ、赤は特に大事な注意だけ
- 「日本初」はこのサイトでは使わない（会社サイトの紹介でだけ使う）
- 撮影は「場所の貸し出し」。雑誌は「〇〇の撮影に店内をご利用いただきました」と書く
- 旧メニューPDFのURLは印刷物のQRコードが指しているので、`/menu/` への転送を残す
- 本番に関わる変更は、プルリクエストを出して管理者の承認後にマージする
- スマホのメニュー・上へ戻る・フッターの形は RECOCO（`pom-inc-jp/recoco.cafe`）とそろえる
- 2026-11-22：川浦の判断で、「日本初」は RECOCO（各席にレコードプレーヤー）・CASSE（カセットテープカフェ）・RETOPO（Y2Kカルチャーをテーマにした平成体験型カフェ）にだけ使う、に全サイトでそろえた（それまではサイトごとに決まりが違っていた）

## 関連するサイト

| サイト | 管理 |
| --- | --- |
| pom-inc.co.jp | GitHub `pom-inc-jp/pom-inc.co.jp`。このサイトの `/news.json` を取り込む |
| site-tools | GitHub `pom-inc-jp/site-tools`。公開のワークフロー |
