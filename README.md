# Yusuke Mukaiyama

Web エンジニア / AI エンジニアです。Ruby on Rails・Django で実務2年。
Web アプリケーションの要件定義から設計・開発・運用までを担当し、Claude などの生成 AI を業務やアプリケーションに組み込んでいます。

## できること

- **Web アプリケーション開発** — 要求・要件定義 → 設計 → 開発 → 運用まで一貫して担当
- **LLM アプリケーション開発** — 生成 AI を組み込んだ Web アプリケーションの設計・開発・運用
- **業務への AI 導入・内製化支援** — 生成 AI の活用設計から、社内の方が Claude Code や Codex を自分たちで使いこなせるまでの伴走
- **業務の自動化** — Web サイトの更新検知・通知、定型作業の自動化

## 代表的な仕事

### Stay Inbox — 民泊ホスト向けの AI 返信案サービス（[リポジトリ](https://github.com/YusukeMukaiyama/stay-inbox)）

Airbnb に届くゲストの問い合わせ（日・英・中・韓）を読み取り、物件情報と FAQ をもとにした返信案を LINE に届ける LLM アプリケーションです。要件定義から設計・開発・運用まで一人で担当し、知人の民泊ホストの物件で本番運用しています。

- 返金やトラブルなど、機械が答えてはいけない問い合わせは案を作らず、人の判断に回す設計
- FAQ にない質問は、根拠のない事実を書かずに空欄で示し、ホストが確認してから返信する
- 本文と OAuth トークンは暗号化して保存し、LLM に渡す前に氏名・連絡先などを置き換える
- テスト 2,600 件超（単体・Worker 上の統合・ブラウザ）。CI は並列化して約10分を約2分に短縮
- TypeScript / Cloudflare Workers・D1・Durable Objects・Queues・Workers AI / Gmail API・Pub/Sub / LINE Messaging API

### 業務への AI 導入・内製化支援

税理士法人などで、日々の業務に生成 AI を取り入れる支援をしています。「何から始めればいいか分からない」段階から、実際の業務で使える形にし、社内の方が Claude Code や Codex を自分たちで使いこなせるところまで伴走します。

### 地域のお店・教室・宿泊施設の HP 制作と運用（[実績](https://ouen-hp.jp/)）

ジム・飲食店・道場・教室・宿・企業など10件以上のサイトを、要件整理から公開後の運用まで担当しています。

- 要件整理 → 設計 → 実装 → QA → 運用の手順を共通化し、公開前に Lighthouse とブラウザでの表示確認を通す
- お店の方が LINE を送るだけでお知らせを更新できる仕組みを用意
- Astro / Cloudflare Pages・Workers

### 業務の自動化

- **Web サイト更新通知** — 指定した Web サイトの更新を自動で検知し、メールや LINE で通知
- **定型作業の自動化** — 料金明細の取得・空き枠の監視・定期レポートの作成などを、Python / Google Apps Script / LINE Messaging API で定期実行

## 技術

| 領域 | 主に使うもの |
| --- | --- |
| 言語 | Ruby / Python / TypeScript / JavaScript / HTML / CSS |
| フレームワーク | Ruby on Rails, Django, Astro |
| 生成 AI | Claude（API・Claude Code）, Codex, Workers AI |
| インフラ | Cloudflare (Workers / D1 / Durable Objects / Queues / Pages)<br>AWS (ECS / Fargate / ECR / EC2 / RDS / ALB / VPC / S3 / IAM / CloudWatch / Route 53 / Lambda / Secrets Manager) |
| IaC | Terraform, AWS CDK |
| テスト・CI | RSpec, Vitest, Playwright, GitHub Actions |

## 資格

- 応用情報技術者（2025年4月）
- 基本情報技術者（2024年10月）
- AWS Certified Cloud Practitioner（2025年6月）

## 連絡先

お仕事のご相談は [ouen-hp.jp](https://ouen-hp.jp/) からどうぞ。
