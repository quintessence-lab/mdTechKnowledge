---
title: "Claude Cowork アップデートまとめ"
date: 2026-04-26
category: "Claude技術解説"
tags: ["Claude", "Cowork", "エージェント", "Claude Desktop", "Computer Use", "KPMG", "Claude for Legal", "Finance Agents"]
excerpt: "AnthropicのデスクトップAIエージェント機能「Claude Cowork」のリリースから2026年4月GA移行・Live Artifacts・Amazon Bedrock対応・Claude for Small Business・PwC 拡大パートナーシップ・KPMG Digital Gateway（276,000人 / 138 か国 / 2026-05-19）・Claude for Legal（20+ MCPコネクタ・12 practice-area プラグイン、2026-05-12）・Finance Agents 10 テンプレート（2026年5月）・Cowork 5時間制限2倍キャンペーン（2026年6月）・エンタープライズ向けコネクタ一括認可EMA（Okta／2026-06-18ベータ）・Cowork の Web/iOS/Android 展開とリモートセッション（2026-07-07）・Claude for Teachers 米国K-12教育者向け無料プログラム（2026-07-14）・Chrome サイドパネルの完全 Cowork セッション化（会話とスキル/コネクタを desktop/web/mobile と共有、ブラウザ内クリック・フォーム入力等の実アクション対応、Max/Team から展開、2026-08-12）・Claude Tag が新体験へ完全移行（チャンネルメモリ・スタンディングインストラクション・ambient mode、2026-08-03）・Cowork Built-in Browser（デスクトップアプリ専用の隔離ブラウザでナビゲート・クリック・入力、ユーザーのタブ/パスワードは非共有、2026-08-26）・Smart Reports（Enterprise向けベータ、チームの利用状況・コスト・スキル候補を自動分析）・CoworkとChatが1つのClaudeに統合（Claude Docs/Claude Slides新設・Design会話内対応、Pro/Maxから数週間かけてロールアウト、2026-09-16）・Claude Tagがチャンネルでの個人コネクタに対応（レビューモード/オートモード、Teamプランでロールアウト中、2026-09-24）・Claude for Google Workspace（Docs/Sheets/Slidesのサイドバー＋コネクタ、公開ベータ、2026-10-06）・Claude Desktop v2.16120.0〜v2.31226.0のCowork関連更新（スケジュールタスクの既定がAutomatically approveに、macOS 14以降必須、11月10日のUnified Claude全組織オン）までのアップデートをリリース順に整理。 2026-11-19更新: Claude Meetings（11/12 ベータ）、Claude Whiteboards・Claude Sheets（11/10 ベータ）、Dashboards から Claude Data への改称（GA）を追記。 2026-11-28更新: 11/20 の Computer use（ベータ・Team と Enterprise）と iOS アプリの見た目の刷新、11/24 の Artifact のアプリ化（ベータ）・月次 recap の正式化・接続アプリとのファイル受け渡し（ベータ）を追記。 2026-12-19更新: Dispatch の廃止と Microsoft 365 のファイル全体の取得を追記。"
updatedDate: 2026-12-19
draft: false
---

**最終更新**: 2026-08-14
**注記**: Claude Coworkはバージョン番号が公開されておらず、日付ベースのリリースノート形式です。**2026年4月9日にGA（一般提供）へ移行**しました。

---

## 概要

Claude CoworkはAnthropicが提供するデスクトップAIエージェント機能。Claude Desktopアプリの一部として2026年1月に研究プレビュー開始。ローカルファイルへのアクセス・複数ステップのワークフロー実行・マルチエージェント並列処理が可能。

---

## リリースタイムライン

### 2026年1月：初回リリース

| 日付 | 内容 |
|------|------|
| 1月12日 | **研究プレビュー開始（Maxプラン）** ― ローカルフォルダへのアクセス許可、ファイル読み書き、複数ステップのワークフロー実行、成果物生成、仮想マシン上での隔離実行、マルチエージェント並列処理、Agent Skills（Excel/PPTX/DOCX/PDF）統合 |
| 1月16日 | **Proプランへ拡大** ― macOS版Claude DesktopのProプランユーザーが利用可能に |
| 1月23日 | **TeamおよびEnterpriseプランへ拡大** |

---

### 2026年2月：エンタープライズ強化

| 日付 | 内容 |
|------|------|
| 2月24日 | **大規模エンタープライズ向けアップグレード** |
| | ・プライベートプラグインマーケットプレイス（Team/Enterprise）― 社内GitHubリポジトリ接続で社内専用プラグイン管理 |
| | ・新プリビルトプラグイン10種以上（HR・デザイン・エンジニアリング・財務分析・投資銀行・株式リサーチ・PE・ウェルスマネジメント等） |
| | ・新MCPコネクタ13種：Google Drive / Google Calendar / Gmail / DocuSign / Apollo / Clay / Outreach / SimilarWeb / MSCI / LegalZoom / FactSet / WordPress / Harvey |
| | ・管理者用「Customize」セクション追加（スキル・プラグイン・コネクタを一元管理） |
| 2月25日 | **定期タスク・スケジュール機能** ― 繰り返し実行タスクおよびオンデマンドタスクの作成・スケジュール設定が可能に |

---

### 2026年3月：永続スレッド・コンピュータ使用

| 日付 | 内容 |
|------|------|
| 3月17日 | **永続エージェントスレッド（Pro/Max 研究プレビュー）** ― Claude Desktop・iOS/Androidアプリから一貫したCoworkタスク管理スレッドにアクセス可能。Maxプランから段階ロールアウト後、Proプランへ展開 |
| 3月23日 | **コンピュータ使用（Computer Use）研究プレビュー（Pro/Max・macOS）** ― Claudeが画面上でのクリック・ファイル操作・開発ツール実行・ナビゲーションを自律実行。「Dispatch」機能との統合でユーザー不在中もPCを操作してタスク継続。Windows対応は近日公開予定 |

---

### 2026年4月：GA（一般提供）移行

| 日付 | 内容 |
|------|------|
| 4月9日 | **GA（一般提供）へ移行** ― Research Previewを終了し、Pro/Maxを含む全有料プランで正式提供開始。macOS/Windows Desktopが正式GAに到達。エンタープライズ向けには次の6機能を追加 |
| | ・**ロールベースアクセス制御（RBAC）** ― チーム・ユーザーグループ単位で機能権限を階層的に割り当て可能 |
| | ・**グループスペンド制限** ― チーム・部門単位でのコスト上限設定 |
| | ・**利用分析（Usage Analytics）** ― 管理ダッシュボードから詳細な使用状況レポートを参照 |
| | ・**Analytics API** ― 利用データをプログラマブルに取得し、社内BIや既存の可観測基盤と連携 |
| | ・**OpenTelemetry拡張対応** ― コンプライアンス・セキュリティツール互換の詳細イベントデータを出力 |
| | ・**Zoom MCPコネクタ／ツール単位のコネクタ制御** ― 会議サマリー・アクションアイテム連携と、コネクタごとのきめ細かなアクセス管理 |
| 4月14日 | **Claude Desktop全面リデザイン** ― IDE型ワークスペースへ刷新。マルチセッションサイドバー、Routines（定期タスク）統合、統合ターミナル、Diffビューア再構築、ドラッグ&ドロップレイアウト、ファイルエディタ内蔵、プレビューペインを追加 |
| 4月15日頃 | **Computer Use（Windows対応）GA** ― 3月にmacOSで先行公開された画面操作機能がWindowsでも一般提供。Dispatchによるユーザー不在時のPC代理操作にも対応 |
| 4月16日頃 | **インライン可視化の標準化** ― グラフ・図表・チャートをCoworkレスポンス内に直接生成。ファイル出力を介さずチャット内でインタラクティブに確認可能 |
| 4月20日 | **Live Artifacts** ― アプリ・ファイルに接続し、開くたびに最新データへ自動更新されるダッシュボード／トラッカーを生成。専用サイドバータブにバージョン履歴付きで保存され、Asana・Linear等のSaaSやローカルファイルをデータソースに利用可能。現時点では個人利用向け（共有・デバイス間同期は未対応） |
| 4月下旬 | **iOS/Androidアプリでのタスク実行対応拡張** ― 永続スレッド閲覧に加え、モバイルからCoworkタスクの起動・進捗確認・成果物プレビューが可能に |
| 4月27日週 | **Amazon Bedrock版Claude Cowork提供開始** ― AWSエンタープライズビルダー向けにClaude CoworkをAmazon Bedrock経由で利用可能に。AWSインフラ内でデータセキュリティを保ったままチーム協働ワークフロー・共有データワークスペース・IaCデプロイに対応。AnthropicとAWSの提携強化に伴い、基盤モデルの学習をAWS Trainium／Gravitonプロセッサ上で実施する方針が公表され、Annapurna Labsとシリコンレベルで共同エンジニアリングを推進。AWSを離れずにClaudeを直接統合できる「Claude Platform on AWS」も近日公開予定 |

---

### 2026年5月：Claude for Small Business 正式公開

| 日付 | 内容 |
|------|------|
| 5月14日（JST）/ 5月13日（PT） | **Claude for Small Business 正式公開（Cowork 内の新トグル）** ― 中小企業（SMB）向けに、QuickBooks・PayPal・HubSpot・Canva・DocuSign・Google Workspace・Microsoft 365（Excel/Word/PowerPoint/Outlook）と連携。**15 本の自動化ワークフロー**（経理・営業・マーケ・HR・カスタマーサービス）と **15 スキル**を追加。Human-in-the-loop（実行前承認）方式を採用。詳細は [Claude for Small Business 完全ガイド](/mdTechKnowledge/blog/claude-for-small-business-guide/) を参照 |
| 5月15日（PT）/ 5月16日（JST） | **PwC × Anthropic 拡大パートナーシップ発表** ― PwC が世界数十万名規模のグローバル従業員に **Claude Code + Cowork** を展開予定（米国チームから順次開始）。両社共同で **Center of Excellence** を設立し、**3万名の PwC プロフェッショナルを Claude 認定** する計画。新設の **Office of the CFO** ユニットは銀行・保険・ヘルスケアなど規制業界向けに Claude を業務組込。導入実績として「保険引受 10週→10日」「セキュリティ業務 数時間→数分」「最大 70% のデリバリ改善」が報告された |
| 5月21日（PT）/ 5月22日（JST） | **Claude Compliance API 統合** ― 公式リリースノートで追加。IT・セキュリティチームが Claude を **他アプリケーション同様の対象** として既存セキュリティ／コンプライアンスツールから管理可能に。「Claude を可視化・統制したい」エンタープライズ要件に応える基盤 |
| 5月28日（PT）/ 5月29日（JST） | **Enterprise プランのコネクタアクセス管理拡張** ― 公式リリースノートで追加。**カスタムロールフレームワークが拡張** され、**各カスタムロールで利用可能なコネクタと個別ツールを管理者が制御** できるように。「グループ別ロール設定」の文脈で、コネクタ単位・ツール単位の細粒度ガバナンスが実現。Claude Opus 4.8 リリースと同日付 |

---

### 2026年6月：Cowork 5時間レート制限2倍キャンペーン（期間限定）

| 日付 | 内容 |
|------|------|
| 6月5日（PT）/ 6月6日（JST） | **Cowork 5時間レート制限2倍キャンペーン開始（〜7月5日）** ― Anthropic の Boris Cherny（Claude Code 統括）がソーシャル投稿で告知（正式なニュースルーム記事は未公開）。**Cowork の5時間レート制限ウィンドウのみを2倍**に拡大する約1か月間の期間限定措置で、**週次の利用上限は変更なし**。対象は **Pro / Max / Team**（およびレガシー seat-based Enterprise）で、**無料プラン・従量制（usage-based）Enterprise は対象外**。**→ 延長の発表はなく、予定どおり2026年7月5日で終了**（以降、5時間枠は標準水準に復帰） |
| 6月12日 | **インライン編集（ドラフトのその場編集）** ― Claude が作成したドラフト（レポート・計画書・ブリーフ等）がチャット横に開き、**変更したい箇所をハイライトして指示を入力するだけで、その位置にピンポイントで編集が反映**されるように。チャットで改めて修正内容を説明し直す必要がなくなり、Cowork でのドキュメント反復作業が短縮。※Cowork 専用ではなく**チャットのドラフト（Artifacts）にも共通**の機能 |

> **補足**: Claude のレート制限は Claude Code・Claude.ai チャット・Cowork の各サーフェスで**共有プール**として消費される。本キャンペーンで2倍になるのは **Cowork の5時間ウィンドウのみ**で、Claude Code / Claude.ai 側は通常の上限のまま。週次上限も据え置きのため、Cowork を集中的に使っても週次予算は他サーフェスと合算で消費される点に注意。

**参考**: [The New Stack: Anthropic Claude Cowork promotion（2026/6）](https://thenewstack.io/anthropic-claude-cowork-promotion/) ／ [Mervin Praison: Anthropic Doubles Claude Cowork 5-Hour Limits Through July 2026（2026/6）](https://mer.vin/2026/06/anthropic-doubles-claude-cowork-5-hour-limits-through-july-2026/)

### 2026年6月18日：エンタープライズ向けコネクタ一括認可（EMA／Okta）— Cowork も対象

| 日付 | 内容 |
|------|------|
| 6月18日（PT） | **MCP Enterprise-Managed Authorization（EMA）ベータ提供開始** ― エンタープライズの管理者が IdP（最初の対応は **Okta**、Cross App Access を利用）でコネクタを一度承認すれば、従業員は既存グループ／ロールに応じて**初回ログイン時にゼロタッチでコネクタが自動付与**される（アプリごとの個別 OAuth 同意画面が不要）。この認可は Anthropic の共有 MCP レイヤーに実装されるため、**Claude チャット／Claude Code／Cowork を横断して一貫適用**される。 |

> **Cowork から見た意味**: これまで Cowork でエンタープライズのコネクタ（SaaS）を使うには各ユーザーが個別認可する必要があったが、EMA により**管理者の一括プロビジョニング**で Cowork 上のコネクタ利用が即時に整う。ローンチ時の対応コネクタは Asana / Atlassian / Canva / Figma / Granola / Linear / Supabase の7種（Slack ほか追加中）。なお現時点は **GA ではなくベータ**（Team / Enterprise 向け）である点に注意。技術詳細は [MCP アーキテクチャ詳細](/mdTechKnowledge/blog/mcp-architecture/) の「Enterprise-Managed Authorization（EMA）」節を参照。

**参考**: [Enterprise-Managed Authorization（MCP公式ブログ）](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/) ／ [Anthropic: Enterprise-managed connector authorization](https://claude.com/blog/enterprise-managed-auth) ／ [Okta: Featured identity provider for Claude](https://www.okta.com/en-ca/newsroom/press-releases/okta-becomes-a-featured-identity-provider-powering-secure-ai-agent-connections-for-claude-enterprise/)

### 2026年7月7日：Cowork が Web・iOS・Android へ展開＋「リモートセッション」

| 日付 | 内容 |
|------|------|
| 7月7日（PT） | **Cowork が Web / iOS（iPhone・iPad）/ Android へ展開**（従来はデスクトップアプリ中心）。**Max プランからベータで数週間かけて順次ロールアウト**し、以降のプランへ拡大予定。アクセスは Claude アプリのサイドバー（モバイル）と claude.ai から。 |

この展開の目玉が **「リモートセッション（Remote sessions）」** です。従来 Cowork はローカルPC上でのエージェント実行が前提でしたが、**セッションがクラウド側で継続**するようになりました。

- **PC を閉じても作業が継続**: 「ノートPCを閉じて会議に向かっても、Claude は動き続ける」。デスクで始めたタスクを**スマホから進捗確認**し、**完成物をどのデバイスからでも受け取れる**（クロスデバイス継続）。
- **デバイス不要のスケジュール実行**: 端末がオンラインでなくても、指定時刻のタスクをクラウドで自律実行できる。
- **承認が必要な場面は通知**: 「あなたにしか判断できない呼び出し（承認）に達すると、その問いが**スマホに届く**」。応答後にセッションが再開する。
- **利用上限の2倍を 2026年8月5日まで延長**: Cowork の利用上限を **8/5 まで2倍**に拡大（6月から続く増枠措置の延長）。

> **意味**: リモートセッションにより、Cowork は「**PCの前にいなくても回り続けるクラウド常駐エージェント**」に近づきました。Claude の**自動起動・スケジュール実行**の選択肢としても新軸になります（詳細は [Claude の自動起動・スケジュール実行ガイド](/mdTechKnowledge/blog/claude-auto-start-methods/) を参照）。なお **Microsoft 365 連携の書き込み系ツール**（メール下書き・カレンダー管理・OneDrive/SharePoint ファイル操作等）の拡充も同時期に報じられていますが、対応アクションの詳細は公式ドキュメントでの確認を推奨します。

**参考**: [9to5Mac（2026-07-07）](https://9to5mac.com/2026/07/07/anthropic-expanding-claude-cowork-to-mobile-and-web-details-here/) ／ [Help Net Security（2026-07-08）](https://www.helpnetsecurity.com/2026/07/08/claude-cowork-phone-mobile-web/)

### 2026年7月14日：Claude for Teachers — 米国 K-12 教育者向け無料プログラム

| 日付 | 内容 |
|------|------|
| 7月14日（PT）/ 7月15日（JST） | **Claude for Teachers 発表**。米国の検証済み K-12 教育者を対象に、**Claude Code と Cowork を含むプレミアムアクセスを1年間無料**（〜2027年6月30日）で提供。 |

- **対象**: 発表時点では米国の個人教育者（検証済み K-12 教員）限定。学校・学区向けは8月28日に提供開始（下記）。
- **提供内容**: プレミアム Claude へのフルアクセスに加え、**Teaching Skills ライブラリ**（レッスンプラン作成・学習者別の差別化対応・クラスデータ分析など学習科学ベースの機能）と、**Learning Commons コネクタ**経由でのカリキュラム接続（全50州の学習指導要領・OpenSciEd・Illustrative Mathematics 教材に対応）。
- **Cowork/Claude Code の位置づけ**: 本プログラムには Claude Code と Cowork のアクセスが含まれており、教師は "Claude can carry work forward on its own" という自律実行機能（本記事で扱う Cowork のリモートセッション等）を教材準備・採点補助等に活用できる。

> **意味**: ChatGPT for Teachers・Microsoft Elevate for Educators・Google AI Educator Series と並ぶ、教育市場向けの無料提供競争の一環。Cowork/Claude Code が「業務ツール」から「教育現場のワークフロー」にも広がっている事例。

**【2026-10-31追記】学校・学区向けの無料 Enterprise（2026年8月28日）**

2026年8月28日、Claude for Teachers は**米国の K-12 の学校・学区向けに、無料の Enterprise 版**として提供が始まりました。学校・学区が、教員と職員を1つの K-12 規約のもとでまとめて管理できます。

| 項目 | 内容 |
|------|------|
| 無料期間 | **2027年6月30日までに申し込んだ組織は、1年間無料** |
| 申し込み条件 | 管理者の認証、K-12 規約と学生データのプライバシー契約への同意、メールドメインとシングルサインオンの接続 |
| データの扱い | 学校・学区単位の **K-12 規約とデータ処理契約（DPA）**を提供。公式は「**FERPA に沿った約束**」と説明。**Claude for Teachers のデータはモデルの学習に使われない** |
| 管理機能 | SSO、ロールベースのアクセス制御、ドメインの申請。職員の追加・削除、ポリシー設定、学校ごとの利用状況の確認。学区のドメインで認証済みの教員を管理アカウントへ移す「ドメインキャプチャ」 |
| 利用上限 | 個人の Claude for Teachers アカウントと同じ。超過課金は既定でオフで、管理者が有効にした場合のみ |
| 新スキル | 授業準備のスキルと、理解度を確認するスキル（開始時は数学のみ）。生徒向け教材のアクセシビリティ改善 |

**参考**: [Claude for Teachers, now available for schools and districts（Claude 公式ブログ、2026-08-28）](https://claude.com/blog/claude-for-teachers-now-available-for-schools-and-districts)

**参考**: [Anthropic 公式: Claude for Teachers](https://www.anthropic.com/news/claude-for-teachers) ／ [Chalkbeat（2026-07-14）](https://www.chalkbeat.org/2026/07/14/anthropic-launches-claude-for-teachers-as-ai-companies-battle-for-classrooms/)

### 2026年8月12日：Chrome サイドパネルが「完全な Cowork セッション」に

| 日付 | 内容 |
|------|------|
| 8月12日（PT）/ 8月13日（JST） | **Claude in Chrome のサイドパネルが完全な Cowork セッションに昇格**。ブラウザで始めた会話・タスクが Claude の履歴に保存され、**デスクトップ・Web・モバイルの Claude アプリから同じセッションを再開**できるように。**Max / Team で提供開始、Pro へは数週間かけて展開**。 |

記事最終更新（2026-07-27）以降で最大のアップデートです。ポイントは3つ:

- **セッションの共有**: サイドパネルの会話が独立した「ブラウザ専用チャット」ではなくなり、**desktop / web / mobile と履歴・文脈を共有する Cowork セッション**そのものになった。
- **スキル・コネクタがブラウザでも有効**: アカウントに設定済みの **Skills とコネクタが追加設定なしで Chrome からも動作**する。
- **ブラウザ内の実アクション**: Claude が現在のページを見て、**既存のブラウザログインを使ってリンクのクリック・ページ遷移・テキスト入力・フォーム記入**まで実行できる。

公式の例では「複数のベンダーポータルから請求書情報を収集してスプレッドシートを作成し、**同じセッションをデスクトップで続きから開いて**ローカルファイルを追加・過去予算と比較する」という、ブラウザ↔デスクトップをまたぐワークフローが示されています。

> **意味**: 7月の「リモートセッション」（クラウド常駐化）に続き、**ブラウザが Cowork の第一級の実行面**になりました。「ブラウザ上の操作を伴う定型業務」（ポータル巡回・データ収集・フォーム入力）が Cowork の守備範囲に正式に入ったことになります。

**参考**: [Anthropic 公式ブログ: Claude Cowork comes to the Chrome side panel](https://claude.com/blog/cowork-chrome-side-panel) ／ [9to5Mac（2026-08-12）](https://9to5mac.com/2026/08/12/claude-cowork-chrome/) ／ [Engadget](https://www.engadget.com/2235919/claude-cowork-can-now-run-in-a-chrome-sidebar/)

---

### 2026年8月26日：Cowork Built-in Browser — デスクトップアプリ内蔵ブラウザ

| 日付 | 内容 |
|------|------|
| 8月26日（PT）/ 8月27日（JST） | **Cowork デスクトップアプリにビルトインブラウザを追加**。サイドパネルで Claude 専用の独立したブラウザを開き、Claude 自身がウェブサイトを**ナビゲート・読み込み・クリック・入力**できる。ユーザーは並行して別作業を継続可能。**Pro / Max / Team は今週中に段階展開、Enterprise は即日利用可（管理者が組織設定から有効化）**。 |

8月12日の「Chrome サイドパネルの完全 Cowork セッション化」がブラウザ拡張機能側の統合だったのに対し、本機能は**デスクトップアプリ内に Claude 専用ブラウザを組み込む**別アプローチです。ポイントは分離設計:

- **ユーザーのブラウザとは完全分離**: Claude のビルトインブラウザは独立しており、ユーザーの**タブ・ブックマーク・パスワードを一切参照しない**。Chrome / Edge / Firefox からサイトごとにログイン情報を持ち込むかはユーザーが選択する。
- **機微サイトは既定で除外**: 銀行・メール・シングルサインオン（SSO）サイトは**既定で除外**され、含めるかどうかはユーザーが個別に選択する。

> **意味**: Chrome サイドパネル版（拡張機能・ユーザーの既存ブラウザ内で動作）と、今回のビルトインブラウザ（デスクトップアプリ内・Claude専用の隔離環境）で、**用途に応じて2つのブラウザ操作手段**が揃ったことになります。機密性の高い操作はビルトインブラウザの分離環境、既存のログイン状態を使い回したい操作は Chrome サイドパネルという使い分けが可能です。

**参考**: [Anthropic 公式ブログ: Cowork Built-in Browser](https://claude.com/blog/cowork-built-in-browser) ／ [The New Stack（2026-08-26）](https://thenewstack.io/claude-built-in-browser-cowork/)

---

## 【2026-09追記】Smart Reports — チームの利用状況を自動分析（Enterprise beta）

Cowork に **Smart Reports**（Enterprise向けベータ）が追加されました。**チームがClaudeをどう使っているか・実行された作業・コスト・セッションが遭遇した摩擦点・パッケージ化する価値のある反復パターン**を自動分析するレポート機能です。

| 分析項目 | 内容 |
|:---|:---|
| ワークストリーム分析 | 最も使用されたタスク領域を可視化 |
| 成果物の種類 | 分析・ドキュメント・コンテンツドラフト・コード等で分類 |
| 効率性の問題 | 実行可能な成果を生まなかったセッションを検出 |
| 再利用可能なスキル候補 | チーム全体で共有できるパターンを提案 |
| コスト分析 | 出力タイプ別の平均支出を算出 |

- **対象**: Claude Enterpriseプランのベータ機能（CMEK・HIPAA設定・Access Transparencyを使用している組織では利用不可）
- **利用上限**: 組織あたり**月10レポートまで無料**（カレンダー月初にリセット、ベータ期間中の制限）

Built-in Browser（機能面の拡張）とSmart Reports（利用状況の可視化）は独立した機能で、組織がCoworkの導入効果を測る手段が増えた形です。

出典: [Get started with smart reports（公式サポート記事）](https://support.claude.com/en/articles/16893491-get-started-with-smart-reports)

---

## Claude for Small Business（SMB 向け新トグル）

### 概要

2026年5月13日（PT）／14日（JST）、Anthropic は **Claude for Small Business** を Claude Cowork 内の新トグルとして正式公開した。中小企業（SMB）が日常利用する 7 種の業務 SaaS と Microsoft 365 を直接連携対象とし、Cowork 上の単一インターフェースから 15 ワークフロー・15 スキルを実行できる。米 GDP の 44% を占めながら AI 導入が遅れていた SMB セグメントを開拓する初の専用パッケージ。

### 対応コネクタ

| カテゴリ | サービス |
|---|---|
| 会計・決済 | QuickBooks / PayPal |
| CRM・マーケティング | HubSpot |
| デザイン | Canva |
| 電子署名 | DocuSign |
| 生産性 | Google Workspace |
| Microsoft 365 | Excel / Word / PowerPoint / Outlook |

### 15 本の自動化ワークフロー（領域別）

| 領域 | 主なワークフロー例 |
|---|---|
| 経理（Finance） | 月次決算、請求書追跡（invoice chasing）、給与プランニング |
| 営業（Sales） | リード対応、見込み顧客フォロー、提案書作成 |
| マーケティング | キャンペーン管理、SNS 投稿、コンテンツ制作 |
| HR | 採用書類処理、オンボーディング、給与関連通知 |
| カスタマーサービス | 問い合わせ対応、FAQ 更新、レビュー分析 |

### 15 スキル（再利用可能な業務スキル）

請求書追跡・月次決算・給与プランニング・キャンペーン管理など、SMB の頻出ボトルネックに対応する再利用可能なスキル群として 15 種を初期提供。Cowork のスキルマーケットプレイスから追加・カスタマイズできる。

### Trust & Security

- **権限の継承**: ユーザーの既存権限は変更されず、Claude もそのユーザーが見られる範囲のデータにしかアクセスできない
- **学習除外**: Team / Enterprise プランではユーザーデータをモデル学習に使用しない
- **Human-in-the-loop**: 全てのタスクはユーザーが起動・承認した上で実行される

### 関連プログラム

| プログラム | 内容 |
|---|---|
| AI Fluency for Small Business | PayPal と共同提供する無料コース |
| Claude SMB Tour | 2026年5月14日から米国10都市（Chicago / Tulsa / Dallas 他）で半日ワークショップ |
| Solopreneurship Accelerator Program | Workday Foundation・LISC と共同 |
| CDFI 提携 | Community Development Financial Institutions と連携し SMB 向け資金調達アクセスを拡大 |

### Cowork との関係

Claude for Small Business は新規アプリではなく、**Cowork 内のトグル切替**で SMB 向けプリセットに切り替える構造になっている。Cowork の既存機能（マルチエージェント並列・Routines・Live Artifacts・Computer Use）はそのまま利用でき、SMB 向けには 15 ワークフローと 15 スキルが初期表示される。これにより、規模拡大時にエンタープライズ向け機能（RBAC・Analytics API 等）への移行もシームレスに行える。

### 参考

- [Anthropic: Claude for Small Business](https://www.anthropic.com/news/claude-for-small-business)
- [TechCrunch: Anthropic courts a new kind of customer — small business owners（2026/5/13）](https://techcrunch.com/2026/05/13/anthropic-courts-a-new-kind-of-customer-small-business-owners/)
- [Axios: Anthropic Claude small business SMB（2026/5/13）](https://www.axios.com/2026/05/13/anthropic-claude-small-business-smb)
- [Claude for Small Business 完全ガイド](/mdTechKnowledge/blog/claude-for-small-business-guide/)

---

## PwC × Anthropic 拡大パートナーシップ（2026年5月15日 PT／16日 JST）

### 概要

2026年5月15日（PT）、Anthropic と PwC は既存パートナーシップの大幅拡大を発表した。PwC のグローバル従業員（数十万名規模）に対し **Claude Code + Claude Cowork** を順次展開し、専門サービス・コンサルティング業界での AI 駆動デリバリの標準化を進める。

### 主要数値

| 項目 | 内容 |
|---|---|
| 展開対象 | PwC 世界数十万名規模（米国チームから先行展開） |
| Claude 認定計画 | **3万名**の PwC プロフェッショナルを認定予定 |
| 共同組織 | Center of Excellence を設立 |
| 新設ユニット | **Office of the CFO**（規制業界の CFO 部門向け） |

### 戦略フォーカス領域

1. **Agentic technology development** — エージェント技術の研究開発
2. **AI-native deal execution** — 案件遂行プロセスの AI ネイティブ化
3. **Enterprise function transformation** — 企業内機能（CFO・HR・調達等）の変革

### Office of the CFO

PwC は Claude を中核に据えた新規ビジネスユニット **Office of the CFO** を発足。初期フォーカスは **銀行・保険・ヘルスケア**などの規制業界。CFO 領域の財務・コンプライアンス・ガバナンス業務を Claude による自動化で再構築する。

### 導入実績（パートナーシップ発表時点）

| 領域 | 改善幅 |
|---|---|
| 保険引受（Insurance underwriting） | 10週 → **10日** |
| セキュリティ業務 | 数時間 → **数分** |
| デリバリ全般（プロスポーツ／メインフレーム近代化／HR 変革／サイバーセキュリティ運用） | 最大 **70%** 改善 |
| Advocate Health（PwC クライアント、従業員 16.7万人） | 全社規模での Claude 展開を構築中 |

### Claude Cowork との関係

PwC 内では Claude Cowork の **マルチエージェント並列・Routines・Computer Use** を活用し、業務プロセス（経理・監査・コンサル成果物作成等）の Human-in-the-loop 自動化を本格運用する。コンサル業界での Cowork 大規模採用事例として、エンタープライズ向け Cowork のリファレンスケースに位置付けられる。

### 参考

- [Anthropic: PwC expanded partnership](https://www.anthropic.com/news/pwc-expanded-partnership)
- [SiliconAngle: PwC expands Anthropic alliance, will train 30000 staff（2026/5/14）](https://siliconangle.com/2026/05/14/pwc-expands-anthropic-alliance-will-train-30000-staff-claude/)

---

## KPMG Digital Gateway Powered by Claude（2026年5月19日 PT／20日 JST）

### 概要

2026年5月19日（PT）、Anthropic と KPMG はグローバル戦略アライアンスを発表。KPMG の中核業務プラットフォーム **Digital Gateway（Microsoft Azure 基盤）**に **Claude Cowork + Managed Agents** を組み込み、**全世界 276,000 人超**の従業員が Claude を業務で利用できる体制となる。Big Four 初の大規模 Claude 全社展開。

### 主要数値

| 項目 | 内容 |
|---|---|
| 展開対象 | KPMG グローバル従業員 **276,000+ 人** |
| 地理的範囲 | **138 か国・地域** |
| 統合製品 | Claude Cowork / Managed Agents / Claude Code（PE 案件の KPMG Blaze） |
| 先行運用 | KPMG 米国で 2年間の AI・Data Labs 展開実績 |
| プラットフォーム | KPMG Digital Gateway（Microsoft Azure 基盤） |

### 戦略フォーカス領域

1. **Tax / Legal クライアント業務** — 初期フォーカス。Cowork + Managed Agents による業務 AI 統合
2. **Private Equity** — KPMG は Anthropic の Preferred Partner 指定。PE ポートフォリオ企業の老朽 IT 近代化を加速（Claude Code 活用の KPMG Blaze）
3. **サイバーセキュリティ** — 脆弱性検出・修復ワークフロー

### 改善事例

| 領域 | 改善幅 |
|---|---|
| 税務規制 AI エージェント（Cowork + Managed Agents） | **週単位 → 分単位** |
| ツール／チャット切替の削減 | プラットフォーム集約で workflow 統合 |
| PE ポートフォリオ近代化 | レガシー IT 刷新の加速 |

PwC（5/15）に続く Big Four 大規模採用例。両社の事例は**コンサル業界における Claude 標準化**の急速な進展を示している。

### 参考

- [Anthropic: Anthropic × KPMG global alliance](https://www.anthropic.com/news/anthropic-kpmg)
- [KPMG: Press release — KPMG-Anthropic Global Alliance](https://kpmg.com/us/en/media/news/kpmg-anthropic-global-alliance.html)
- [CPA Practice Advisor: KPMG partners with Anthropic for Digital Gateway Powered by Claude](https://www.cpapracticeadvisor.com/2026/05/20/kpmg-partners-with-anthropic-for-digital-gateway-powered-by-claude/183743/)

---

## Claude for Legal — 業界特化 MCP コネクタと Practice-area プラグイン（2026年5月12日 PT／13日 JST）

### 概要

2026年5月12日（PT）、Anthropic は **法律業界向けの業界特化型大型リリース**として **20+ の MCP コネクタ**と **12 の practice-area プラグイン**を Apache 2.0 ライセンスで OSS 公開した。Claude Cowork から法律実務の主要 SaaS 群と一気通貫接続し、契約・ディスカバリ・リサーチ・案件管理を AI 駆動で実行可能となる。Anthropic 初の業界特化型大型リリース。

### MCP コネクタ群（20+ 本、領域別）

| 領域 | 主要コネクタ |
|---|---|
| **契約管理** | Ironclad / DocuSign / iManage |
| **ディスカバリ** | Relativity / Everlaw |
| **法的リサーチ** | Westlaw / Practical Law / Midpage |
| **案件管理** | Harvey 等 |
| **法律 LLM 等** | LexisNexis 他 |

### Practice-area プラグイン（12 本）

| プラグイン例 | 対象領域 |
|---|---|
| Commercial | 商事法務 |
| Employment | 労働法 |
| Privacy | プライバシー法 |
| Corporate | 企業法務 |
| Regulatory | 規制対応 |
| Litigation | 訴訟支援 |
| その他 | 学生向け教材含む計 12 領域 |

### Cowork での運用イメージ

法務専門家は Cowork 上で **「Westlaw でリサーチ → Relativity でディスカバリ抽出 → iManage で関連契約参照 → DocuSign で署名フロー起票」**といった一連の作業を、コンテキスト連動した会話のなかで完結可能となる。

### 採用事例

- **Freshfields**（英国系国際法律事務所）が**数千ユーザー規模**で展開済
- 法曹は Claude Cowork で最多職種となっている（Anthropic 集計）

### 参考

- [Anthropic Blog: Claude for the Legal Industry](https://claude.com/blog/claude-for-the-legal-industry)
- [LawNext: Anthropic Goes All-In on Legal—Releasing More Than 20 Connectors and 12 Practice-Area Plugins](https://www.lawnext.com/2026/05/anthropic-goes-all-in-on-legal-releasing-more-than-20-connectors-and-12-practice-area-plugins-for-claude.html)
- [TechCrunch: The AI legal services industry is heating up — Anthropic is getting in on the action](https://techcrunch.com/2026/05/12/the-ai-legal-services-industry-is-heating-up-anthropic-is-getting-in-on-the-action/)

---

## Finance Agents — 金融サービス向け 10 エージェントテンプレート（2026年5月）

### 概要

法律業界（Claude for Legal）と並行し、Anthropic は**金融サービス向け 10 エージェントテンプレート**を Cowork で提供開始。投資銀行・PE・資産運用・保険・規制当局対応など、金融特化のワークフローをすぐに利用できるテンプレート群となっている。

### 代表的テンプレート

| テンプレート | 用途 |
|---|---|
| **ピッチブック作成** | M&A・IPO アドバイザリ向け資料生成 |
| **KYC スクリーニング** | 顧客審査・制裁リスト照合の自動化 |
| **月次締め処理** | 経理クローズフローの AI 補助 |
| その他 7 本 | デューデリ／決算分析／規制レポート／コンプライアンス監査等 |

### 位置付け

Claude for Legal と組み合わせて、**専門サービス（コンサル／法律／金融）における業界特化 Claude 展開**の3本柱を構成する。Cowork の汎用エージェントとの違いは、**業界知識・データソース連携・成果物テンプレートが事前定義**されている点。

### 参考

- [Anthropic: Finance Agents](https://www.anthropic.com/news/finance-agents)

---

## 参考：Claude.ai 全体の関連アップデート

| 日付 | 内容 |
|------|------|
| 2月12日 | セルフサービスエンタープライズプラン提供開始 |
| 2月17日 | Claude Sonnet 4.6 リリース（100万トークンコンテキストウィンドウ ベータ） |
| 3月2日 | 無料ユーザー向けメモリ機能開放 |
| 3月11日 | Excel/PowerPoint連携強化（両アプリ間での完全なコンテキスト共有） |
| 3月12日 | カスタムチャート・ビジュアライゼーションをチャット内にインライン表示 |
| 3月25日 | モバイルアプリでインタラクティブアプリ（チャート・図表）利用可能に |
| 4月16日 | **Claude Opus 4.7 GA** ― CoworkのバックエンドモデルもOpus 4.7利用可能に |
| 4月17日 | **Claude Design** リサーチプレビュー公開（プロトタイプ・スライド・ワンページャーのビジュアル生成） |
| 4月18日 | **Project Glasswing** 発表（Claude Mythos Previewによるセキュリティ強化イニシアチブ） |
| 4月19日 | **Claude Haiku 3 廃止** ― CoworkでHaiku 3を利用していた場合は後継モデル（Haiku 4.5など）への移行が必要 |

---

## 【2026-08追記】Claude Tag が新体験へ完全移行（2026年8月3日）

2026年8月3日、**Claude in Slack（Claude Tag）が新体験へ完全移行**しました。従来の「メンションに応答するだけのbot」的な使い方から、**チャンネルに常駐してコンテキストを蓄積するエージェント**へと性質が変わっています。

| 機能 | 内容 |
|---|---|
| **チャンネルメモリ** | 過去のやり取りをチャンネル単位で記憶し、以降の応答に活用 |
| **スタンディングインストラクション（routines）** | スケジュールやトリガーに基づき**定期実行**する指示を設定可能 |
| **Ambient mode** | **`@`メンションなしでも会話に参加するか自律的に判断**する動作モード |
| **全チャンネルコンテキスト利用** | チャンネル全体の文脈を踏まえた応答が可能に |

これは本記事で扱ってきたCoworkの「リモートセッション」「クロスデバイス継続」といった**PC外での自律実行**の流れと軌を一にする変更です。Slack上のClaude Tagも、単発の質問応答ツールから、**継続的にコンテキストを保持し能動的に動くエージェント**へと位置づけが変化しています。

出典: [What is Claude Tag（公式サポート）](https://support.claude.com/en/articles/15594475-what-is-claude-tag)

## 【2026-09-24追記】Claude Tag がチャンネルでの「個人コネクタ」に対応

**2026年9月24日**、Claude Tag（Claude in Slack）が、チャンネル内のリクエストで**ユーザー個人のコネクタ**にアクセスできるようになりました。これまでは**管理者が設定した共有ツール**に限られていましたが、チームメンバーが自分自身の個人カレンダー・Google Driveのドキュメント・個人のCRMアカウントといった、**各自が連携済みのデータソース**をチャンネルの会話の中で直接使えるようになります。

### 共有コネクタと個人コネクタの違い

| 種別 | 内容 |
|---|---|
| **管理者設定の共有コネクタ** | 無人のスケジュール実行タスクやチャンネル全体の操作向け |
| **個人コネクタ** | 個人レベルの連携で、**ユーザー本人が制御**し続ける。利用ログは**チャンネルのサービスアカウントのログではなく、各ユーザー自身のアカウントのログ**に記録される |

### 投稿前の確認 — レビューモードとオートモード

- **レビューモード**: Claudeの応答がチャンネルに投稿される**前に、ユーザー自身が内容を確認**できる。機密性の高い内容が含まれていないかを検証できる
- **オートモード**: Claudeが**自動的に応答を投稿**する。ただし、センシティブと判定した内容が含まれる場合は投稿前の確認を求める

### Enterpriseの管理ガバナンス

Enterpriseプランでは、**管理者が全員に対してレビューを必須にできる**ようになります。個人コネクタの利用について、組織側でより厳格なガバナンスを敷けるようにする仕組みです。

### 展開状況

**Teamプランでロールアウト中**で、**Enterpriseは追って対応**予定です。

出典: [Claude Tag now supports personal connectors in channels — Claude Blog](https://claude.com/blog/claude-tag-now-supports-personal-connectors-in-channels)（2026-09-24）

---

## 【2026-09-16追記】Cowork と Chat が1つの Claude に統合

2026年9月16日、AnthropicはClaude CoworkとClaude Chat（通常のチャット体験）を**1つのClaudeに統合**すると発表しました。「タスクをどこに向かわせるか選ばなくていい。Claudeがより多くの作業を引き受ける」というのが統合の狙いです。

### 何が変わるか

従来、Anthropicは「大きな作業向けの別の場所」としてCoworkを、「ビジュアル作業向け」としてDesignを、それぞれ**独立した行き先**として構築してきました。しかし、どのツールにタスクを持ち込むべきか利用者が毎回判断する必要があり、一方で作った成果物がもう一方に引き継がれない、という摩擦がありました。今回の統合で、**CoworkとDesignにあった機能が、どの会話からでも、既存のコンテキスト・スキル・コネクタを伴って使えるように**なりました。

### Claude Docs / Claude Slides（新機能）・Claude Design（会話内対応）

| 機能 | 内容 |
|---|---|
| **Claude Docs**（新規） | 会話の中でドキュメントを依頼すると、Claudeと**共同でその場で書き上げる** |
| **Claude Slides**（新規） | 会話の中でプレゼンテーションを依頼すると、Claudeが**スライドを起こす** |
| **Claude Design**（会話内対応） | 従来Design単体で提供していたビジュアル作成機能が、**通常の会話の中でも動作**するように（Design単体の利用は従来どおり継続） |

Docs・Slides・Design（会話内）で作った成果物は、いずれも**1つの共有リンク**として保存され、スマートフォンからも開けます。要素を選択して移動したり、Claudeに変更内容を伝えて修正させたりできます。Slidesは**Claudeから直接プレゼンできるほか、PowerPoint/PDFとしてダウンロード**も可能です。

> **ベータ提供**: Docs・Slides・会話内Designの3つはいずれも**有料プランでベータ提供**。Enterprise管理者は有効化のタイミングを選択できます。

### ロールアウト計画

| 対象 | 時期 |
|---|---|
| Pro / Max（web・desktop・mobile） | 2026年9月16日から**数週間かけて**ロールアウト。既存/新規ユーザーとも自動適用で、有効化操作は不要 |
| Team / Free | **近日中に追従予定**（時期未確定） |
| Enterprise | 組織への変更が生じる**30日以上前に事前通知** |

既存のCowork利用者は「チャット・プロジェクト・成果物・コネクタ・スキルはすべて元の場所のまま」引き継がれ、チャット中心の利用者は特に何もする必要がないとされています。デフォルトでは**Claudeはアクションを取る前に確認を挟む**挙動が維持され、「重要な判断が必要な時だけ確認する」設定に切り替えることも可能です。

> **注**: 本発表のブログ記事ではメモリ機能の変更（リアルタイム更新化等）やSmart Reports・アドバイザープラグインへの言及はなく、一次ソースで確認できた範囲は上記の統合内容とロールアウト計画のみです。

出典: [Claude Cowork and chat are now one Claude（公式ブログ、2026-09-16）](https://claude.com/blog/cowork-is-now-claude)

## 【2026-10-09追記】Claude for Google Workspace（10/6 公開ベータ）と Claude Desktop の Cowork 関連更新（9/29〜10/8）

### Claude for Google Workspace — Docs・Sheets・Slides にサイドバーで常駐（2026年10月6日）

2026年10月6日（PT）、Google の **Docs・Sheets・Slides** の中で Claude を使える **Claude for Google Workspace** が公開ベータで始まりました。Microsoft 365 向けの [Excel・PowerPoint アドイン](/mdTechKnowledge/blog/claude-excel-powerpoint-addin/) の Google 版にあたります。構成は2つです。

1. **サイドバーのアドオン**: ファイルを開いたまま、横で Claude と対話しながら編集する
2. **Google Docs / Sheets / Slides のコネクタ**: Claude のチャットから、ファイルを作成・編集する（9月29日の Desktop v2.16120.0 で、新規チャットの Output ピッカーから Google Docs・Sheets・Slides を作れるようになった流れとつながる）

サイドバーでできること（公式の例）:

- **Docs**: 文章の修正・見出しの整形をその場で。大きな変更は提案カードで承認
- **Sheets**: 数式の作成・デバッグ、ピボットテーブルとネイティブグラフ、新規タブ。結合やデータクレンジングは Python 経由
- **Slides**: デッキのレイアウトとテーマに沿ったスライド作成、要素の重なりや読みやすさの指摘

- **対象プラン**: 公式ブログは「全有料プラン」、ヘルプセンターは **Pro・Max・Team・Enterprise**。Marketplace アプリをインストールできる Google アカウントが必要
- **対応ブラウザ**: **Chrome・Edge・Safari**。**Firefox は非対応**（サイドバーは開くが操作が完了しない）
- **導入**: Google Workspace Marketplace からインストールし、ファイル内の **Extensions > Claude > Open Claude** から起動。管理者は Google Admin コンソールからドメインまたは特定グループに配布できる。組織が Marketplace アプリを禁止している場合は、管理者が Claude を許可リストに入れるか管理者インストールを行う
- **Team / Enterprise**: コネクタは、まず**オーナーまたはプライマリオーナーが有効化**する必要がある
- **権限とデータ**: Claude のアクセスは**既存の Google 共有権限と同じ**。送信した内容はモデルの学習に使われず、30日以内に削除（組織の保持設定を除く）。チャット履歴はファイルごとにブラウザ内に保存。Enterprise の統制（Compliance API・CMEK・OpenTelemetry）が適用される。編集は**バージョン履歴に自分の名前で残り、元に戻せる**
- **制限（ヘルプセンター）**: 操作できるのは**開いているファイルだけ**（既定では Drive・Gmail・カレンダーに触れない）、1操作あたり**最大6分**、Connected Sheets（BigQuery）は読めない、トリガーは作れない、Web 画像の挿入は毎回承認が必要。Web 検索は既定オフで、会話ごとに有効化できる

> **Cowork との関係**: Cowork が「デスクトップでローカルファイルを扱うエージェント」なのに対し、これは「Google のドキュメントの中に Claude が入る」形です。社内ドキュメントが Google Workspace 中心の組織では、Cowork と併用する入口が増えたことになります。

出典: [Claude now works in Google Docs, Sheets, and Slides（Claude 公式、2026-10-06）](https://claude.com/resources/articles/claude-now-works-in-google-docs-sheets-and-slides) / [Use Claude in Google Docs, Sheets, and Slides（ヘルプセンター）](https://support.claude.com/en/articles/16951679-use-claude-in-google-docs-sheets-and-slides)

### Claude Desktop の更新（9月29日〜10月8日）— Cowork に関わる変更

公式の Desktop チェンジログから、Cowork（とそれに隣接する Code タブ）に関わる主な変更を整理します。

| バージョン（日付） | 主な変更 |
|:---|:---|
| **v2.16120.0（9/29）** | 新規チャットの Output ピッカーから、Google Drive 接続時に Google Docs・Sheets・Slides を作成可能に。**組織のツールポリシーで「Restrict to Ask」の接続ツールは、「Skip all approvals」モードでも承認を求める**（新規タスクのみ）。ファイルペインで**動画出力のインライン再生**。Max effort は現在のセッションのみに適用（新規セッションは Max で始まらない）。worktree のクリーンアップはセッションのアーカイブまで保持 |
| **v2.19675.0（10/1）** | **macOS 13 以前の computer use を廃止**（スクリーンショットが取れないため。macOS 14 以降が必須。設定画面には理由を表示）。**Claude が作成するスケジュールタスクは、組織が許す場合「Automatically approve」が既定に**（ツールを確認なしで使い、危険と判断したときだけ一時停止）。Code タブの Files ペインで**行コメント**（+ をクリック、またはテキスト選択から Add comment。次のメッセージと一緒に送信）。社内ネットワークのプロキシ（1語のホスト名、PAC ファイル取得失敗）での通信失敗を修正 |
| **v2.19675.1（10/5）** | 3P 向け: プロジェクトに**後から追加したフォルダ**への Chat の読み取り専用アクセスを追加。`.zip` / `.skill` でアップロードしたスキルが `SKILL.md` しか保持されない問題を修正。他の文字体系・句読点を含むスキル名が Cowork / Code セッションで見つからない問題を修正 |
| **v2.26454.0（10/6）** | **macOS の computer use が `~/.vimrc` や `~/.aws` など、ホームフォルダの隠しファイル・フォルダを編集・保存しない**ように変更。スケジュールタスクをクラウドへ移した際にローカルに別の一時停止タスクが残り、有効化すると二重実行になり得る問題を修正。Keynote の「新規スライド」など文書メニュー操作が、アプリがバックグラウンドのとき使えない問題を修正 |
| **v2.31226.0（10/8）** | Cowork: macOS の computer use の安定化（応答しないアプリへの入力、無効と誤報されるメニュー等）。組織の承認ポリシーが「ask」のツールをスケジュールタスクが飛ばしていた問題を修正（承認プロンプトを表示して待つ）。スケジュールタスクの**サンドボックスが起動できなかった場合の通知**を修正。3P 向け: **Unified Claude（チャットと Cowork を1つにした体験）を有効化する `desktopHome` 設定を追加。未設定の組織は 11月10日に全組織で Unified Claude がオンになる**まで従来の分離体験を維持 |

> **運用上の注意**: スケジュールタスクの既定が「Automatically approve」になる変更（10/1）は、**無人実行で確認なしに使えるツールが増える**ことを意味します。組織で承認を厳格に運用している場合は、管理者設定でこの既定が許されているかを確認してください。

出典: [Claude Desktop チェンジログ（公式）](https://claude.com/docs/cowork/changelog)

---

## 【2026-10-17追記】Dashboards・Motion の追加と Desktop の更新（10/9〜10/15）

### Docs・Slides・Design のベータ終了と、Dashboards・Motion（10月8日 PT）

Cowork と同じ「one Claude」の中で使うアーティファクトに動きがありました（公式の案内ページ「Claude Dashboards and Motion」より）。

- **Docs・Slides・Design** はベータを終了し、**Free を含む全プランで利用可能**になりました。Docs・Slides・Design は 10月15日にデフォルトで有効化されます（管理者はそれ以前でも有効化可能）
- **Claude Dashboards**（有料プランのベータ）: データウェアハウス（Redshift・BigQuery・ClickHouse・Databricks・Snowflake）や Salesforce などのコネクタにつなぎ、平易な質問からダッシュボードを作ります
- **Claude Motion**（Team / Enterprise のベータ）: プロンプトから短いアニメーション解説を作り、MP4 で出力します。動画生成モデルは使わず、コードで動かすアニメーションです
- Dashboards と Motion は**デフォルトで無効**で、管理者が「Organization settings > Artifacts」で有効にします

詳しくは [Claude Design 解説](/mdTechKnowledge/blog/claude-design-overview/) と [Claude Docs & Slides 解説](/mdTechKnowledge/blog/claude-docs-slides-guide/) にまとめています。Google Workspace 側の動きは、直前の「【2026-10-09追記】」の章を参照してください。

### Claude Desktop の更新（10月9日〜10月15日）— Cowork に関わる変更

- **v2.31226.1（10/9）**: Cowork に利用者向けの変更なし（同梱 Claude Code 2.1.295）
- **v2.37337.1（10/13）**: 「ワークスペースのディスクが一杯」のメッセージを、整理すれば作業を続けられる量が空くよう改善。オフラインやネットワーク制限下でアーティファクトのチャート・表・ダイアグラムが空白のままになる問題を、ライブラリをアプリに同梱して修正。管理者がローカル VM を無効にしている PC で、Cowork タスクがクラウドではなくその PC で起動しようとする問題を修正。送信できなかったメッセージが送信済みに見える問題、スケジュールタスクが初回実行後に編集できない問題、新規タスクの最初のメッセージがアプリ再読み込みで失われる問題も修正（同梱 2.1.295）
- **v2.42304.0（10/15）**: macOS の computer use が、Homebrew のフォルダやシェルの起動ファイルなど、隠し・保護されたフォルダにファイルを保存しない、また隠し・保護された名前を文書に付けないよう変更。HIPAA 制限下の組織では、設定の Import でサードパーティアプリのローカル MCP サーバーを提示しないよう変更。バックグラウンドアプリのビジーなページに文字が二重に入力される問題、Windows でワークスペースが接続タイムアウトで起動しないことがある問題なども修正（同梱 Claude Code 2.1.299）

出典: [Claude Desktop チェンジログ（公式）](https://claude.com/docs/cowork/changelog) ／ [Claude Dashboards and Motion — Claude](https://claude.com/resources/articles/dashboards-and-motion)

---

## 【2026-10-30追記】Enterprise で Chat と Cowork の統合が一般提供（10/23）・Efficient mode

Anthropic は **2026年10月23日**、Chat と Cowork が1つになった「統合された Claude」を **Claude Enterprise で一般提供**にしたと発表しました（Pro/Max では9月に先行）。

- **統合の中身**: Chat と Cowork は Web・デスクトップ・モバイルで「1つの Claude」になります。簡単な質問にはすぐチャットで答え、コードやファイルが必要な作業は Anthropic が管理するクラウド環境で動きます。クラウドセッションは分離された仮想マシンで動き、Claude Enterprise ではネットワーク外向き通信が既定でオフ、コネクタの認証情報はサンドボックスの外に置かれます。
- **ロール単位のアクセス制御**: 管理者が役割（ロール）ごとにアクセスを付与します。サポート記事では、既存の組織では**既定でオフ**、**2026年11月16日に既定でオン**になるとされています。User・Admin・Owner・Primary Owner のロールは有効化で使えるようになり、カスタムロールは「Chat and Cowork unified」を含む場合のみ使えます。
- **Efficient mode**: 統合された Claude を **Sonnet と Haiku のモデルに限定**する設定です。オンにすると新しいセッションは Claude Sonnet 5.5 の低 effort で始まります（既定モデルは今後、より安いモデルが出れば変わり得ると説明）。Owner が組織全体、またはカスタムロール単位で有効にできます。
- **支出の管理**: 支出上限は組織・グループ・メンバーの各レベルで設定でき、グループには共有の月間予算（pooled group budget）を持たせられます。公式は、Opus 5.5 が代表的な負荷で Opus 5 より約40%、Sonnet 5.5 が多くの作業で Sonnet 5 より最大約30%安く動くと説明しています。
- **対象外**: **Zero Data Retention、HIPAA 対応構成、顧客管理の暗号鍵（CMEK）を使う組織は、現在の構成のまま**です。

**関連する別製品**: 10月21日に研究プレビューが始まった **Claude Duet**（プロアクティブに動く別アプリ）は、Cowork とは別系統です（[使い分けの記事](/blog/claude-access-methods-overview/)、詳細は [Claude Duet 完全ガイド](/mdTechKnowledge/blog/claude-duet-guide/) を参照）。**Claude Tag API**（Claude Enterprise 向けベータ、ベータヘッダー `experimental-claude-tag-2026-10-21`）は管理者が Claude Tag の設定をプログラムから扱うための API で、詳細は [Messages API 新機能まとめ](/blog/anthropic-messages-api-new-features-2026/) の第26章にあります。

出典: [Claude Cowork and chat come together for Enterprise（claude.com、2026-10-23）](https://claude.com/resources/articles/unified-claude-enterprise) ／ [Set up and manage the new unified Claude experience for your Enterprise organization（サポート）](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization)

---

## 【2026-11-03追記】Claude Desktop 3P: Unified Claude が 11月10日から既定オン（Cowork を無効にしていても）

Claude Desktop 3P（サードパーティ基盤向けのデスクトップ配備）の管理者向け公式ドキュメント「Unified Claude in Claude Desktop on 3P」に、**既定値が変わる日付**が明記されています。

- **位置づけ**: Unified Claude は Chat と Cowork を1つの体験にまとめるもので、Desktop 3P ではベータです。Code は別のまま残ります。Cowork と同じ機能（bash 実行・サブエージェント・スケジュールタスクなど）を含み、**Chat 体験はなくなります**。
- **日程**: **2026年11月10日までは任意（オプトイン）**。**11月10日 12:00 PM（太平洋時間）以降に起動した現行バージョンの Claude Desktop** は、未設定の `desktopHome` を `standard`（Unified Claude をオンにする値）として読み、**既定でオン**になります。新規の Enterprise Admin Console 組織は最初からオンです。
- **注意すべき点**: この既定は、`chatTabEnabled`・`chatAdvancedFileAnalysisEnabled`・`coworkTabEnabled` が `false` でも適用されます。**Cowork を無効にしていた環境でも Cowork がオンになります**。`desktopHome` を設定した場合（`standard` でも `off` でも）や既定オンの間は、これら3つの設定は無視されます。
- **有効化の方法**: Enterprise Admin Console は Capabilities の「Opt into the new Chat and Cowork unified view」。MDM / ブートストラップ配備は `desktopHome` キーを `standard` にします。認識できない値は `off` として読まれます。11月10日までは、キーを削除すると Unified Claude はオフになります。
- **セッション保持期間**: `chatSessionRetentionDays` を使っている場合は、**11月10日より前に** `coworkSessionRetentionDays` も設定します（新しい会話は Cowork セッションとして扱われ、Cowork 側の保持期間に従うため）。
- **VM を起動できない端末**: Cowork の VM を起動できない端末では、非 VM の機能で動作し、ホーム画面から送ったメッセージは Chat の会話として始まります。
- **機能を絞る方法**: 引き続き `disabledBuiltinTools`、`builtinToolPolicy`、`allowedWorkspaceFolders`、`scheduledTasksEnabled` などで制限できます（例: シェル実行を止めるなら `disabledBuiltinTools` に `"Bash"`）。`isClaudeCodeForDesktopEnabled`（Code の制御）は従来どおり有効です。

**前の節との違い**: 上の「2026-10-30追記」の「既定オン（11月16日）」は、Claude Enterprise（claude.ai 側）の**ロール単位のアクセス制御**の話です。本節は **Desktop 3P の MDM / ブートストラップ配備**の設定で、日付も対象も別です。

出典: [Unified Claude in Claude Desktop on 3P（claude.com ドキュメント）](https://claude.com/docs/third-party/claude-desktop/unified-claude)

---

## 【2026-11-10追記】Personal Finance（ベータ）・Cowork での EDR・Project spend tags（11月5〜6日）

### Personal Finance in Claude（ベータ、2026-11-05）

公式の発表（claude.com、2026-11-05）によると、銀行・クレジットカード・ローン・投資口座を Claude にリンクし、残高や支出を1つのページで見て、自然言語で質問できるベータが始まりました。Cowork 自体の機能ではなく、Claude の個人向け機能として発表されています。

- **提供範囲**: **米国の Pro / Max / Ultra プラン**のみ（他の国は記載なし）。その週からのベータ展開です
- **接続方法**: **Plaid 経由**。ユーザーが Plaid で自分で銀行にサインインして初めて接続され、Claude が銀行のパスワードを受け取ることはありません
- **Claude が見るデータ**: 選んだ口座の銀行名・口座名・種類・下4桁・残高・与信枠と、**最大2年分の取引**
- **読み取り専用**: 「資金の移動・管理・投資はできない」と明記されています
- **広告なし**: 広告やスポンサー付きの推奨はなく、Claude が自社のクレジットカード・ローン・貯蓄口座を提供することもありません
- **学習への利用**: Personal Finance ハブ内の会話は、モデルの学習に使われません。ハブ外のチャットはプライバシー設定に従います
- **リンク解除**: いつでも解除でき、解除後は Claude がその口座のデータを見られなくなります。**すでに Claude が保持したデータが削除されるかは、ページに記載がありません**
- **制限**: 回答には誤りがありうるため、重要な数字は銀行で確認すること。**投資助言を目的とした製品ではありません**

### Cowork の仮想マシンで EDR を動かす（ベータ、2026-11-05）

Enterprise 向けのセキュリティ更新の「おまけ」として、管理者が組織の **EDR センサーを Cowork の仮想マシン内で動かせる**ベータが載りました。

- **対象**: macOS と Windows の Team・Enterprise。Amazon Bedrock・Google Cloud Vertex AI・Microsoft Foundry 上の Claude デスクトップアプリは MDM 経由
- **動作**: センサーは**検出モード**で、活動をセキュリティチームに報告しますが、**ブロックはしません**

同じ日に発表された Enterprise のセキュリティセンターなどは [Claude Security ベータの記事](/mdTechKnowledge/blog/claude-security-beta/) にまとめています。

### Project spend tags（ベータ、2026-11-06）

公式ヘルプによると、Claude Enterprise 組織がプロジェクトに、既存の**課金コード・チャージコード・案件番号**などのタグを付け、**タグ別に支出を確認**できます（ベータ）。

| 項目 | 内容 |
|---|---|
| 設定できる人 | タグと値の作成は Primary Owner / Owner（Owner 権限のカスタムロール）。プロジェクトへの付与は、そのプロジェクトの「Can edit」権限 |
| 見る人 | Primary Owner / Owner、または Analytics view と Billing view 権限のカスタムロール |
| タグの仕様 | 1プロジェクトにつき最大16タグ、タグ名は小文字・スペースなしで変更不可、値は最大256文字。必須タグは**ウェブで新規作成するプロジェクト**にのみ適用 |
| 見る場所 | Organization settings > Usage > Spend by project（「Group by」でタグを選ぶ）。CSV 出力可。データは前日（UTC）まで |
| 対象になる作業 | プロジェクト内のチャット、統合された Chat と Cowork、デスクトップの Cowork タスク（プロジェクトを選択した場合）、プロジェクトを設定した Claude Code（ターミナル・デスクトップ） |
| 対象外 | ウェブ版 Claude Code、Claude for Office、Claude in Chrome、Claude Design、Slack/Teams、Artifacts、音声、API と Console、Bedrock・Vertex・ゲートウェイ・API キー経由の Claude Code |

- **Claude Code** にはプロジェクト選択がないため、`settings.json` の `attributionProject` キーにプロジェクト ID を設定します
- **支出の見え方**: プロジェクト外は「Not in a project」、タグ値がないプロジェクトは「No tag value」。**席に含まれる利用は集計に入りません**。金額は割引後・クレジット前で、請求書と一致しない場合があります
- **提供外の組織**: HIPAA 構成、顧客管理の暗号鍵（CMEK）、ゼロデータ保持（Claude Code を含む）、最小データ保持、米国外にデータを置く組織は使えません
- **API（ベータ）**: Admin API でプロジェクトにタグを設定でき、使用量・コストのレポート API でタグ別に取得できます
- **このベータにないもの**: チャットやセッション単位のタグ、支出の按分、タグ名・値の名称変更、タグ別の支出上限

出典: [Introducing Personal Finance in Claude（claude.com、2026-11-05）](https://claude.com/resources/articles/introducing-personal-finance-in-claude) ／ [Claude Enterprise のセキュリティ更新（claude.com、2026-11-05）](https://claude.com/resources/articles/claude-enterprise-security-updates) ／ [Track spend by project with tags（Anthropic ヘルプセンター）](https://support.claude.com/en/articles/18251257-track-spend-by-project-with-tags) ／ [Claude リリースノート（Anthropic ヘルプセンター）](https://support.claude.com/en/articles/12138966-release-notes)

---

## 【2026-11-19追記】Claude Meetings・Whiteboards・Sheets・Claude Data（11月10〜12日）

**2026年11月10日（PT）**に Claude Whiteboards と Claude Sheets がベータで、Claude Dashboards が **Claude Data** と名前を変えて一般提供（GA）になり、**11月12日**には Google Meet に Claude が参加する **Claude Meetings** がベータで始まりました（Anthropic の公式ブログとヘルプセンター）。

### Whiteboards・Sheets・Claude Data（11/10）

| 製品 | 状態 | 内容（公式） |
|---|---|---|
| **Claude Whiteboards** | ベータ | チームが Claude と一緒にアイデアを出し合う共有ボード |
| **Claude Sheets** | ベータ | タブ・数式・書式つきのスプレッドシートを Claude が作成・編集する。現時点では「基本的なスプレッドシート機能」で、フル機能の Excel が必要なら `.xlsx` や CSV へのエクスポート、または Claude for Excel を使う |
| **Claude Data** | **GA**（旧 Claude Dashboards） | 名前の変更は、データの使われ方がダッシュボードより広いため。**認定クエリ（certified queries）とライブ共有はベータのまま**。倉庫や CRM などのデータコネクタが必要 |

- **提供プラン**: 公式は「すべての有料プランで利用できる」としています。Web・デスクトップ・モバイルで動きます。
- **既定のオン・オフ**: **Team プランでは3つとも既定でオン**です。**Enterprise プランでは Whiteboards と Sheets が既定でオフ**で、**Claude Data は 2026年11月20日に既定でオン**になります（公式ブログの記述。報道には 11月19日とするものがありますが、公式は 11月20日です）。
- **ライブ共有の範囲**: ライブ共有されたダッシュボードを見る人には、承認済みのクエリ結果だけが見え、共有した人のアクセス権で他のクエリを実行することはできません。

### Claude Meetings（11/12）

- **何をするか**: Claude が **Google Meet の通話に「見える参加者」として入り**、メモを取り、質問に答え、通話中にドキュメント・ホワイトボード・スライドなどの成果物を作ります。通話中は、接続済みのツール（例: Slack へのメッセージ送信）も使えますが、**各人に初回の許可を求めます**。一時停止・再開・退出はミーティングページから行え、**最長8時間**参加し、退出前に警告します。
- **使い方**: Google カレンダーを接続し、ミーティングを選んで「Add Claude」を押すか、自動参加を有効にします。
- **提供先と既定**: Team・Enterprise のベータとして、Claude と Claude Desktop で順次提供。**Team は既定でオン**（オーナーがオフにできる）、**Enterprise は既定でオフ**で、オーナーが組織全体または一部（カスタムロール）に対してオンにします。ゼロデータ保持（ZDR）、HIPAA 対応構成、顧客管理の暗号鍵（CMEK）を使う組織など、**一部の組織はベータの間は対象外**です。
- **社外の参加者がいる通話**: **Team は既定で参加できる**（オーナーがオフにできる）、**Enterprise はオーナーが先に許可する必要があります**。許可していないとき、Claude は入らず、社外の参加者（他社のノートテイカーボットを含む）が入ってきたら退出します。許可している場合は、メモを取って通話のチャットに通知を投稿しますが、チャットでは返信しません。社外のゲストには、ミーティングページも要約メールも届きません。
- **データの扱い**: 公式のヘルプは、Claude が**文字起こし・要約・画面の説明を保存し、音声は保存しない**としています。**保存期間は、確認できた範囲では記載がありません**。
- **料金**: メモ・文字起こし・接続ツールを使わない回答は、Team・Enterprise のプランに含まれます。**ミーティング中に作ったドキュメントとホワイトボードは、2027年2月10日まで無料**です。接続ツールを使うと、その人自身の利用量に数えられ、組織に請求が発生することがあります。
- **対応するビデオ会議**: 公式のヘルプが説明しているのは Google Meet です。ほかのサービスが「予定」とされる報道もありますが、日付や名前は公式で確認できていません。

### そのほか（Claude apps リリースノート）

- **Claude Desktop のリリースチャンネル選択（11/17）**: 更新で受け取るバージョンを選べます。**Stable が既定**で、新しいバージョンは少なめの頻度で、より多くのテスト後に届きます。**Latest は約1日に1回**新しいバージョンを受け取ります。プランによる制限は記載されていません。

> **本稿で扱わないもの**: Issue には「Claude for Manufacturing（11/12）」もありましたが、公式のリリースノートやヘルプセンターでは確認できなかったため、載せていません。

出典: [Introducing Claude Whiteboards, Claude Sheets, and Claude Data（claude.com、2026-11-10）](https://claude.com/blog/sheets-whiteboards-data) ／ [Add Claude to your meetings — Claude Meetings（Claude ヘルプセンター）](https://support.claude.com/en/articles/18325154) ／ [Claude apps リリースノート](https://support.claude.com/en/articles/12138966-release-notes)

---

## 【2026-11-28追記】Computer use（ベータ）・iOS の刷新・Artifact のアプリ化（11月20〜24日）

Claude apps のリリースノート（2026-11-20、2026-11-24）から、Cowork と同じ Claude apps まわりの新しい項目を整理します。

### 11/20

| 項目 | 内容（公式リリースノート） |
|---|---|
| **Computer use（ベータ）** | **Team と Enterprise のプラン向け**にベータで公開。**組織へ順次**提供されます。Claude Desktop の**新しい Claude の画面**で使え、Web とモバイルでは「Computer access」をオンにしている場合に使えます |
| **Claude Mobile の見た目の刷新** | **iOS から順次**。チャット・プロジェクト・プランは変わらず、設定は不要です。**新しい見た目には iOS 26 以降が必要**です |

> **注意**: この Computer use のリリースノートの項目は、**Cowork を名指ししていません**。Cowork 専用の機能なのか、Claude Desktop の新しい画面の機能なのかは、公式の文面からは分かりません。Cowork の記述と混同しないでください。

### 11/24

| 項目 | 内容（公式リリースノート） |
|---|---|
| **Artifact をアプリとしてインストール（ベータ）** | Claude が作った artifact を、**Mac または Windows のアプリ**として入れられます。専用のウィンドウとアイコンが付きます |
| **接続アプリとのファイルの受け渡し（ベータ）** | Claude が、**接続済みのアプリへファイルを送る**、または**アプリが差し出すファイルを保存する**ことができます。**Pro・Max・Ultra で順次**、**Team と Enterprise ではオーナーが有効にした場合**に使えます |
| **月次 recap（Settings の Reflect）がベータを終了** | **Free・Pro・Max・Ultra**で、Web・Claude Desktop・iOS・Android から使えます。**Claude Code のセッションと、クラウドの Cowork タスクも recap に含められる**ようになり、保存済みの recap を削除できます |

**使い分けの目安（本稿の整理）**: Artifact のアプリ化は、チームで共有している artifact を**日常のツールとして常駐**させたい場合に向きます。接続アプリとのファイル受け渡しは、**Team・Enterprise ではオーナーの有効化が必要**なので、導入前に管理者に確認してください。

**本稿で確認できていないこと**: Computer use のベータで、どのアプリや操作が対象か、料金、制限は、リリースノートの文面に載っていません。

出典: [Claude apps リリースノート（Claude ヘルプセンター）](https://support.claude.com/en/articles/12138966-release-notes)（2026-11-20・2026-11-24。2026-11-28 確認）

---

## 【2026-12-19追記】Dispatch の廃止と、Microsoft 365 のファイル全体の取得（12月11日）

### Dispatch は廃止されました

- **Claude Cowork の Dispatch は、全員に対して廃止されました**。Dispatch のメッセージは送れず、**Dispatch で作った予定タスクは、PC で実行されなくなります**
- 代わりに、Cowork はクラウドで実行でき、Web・デスクトップ・モバイルから始めて様子を確認できます
- **Dispatch のメモリとチャットは自動では移りません**。組織が許可していれば、どのプランでもメモリ・チャット・タスク一覧をダウンロードできます。Pro / Max / Ultra では非公開プロジェクトへのコピーもできます
- 保存の操作は、その PC の **Settings > Desktop app** にあります。廃止の通知が表示されてから**少なくとも30日間**は残ります

### Microsoft 365 のファイル全体

ファイルを保存できる Claude のアプリでは、Claude が Microsoft 365 から**テキストだけでなくファイル全体**を要求できるようになりました（一般提供）。

出典: [Dispatch in Claude Cowork is now retired](https://claude.com/changelog/dispatch-is-now-retired) ／ [Claude changelog](https://claude.com/changelog)（2026-12-11）

---

## 対応プラットフォーム

| プラットフォーム | 対応状況 |
|----------------|---------|
| macOS（Claude Desktop） | GA（2026年4月9日） |
| Windows（Claude Desktop） | GA（2026年4月9日、Computer Useも4月中旬にGA） |
| iOS / Android | 永続スレッド・タスク起動・進捗確認・成果物プレビューに対応 |

---

## プラン別提供状況

| プラン | 提供開始 |
|--------|---------|
| Max | 2026年1月12日（研究プレビュー） → 2026年4月9日 GA |
| Pro | 2026年1月16日（研究プレビュー） → 2026年4月9日 GA |
| Team / Enterprise | 2026年1月23日（研究プレビュー） → 2026年4月9日 GA（RBAC・Analytics API等のエンタープライズ機能はTeam/Enterprise限定） |
| 無料 | 未対応 |

※料金は各プランの既存サブスクリプションに含まれる形で提供されます（Cowork単体の追加課金なし）。エンタープライズ向けの高度な統制・分析機能はTeam/Enterpriseプランのみで利用可能です。

---

## 注意事項

- 2026年4月9日にGA（一般提供）へ移行済み。正式リリースのバージョン番号は存在しない
- バグ修正の個別リストは公式リリースノートでは非公開
- Computer Use機能は仮想マシン上での隔離実行により安全性を確保（macOS・Windowsで一般提供）
- Live Artifactsはローカル端末上に保存されるため、デバイス間の同期や他ユーザーとの共有には対応していない（2026年4月時点）
- 閉域網環境での利用制限あり
