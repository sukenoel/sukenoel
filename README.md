# Yusuke Mukaiyama

Ruby / Rails のバックエンドエンジニアです。
課題の整理から設計・テスト・本番運用まで、自分で持って最後まで回します。

「動けばいい」で止めず、**壊れたときにどうなるか**まで決めてから出すのが信条です。

---

## 一緒に働くと、こんな人です

- **本番で使われるところまで持っていく** — 作って終わりにせず、実際の利用者がいる状態で運用し、出てきた課題を直し続けます。
- **事故を起こさない側に倒す** — 判断に迷う処理は、自動で進めずに人の確認へ回す設計にします。危ない操作は既定でオフにし、条件がすべて揃ったときだけ開けます。
- **テストと CI で品質を説明する** — 「たぶん大丈夫」ではなく、テストの件数と CI の結果で示します。遅い CI は並列化して待ち時間を削ります。
- **使う人の業務から考える** — 技術者ではないお店の方や民泊ホストと直接話し、困りごとを仕様に落としてきました。
- **AI を道具として使いこなす** — Claude Code や Codex で開発を速めつつ、手順書とテストの関門で品質を一定に保ちます。

## 代表的な仕事

### Stay Inbox — 民泊ホスト向けの返信案サービス（[リポジトリ](https://github.com/YusukeMukaiyama/stay-inbox)）

Airbnb の通知メールを読み、物件情報と FAQ に基づく返信案を LINE に届けます。2026年8月に MVP を作り、10月から知人の民泊ホストの物件で本番運用しています。

- **送信の判断は人に残す設計** — 既定は返信案だけ。返金・苦情・鍵のトラブルなどは案を作らず、ホストにすぐ知らせます。
- **個人情報を守る** — 本文と OAuth トークンは暗号化して保存し、AI に渡す前に氏名・連絡先などを置き換えます。
- **テスト 2,600 件超** — 単体・Worker 上の統合・ブラウザの3層。CI は並列化して約10分を約2分にしました。
- Cloudflare Workers / D1 / Durable Objects / Queues / Workers AI、Gmail API・Pub/Sub、LINE Messaging API、TypeScript

### 地域のお店の HP 制作 — 10件以上を制作・運用（[実績](https://ouen-hp.jp/)）

ジム・飲食店・道場・教室・宿・企業などのサイトを、ヒアリングから公開後の改善まで担当しています。

- 要件整理 → 設計 → 実装 → QA → 運用の手順を共通化し、案件をまたいで同じ品質で回しています。
- 公開前に Lighthouse とブラウザでの表示確認を必ず通します。
- お店の方が LINE を送るだけでお知らせを更新できる仕組みを用意し、公開後も自分たちで更新できるようにしています。
- Astro / Cloudflare Pages・Workers

### 身のまわりの定型作業の自動化

料金明細の取得・空き枠の監視・定期レポートの作成などを、LINE Messaging API / Python / Google Apps Script で定期実行し、日々の運用に使っています。

## 本業で大事にしていること

Ruby on Rails で API と大量データの定期処理を設計・実装しています。

- **fail-fast** — 不正な入力や設定漏れを握り潰さず、その場で落として原因をすぐ特定できるようにする
- **データ量が増えても耐える** — 全件をメモリに載せず流して処理する
- **責務を分けてテストする** — 取得・変換・出力を分け、それぞれ単体で確かめられる形に保つ

## 技術

| 領域 | 主に使うもの |
| --- | --- |
| 言語 | Ruby / TypeScript / Python |
| バックエンド | Ruby on Rails, RSpec |
| インフラ | Cloudflare (Workers / D1 / Durable Objects / Queues / Workers AI), AWS（Certified Cloud Practitioner）, Supabase |
| フロントエンド | Astro |
| テスト・CI | RSpec, Vitest, Playwright, GitHub Actions |
| その他 | Docker, Google Apps Script, LINE Messaging API |

## 連絡先

お仕事のご相談は [ouen-hp.jp](https://ouen-hp.jp/) からどうぞ。
