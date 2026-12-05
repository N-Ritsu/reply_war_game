# 激闘！レスバトル！で使っている外部のサービス

別のチャット(別の担当)で開発を続けるときに、最初に読む文書。**どのサービスを、何に使っていて、いまどの状態か**と、**うまくいかなかったことと、その対処**をまとめる。
細かい経緯は `docs/history/2026-11-05.md`(追記1〜61)、広告と課金の設計は `docs/広告の設計.md`、公開の手順は `docs/公開手順.md` を参照。

最終更新: 2026-12-05(この時点の状態。サービス側の画面や規約は変わることがあるので、作業の前に、本物の画面で確かめること)

## 全体の図

```
遊ぶ人のブラウザ
 ├─ 画面(HTML/CSS/JS・ガイドのページ) … Cloudflare Pages   https://reply-war-game.pages.dev
 ├─ 対戦・アカウント・購入の API      … Cloudflare Workers  https://reply-war-game.nrwebgame.workers.dev
 │     ├─ Durable Objects(ロビー・対戦の部屋)
 │     └─ D1(データベース: プレイヤー・戦績・回数・購入)
 ├─ 決済(広告削除 100円)             … Stripe Checkout(Webhook は Workers が受ける)
 ├─ 広告                              … Google AdSense(2026-12-02 に不承認 → 対処して、再審査の待ち)
 └─ 入口ページ(配布)                 … itch.io(準備だけ。未登録・未公開)
```

## 1. Cloudflare(画面の配信・対戦サーバー・データベース)

| 項目 | 内容 |
| --- | --- |
| 画面 | **Pages** プロジェクト `reply-war-game`。`https://reply-war-game.pages.dev`。`./scripts/build.sh` で `public/` を作り、`npx wrangler pages deploy public --project-name reply-war-game --branch main --commit-dirty=true` |
| サーバー | **Workers** `reply-war-game`(`server/`)。`cd server && npm run deploy`(ゲームのルール `js/data.js`・`engine.js`・`pvp.js` を、`server/src/game.generated.js` にまとめてから、デプロイする) |
| データベース | **D1** `reply-war-game`。表は `server/schema.sql`。作り直しは `npm run db:remote`(既存の表は消さない書き方) |
| 設定(公開の値) | `server/wrangler.toml` の `[vars]`: `ALLOWED_ORIGINS`・`PUBLIC_URL` = Pages の URL / `RATED_LIMIT_ENABLED = "0"` / `FREE_RATED_PER_DAY = "3"` / `REWARD_PLAYS = "3"` / `REWARD_MIN_MS = "5000"` / `AD_FREE_PRICE = "100"` |
| 秘密の値 | `STRIPE_SECRET_KEY`・`STRIPE_WEBHOOK_SECRET`(`wrangler secret put` で登録済み。**値は、ファイル・チャットに書かない**)。確認は `npx wrangler secret list`(名前だけ出る) |
| Pages の性質 | 存在しないファイルは、トップ(index.html)を **HTTP 200・text/html** で返す(ads.txt がないときに、これで気づきにくかった)。`/xxx.html` は、拡張子なしの URL に 308 で転送される。デプロイ直後の数秒は、古い種類(Content-Type)で返ることがある |

### うまくいかなかったこと(Cloudflare)
- **`wrangler` が「アカウントを取得できない」で失敗**(2026-11-17): 環境変数 `CF_API_TOKEN`(古い名前)を wrangler が優先して使い、そのトークンの権限か期限が足りなかった。→ **`bash -ic 'unset CF_API_TOKEN; npx wrangler …'`** で、wrangler の OAuth ログインを使えば成功する。トークン自体の直しは、ユーザーの任意の作業。
- **手元の通しテストが、本番の接続元の制限(`ALLOWED_ORIGINS`)で 403 になる**: 手元で `wrangler dev` を起動するときは `--var ALLOWED_ORIGINS:`(空=制限なし)を付ける。手元の DB が空なら `npm run db:local`。
- **`pkill -f` で、自分のシェルを終わらせてしまう**: パターンが、自分のコマンド行にも一致するため。PID で止めるか、ポートを変えて起動し直す。

## 2. Google AdSense(広告)

| 項目 | 内容 |
| --- | --- |
| サイト運営者の番号 | `ca-pub-3259688166266003`(ページに載る公開の値。前作「ふるさと百代記」と**同じアカウント**。アカウントは1人1つ) |
| サイト | `reply-war-game.pages.dev` |
| ads.txt | `scripts/build.sh` が `public/ads.txt` を自動で作る(1行: `google.com, pub-3259688166266003, DIRECT, f08c47fec0942fa0`)。公開側で text/plain の1行を確認済み |
| サイトの確認用タグ | `index.html` とガイドの全ページの head に `<meta name="google-adsense-account" content="ca-pub-3259688166266003">`(これだけでは、広告は出ない) |
| 状態(2026-12-02) | **不承認**(下の「うまくいかなかったこと」)。対処して、再審査をリクエストする段階。**承認されたかどうかは、AdSense の画面で確かめること** |
| 広告ユニット | まだ作っていない。承認後に、ディスプレイ広告(レスポンシブ)を作り、番号を `js/config.js` の `ads.bannerSlot` に入れる |
| ゲーム向けの広告 | **全画面広告・リワード広告は、H5 ゲーム広告(Ad Placement API。`adBreak`)で、サイトの審査とは別の申し込み・審査**。コードは `js/ads.js` の `adsense` の出し元にあるが、**本物では一度も動かしていない** |

### うまくいかなかったこと: サイトの審査で不承認(2026-12-02)
- **AdSense の表示**: 「パブリッシャーのコンテンツを含まない画面における Google が配信する広告の扱い」。次のような画面には広告を置けない: コンテンツがない・**有用性の低いコンテンツ**・作成中・アラートやナビゲーションなど**行動が目的の画面**。
- **原因(確認済み)**: 公開していたのはゲーム画面だけで、トップページの文字を数えると**約440文字**、中身はボタンやラベル(「レスバ開始！」「BGM ON」など)だけだった。ゲーム画面は、Google から見ると「行動が目的の画面」で、**読んで役に立つ文章(パブリッシャーのコンテンツ)がなかった**。
- **教訓**: **ブラウザゲームは、ゲーム画面だけでは、AdSense のサイト審査に通りにくい**。審査の前に、遊び方・攻略・用語集・よくある質問などの、**文章のページを用意して、ゲームのトップからリンクしておく**。

### 対処したこと(2026-12-02)
- **ガイドのページ 14 枚を追加**(`/guide/`): ガイドのトップ・NPC戦の遊び方・オンライン対戦の遊び方・言葉の一覧・対戦相手の一覧と相手ごとの攻略(6)・用語集・よくある質問・このゲームについて(運営者・お問い合わせ)。全体で約1万2千文字。
- **作り方**: `scripts/build-guide.js` が、ゲームのデータ(`js/data.js`・`js/pvp.js` の設定)から作る(`build.sh` から呼ばれる)。**ルールや数値を変えると、ガイドも一緒に変わる**。手で `public/guide/` を書き換えない。
- **文章の方針**: ゲームの言葉づかいが、掲示板の言い争いのパロディ(演出)であることを、各ページに明記。**暴力的・自傷を思わせる台詞は、ガイドに引用しない**(AdSense のポリシーで、不適切と判断されないように)。
- `sitemap.xml`・`robots.txt` を追加(`build-guide.js` が作る)。タイトル画面の下に、ガイドへのリンクを追加。
- テスト(`node tests/run.js`)に、ガイドのページ数・リンク切れ・全言葉の掲載・`noindex` なし・sitemap の確認を追加。

### これからの対処(次の担当へ)
1. **再審査をリクエスト**(ユーザーの作業。AdSense の画面から)。結果が出るまで、数日〜数週間かかることがある。
2. **Google Search Console に登録して、`sitemap.xml` を送る**(まだ。ガイドのページが、Google に見つけてもらいやすくなる。前作では、HTML タグで所有者を確認した)。
3. **また不承認なら**: 相手ごとの攻略ページ(それぞれ約800文字)を厚くする・更新情報のページを足す、など。**同じ内容の繰り返しで、文字数だけ増やさない**(有用性の低いコンテンツと判断されやすい)。
4. **バナーを置く場所の判断(ユーザーに未確認)**: `docs/広告の設計.md` の当初の仕様は「バナーは全画面(タイトル・NPC戦・対戦)の下」だが、**ゲーム画面は「行動が目的の画面」なので、同じ理由で問題になりやすい**。また、手札のカードとバナーが近く、誤クリックを誘う配置の懸念もある。**ガイドのページ(読む画面)にだけバナーを置く**のが安全、と提案済み。ユーザーの答えを聞いてから、実装を合わせる。ゲーム画面の広告は、H5 ゲーム広告(全画面・リワード)で行う。
5. **承認後の手順**: 広告ユニットを作る → 番号を `js/config.js` に(`ads.provider: 'adsense'`・`client`・`bannerSlot`)→ 確認用の広告(`?ads=mock`)とテストで確かめる → Pages に再デプロイ。
6. **リワード広告は、H5 ゲーム広告が承認されて、本物で出せるようになってから**、サーバーの `RATED_LIMIT_ENABLED = "1"`(1日3回+広告で+3回)。**先に "1" にすると、4回目から遊べなくなる**。

### 広告のスイッチ(2026-12-02 に分けた)
| 出すもの | スイッチ | 今の値 |
| --- | --- | --- |
| バナー・全画面広告 | 画面の `js/config.js` の `ads.provider`(`'none'` / `'mock'`(確認用) / `'adsense'`) | `'none'` |
| レート戦の1日の回数制限+リワード広告 | サーバーの `RATED_LIMIT_ENABLED`(`server/wrangler.toml`) | `"0"` |

- 以前は `ADS_ENABLED` という名前で、「広告と回数制限が1つのスイッチにつながっている」と説明していたが、**誤り**だった(実際は、回数制限だけを制御していた)。名前を変えて廃止した。古い文書に `ADS_ENABLED` が出てきたら、`RATED_LIMIT_ENABLED` のこと。
- 確認用: 公開サイトでも `?ads=mock` を付けると、その画面だけ、確認用の広告と「広告を消す」ボタンが出る(一般の人には出ない)。

## 3. Stripe(決済: 広告削除 100円)

| 項目 | 内容 |
| --- | --- |
| アカウント | 前作と同じアカウント。**今は、サンドボックス(テスト環境)の鍵**が、Workers に登録されている |
| 仕組み | `server/src/pay.js`: `/api/checkout` で Stripe Checkout の支払いページを作る → 支払い後、Stripe が **Webhook**(`https://reply-war-game.nrwebgame.workers.dev/api/stripe-webhook`。イベントは `checkout.session.completed`。ペイロードはスナップショット)を送る → 署名を確かめて、広告削除を付ける。**画面からは、付けられない**。同じ通知が2回来ても、1回だけ反映 |
| 確認済み(2026-11-17) | サンドボックスで、本物の Stripe との通しの購入に成功(D1 に `payments` 1件 `cs_test_…`・100円、`entitlements` 1件)。署名のない通知は 400 で拒否 |
| 未確認 | 本番(ライブ)の鍵での購入。広告が実際に消える見た目(広告がまだないため) |
| 注意 | **`PAYMENT_MODE = "mock"` は、本番では絶対に付けない**(買わずに広告削除が付く)。返金しても、広告削除は自動では外れない(D1 から手で外す)。**ユーザーの端末には、テスト購入の広告削除が付いている**(広告を試すときは外す) |

### 本番の鍵に替える手順(広告が出るようになってから)
- 広告がまだ出ないうちに「広告削除」を売らない(買っても何も変わらないため)。順番: **AdSense の承認 → 広告を出す → 決済の本番化**。
1. ユーザーが Stripe の本番側で、本人確認・口座を済ませる。
2. 本番側で Webhook を作り直す(同じ URL・同じイベント)。
3. `sk_live_…` と本番の `whsec_…` を、`wrangler secret put STRIPE_SECRET_KEY` / `STRIPE_WEBHOOK_SECRET` で入れ直す(**値は、ユーザーが入力の画面に貼る**)。
4. `PAYMENT_MODE` が付いていないことを確かめる。

## 4. itch.io(配布の入口)

| 項目 | 内容 |
| --- | --- |
| 状態 | **準備だけ。未登録・未公開**。公開範囲は、広告と課金の準備ができるまで Draft か Restricted(ユーザーの方針) |
| 方式 | 入口ページ(`itch/index.html`)の「▶ あそぶ / Play」で、`https://reply-war-game.pages.dev/` を**新しいタブで開く**(前作と同じ)。ゲーム本体を itch.io の枠に埋め込まない(ブラウザの保存・広告・決済が、枠の中で動かない恐れ) |
| 配布物 | `out/itch-reply-war-game.zip`(`index.html` と `cover-battle.jpg` を直下に)。カバー画像は `itch/cover-630x500.png`(zip とは別に、itch.io の欄に設定)。文章の案は `itch/itch-page.md` |
| うまくいかなかったこと | itch.io の埋め込み枠は横長で低い(約 876×510)。最初の入口ページは、画像が枠より高く、ボタンが枠の外に出て、タイトルも画像に重なっていた → 枠の形に合わせて並びを変える作りに直した。また、画像の場面が「攻撃直後」で、ダメージ表示が相手の顔に重なっていた → 攻撃の0.6秒後の場面に差し替えた |

## 5. 連絡先・公開する名前

| 項目 | 内容 |
| --- | --- |
| 屋号 | **N-R**(規約・特商法の表記・ガイドで使う) |
| 公開する連絡先 | **nrwebgame@gmail.com**(規約・特商法・ガイド) |
| 公開しないもの | 氏名・住所・電話番号・個人のメールアドレス。特商法の表記では「請求があった場合には遅滞なく開示します」と書いている。**文書・コード・外部のサービスの公開欄に、個人の情報を書かない** |

## 6. 開発に使っているもの(遊ぶ人には関係しない)
- **wrangler**(Cloudflare の CLI): `server/node_modules` に入っている。ログインは OAuth(上の 1 の注意)。
- **Playwright**(画面の撮影・確認): 作業用の一時フォルダに入れて使う(消えることがあるので、その都度入れ直す)。Chromium は `~/.cache/ms-playwright` にあるもの、足りないライブラリ(libnss3・libnspr4)は `apt-get download` して展開し、`LD_LIBRARY_PATH` で渡す。
- **テスト**: 画面側 `node tests/run.js`(713項目)/ サーバー `cd server && npm test`(手元の `wrangler dev --local --var ALLOWED_ORIGINS:` を先に起動。回数制限ありの確認は `--var RATED_LIMIT_ENABLED:1 --var PAYMENT_MODE:mock --var STRIPE_WEBHOOK_SECRET:whsec_test` で 90項目、なしで 72項目)。

## 7. お金のかかるもの・入るもの
| 項目 | 内容 |
| --- | --- |
| かかるもの | Cloudflare(Pages・Workers・D1・Durable Objects)は、今の使い方では無料の範囲のつもり(使用量が増えたら、Cloudflare の画面で確かめる)。Stripe は、売れたときの手数料だけ(返金しても、手数料は戻らない) |
| 入るもの | 広告削除の購入(Stripe の手数料を引いた額)、広告(AdSense。**承認されてから**) |

## 8. 進め方の約束(ユーザーとの取り決め)
- 返事・文書は日本語。コードは Claude が書く。
- **変更のたびに、テストのあと、Pages(と、サーバーの変更なら Workers)へ再デプロイまで Claude が行う**(2026-11-17 にユーザーが許可)。公開側で反映を確かめる。
- GitHub(`N-Ritsu/reply_war_game`)に送るのは **docs だけ**(`git add -n -A` で確かめてから)。コードは手元だけ。
- 作業ごとに `docs/history/2026-11-05.md` に追記する。
- 秘密の値(API トークン・Stripe の鍵・Webhook の秘密)を、表示・保存しない。登録はユーザーが入力の画面で行う。本人確認・口座・2段階認証・AdSense の住所確認は、ユーザーにしかできない。
- 確かめられないこと(本物の広告・実機・itch.io の表示など)は「未確認」として報告する。
