---
title: "Claude Design 解説 — Opus 4.7搭載のビジュアル生成新プロダクト"
date: 2026-04-26
updatedDate: 2026-12-19
category: "Claude技術解説"
tags: ["Claude", "Claude Design", "Anthropic Labs", "デザイン", "Opus 4.7", "Claude Code", "/design"]
excerpt: "2026年4月17日リサーチプレビュー開始のClaude Design。Opus 4.7の高解像度ビジョンで、プレーン英語からプロトタイプ・スライド・ワンページャー・デザインシステムを生成。Pro/Max/Team/Enterprise向け。Figma株7%下落の市場インパクトも整理。2026年8月には/designコマンドとしてClaude Code CLI/Desktopに統合（research preview）。 2026-12-13更新: 独立版 claude.ai/design が12月14日に終了するのを前に、移動・ダウンロードの手順と、チャット・コメントが移らない点を追記。 2026-12-19更新: 独立版 claude.ai/design の終了済みと閉鎖後の移し方、Claude Code v2.1.349 の /design 系コマンドの変更を追記。"
draft: false
---

## はじめに

> **【2026-10-17追記】本記事の「リサーチプレビュー」「Free は不可」は、2026年10月8日（PT）時点で古くなっています。** Docs・Slides・Design はベータを終了し、Free を含む全プランで使えるようになりました。経緯と、同日に加わった Dashboards・Motion は本記事の第「【2026年10月】」章を参照してください。

2026年4月17日、Anthropic Labsは**Claude Design**をリサーチプレビューとして公開しました。プレーンな英語で「こういうものを作りたい」と伝えるだけで、プロトタイプ・スライド・ワンページャー・デザインシステムを生成できる新プロダクトで、最新の**Claude Opus 4.7**の高解像度ビジョン能力を全面的に活用しています。

発表の翌営業日、Figmaの株価は約7%下落、Adobeは2.7%、Wixは4.7%、GoDaddyは3%下落するなど、デザイン・Web制作ツール業界全体に強い波紋を広げました。本記事では、Claude Designの機能・対応プラン・既存ツールとの違い・市場インパクト・制限事項を体系的に整理します。

---

## Claude Design とは

Claude Designは、Anthropicの社内インキュベーター組織である**Anthropic Labs**が開発した、ビジュアル生成・デザイン作業特化型のプロダクトです。Anthropic LabsはInstagram共同創業者でAnthropic CPOを務める**Mike Krieger氏**が共同リードを務めており、彼自身が同時期にFigmaの取締役を退任した直後の発表という点でも注目を集めました。

主な位置づけは次の通りです。

- **対象ユーザー**: デザインの専門知識を持たないファウンダー、PM、エンジニア、マーケター
- **入力**: 自然言語チャット、参照スケッチ、PDFなどのドキュメント
- **出力**: プロトタイプ、ピッチデック、ワンページャー、SNSアセット、UIモック、3Dインタラクティブビジュアライゼーションなど
- **提供形態**: リサーチプレビュー（段階的ロールアウト）

「アイデアから最初の動くビジュアルまで」を一気通貫で埋めるレイヤーであり、Anthropic自身は「Canvaを置き換えるのではなく補完する」ポジションを取っています。

---

## 主な機能

### 1. プロトタイプ生成

サイドバーの「Let's prototype」から、自然言語でプロトタイプを依頼できます。テキスト説明だけでなく、手描きスケッチやPDFをアップロードして参照させることも可能です。生成された結果は、共有可能なURLとしてチームレビューに回せます。

### 2. スライド・ワンページャー生成

ピッチデック、社内資料、ランディング向けのワンページャーを直接生成できます。エクスポート形式は**PDF / PPTX / 共有URL / スタンドアローンHTML**に対応し、**Canvaへの送出**もサポートしているため、チームでの仕上げ編集はCanvaで行うといったワークフローが組めます。

### 3. デザインシステムの取り込み

組織の既存デザインファイルやコードベースへのアクセスを許可すると、Claude Designはオンボーディング時にそれらを読み込み、ブランドカラー・タイポグラフィ・コンポーネントを抽出。以降、全プロジェクトに自動適用します。これにより、毎回ブランドガイドラインを指示し直す必要がなくなります。

### 4. Tweaks（細部調整）

生成結果は「Tweaks」機能で会話的に微調整できます。特定のコンポーネントを選択して「もう少し丸く」「フォントを大きく」と依頼するほか、**カスタムスライダー**（例: テキストサイズ・フォント切替）を生成して、非エンジニアでもパラメトリックな調整が可能です。

### 5. 協調編集

複数のチームメンバーが同じデザインにアクセスし、コメント・直接編集・チャット指示を加えられます。

---

## 【2026年6月17日】大規模改訂 — デザインシステム取込・実編集・トークン効率化

2026年6月17日（PT）、Anthropic は Claude Design の**大規模アップデート**を発表し、同ツールを research preview から **beta** へ移行しました（初週で利用者100万人超）。主な強化点は次の4つです。

| 改訂項目 | 内容 |
|---|---|
| **デザインシステムのインポート** | **GitHub リポジトリ／デザインファイル／生アップロード**から自社デザインシステムを取り込み可能に。Claude が**ユーザー独自のコンポーネント**でビルドし、出力を自社デザインシステムと照合して**ユーザーが見る前に自動修正**。管理者が標準システムを1つ承認・編集ロックすれば、全成果物を社内ブランドガイドラインに準拠させられる |
| **キャンバス編集の強化** | 新しいレイアウトコントロールで要素を**ドラッグ・リサイズ・整列**。これらの直接操作は**モデルのターンを消費しない**。数百件の安定性修正でエラー・再生成の無駄を削減 |
| **トークン効率の改善** | Claude Design が **chat・Claude Cowork・Claude Code とクォータを共有**する方式に変更。平均ターンあたりのトークン消費を削減（改訂前は「約25分で Pro 週次上限の80%を消費」と報じられた“トークン浪費”問題への対応） |
| **`/design-sync` 双方向同期 ＋ エクスポート先拡大** | Claude Code ↔ Claude Design の双方向同期に対応（詳細は[連携アップデート記事](/mdTechKnowledge/blog/claude-design-integrations-update/)）。連携先は Adobe・Base44・Canva・Gamma・Lovable・Miro・Replit・Vercel・Wix の**計9ツール**＋ PDF / PowerPoint 書き出し |

対象は **Pro / Max / Team / Enterprise**（追加料金なし）。`claude.ai/design` および Claude デスクトップのサイドバーから利用できます。

> この改訂で Claude Design は「プロトタイプを速く作る」段階から、**社内デザインシステムに準拠した成果物を、実装（Claude Code）と往復しながら仕上げる**実務ツールへと一歩進みました。

参考: [Anthropic: Claude Design stays on brand for daily work](https://claude.com/blog/claude-design-stays-on-brand-for-daily-work) ／ [VentureBeat（Claude Design overhaul）](https://venturebeat.com/technology/anthropic-ships-major-claude-design-overhaul-with-design-system-imports-code-round-trips-and-a-fix-for-its-token-burning-problem)

---

## 【2026年8月】/design コマンドで Claude Code に統合（research preview）

Week 34（2026-08-17〜21 PT）のアップデートで、**`/design` スキル**が Claude Code CLI / Claude Code Desktop に **research preview** として追加されました。Claude Design のアートボードワークフローを、Artifacts 基盤の上で **CLI から直接起動**できます。

使い方はブリーフ（要件）を添えて実行するだけです。

```text
> /design 実際の使われ方に合わせてコンポーザーを再設計して
```

- Claude が**編集可能なアートボードを並べたキャンバス**を発行し、リンクを表示する
- キャンバスを開いて案を選び、微調整したうえで実装を指示すれば、**UI ドラフト作成 → 選択 → 実装**のフローが Claude Code 内で一本化される
- 対象プラン: **Pro / Max / Team / Enterprise**。**v2.1.233 以降**が必要

従来の `/design-sync`（Claude Code ↔ Claude Design の双方向同期、上表参照）が「別プロダクト間の往復」だったのに対し、`/design` は**起点そのものを Claude Code に置く**統合です。

参考: [What's new in Claude Code — Week 34（公式）](https://code.claude.com/docs/en/whats-new/2026-w34)

---

## Opus 4.7 高解像度ビジョンの活用

Claude Designの中核は、**Claude Opus 4.7のビジョン能力**です。Opus 4.7は前世代と比較して、画像を高解像度のまま解釈する能力と、グラフィックデザインタスクにおける洗練度・創造性が大幅に向上したとされています。

具体的には、

- 参照スケッチを高解像度のまま把握し、レイアウトの意図を正確に再現
- スクリーンショットやPDFから既存UIの構造を読み取り、整合する追加画面を生成
- ブランドアセット画像（ロゴ、写真）の色彩・トーンを抽出してデザインに反映

といった「画像理解 → デザイン出力」のループを、単一モデル内で完結させています。

---

## プラン要件

| プラン | 利用可否 |
|:---|:---|
| Free | 不可 |
| **Pro** | リサーチプレビューで利用可 |
| **Max** | リサーチプレビューで利用可 |
| **Team** | リサーチプレビューで利用可 |
| **Enterprise** | リサーチプレビューで利用可 |

> 上の表は 2026年4〜8月時点の記録です。2026-10-08 以降は全プラン（Free 含む）で利用できます。

注目点は、`/code`系のクラウド機能（CCR・Routinesなど）が**Max以上**を要求するのに対し、Claude Designは**Proから利用可能**なことです。デザインタスクをより広いユーザー層に開いている設計と読めます。ただしリサーチプレビューのため段階的ロールアウトであり、有効化のタイミングはアカウントによって異なります。

---

## 既存ツールとの比較

| 項目 | Claude Design | Figma | Canva | Adobe Creative Cloud |
|:---|:---|:---|:---|:---|
| 主用途 | 構想 → 初版生成 | UIデザイン・コラボ | 仕上げ・テンプレ編集 | プロ向け制作 |
| 入力 | 自然言語＋参照画像 | マウス操作 | テンプレ＋編集 | 手作業 |
| AI生成 | 中核機能（Opus 4.7） | 補助的 | 補助的（Magic系） | Firefly統合 |
| デザインシステム連携 | 自動取り込み | 手動構築 | 手動構築 | 手動構築 |
| エクスポート | PDF/PPTX/HTML/Canva送出 | Figma形式中心 | 多形式 | 多形式 |
| ターゲット | 非デザイナー含む全員 | デザイナー | 一般ユーザー | プロ |

Claude Designの差別化点は、**「ブリーフから最初のビルドまで」を単一ツールでカバーする**ことと、**コードベース・デザインファイルからブランド情報を自動取得する**点です。これにより、デザイナーが介在しなくても「最初の60〜80%」を素早く立ち上げられます。

---

## 市場インパクト

発表当日の市場反応は明確でした。

- **Figma (FIG)**: 約**7%下落**（一部ソースでは9%まで言及）
- **Adobe (ADBE)**: 2.7%下落
- **Wix**: 4.7%下落
- **GoDaddy**: 3%下落

投資家がClaude Designを「Figmaだけの脅威」ではなく、**デザイン・Web制作エコシステム全体への横断的脅威**と評価したことを示しています。特にFigmaの場合、3日前にMike Krieger氏がFigma取締役を退任した直後のローンチであり、競合シナリオが意識されたタイミング要因も重なりました。

ただし、Anthropicは公式には「Canva/Figmaを置き換えない」とポジションし、後段の精緻化・大規模コラボは既存ツールで行うフローを推奨しています。

---

## ユースケース例

1. **スタートアップのピッチデック作成**: 事業計画のテキストを渡し、テンプレ＋スライドを一括生成 → PPTXでエクスポート
2. **PMによるプロトタイプ提示**: 仕様書PDFと手描きラフを入力し、HTMLプロトタイプを生成 → URLで関係者レビュー
3. **ランディングページの叩き台**: 既存コードベースからデザインシステムを読み込み、ブランド統一されたLPを生成
4. **SNSアセット量産**: 既存のキービジュアルを参照させ、Instagram/X用のサイズ違いを一括生成
5. **社内資料のワンページャー化**: 議事録Markdownから、エグゼクティブサマリーのワンページャーを生成

---

## 既存Claudeおよび Claude Code/Cowork との違い

Anthropicのプロダクトは似た名前が増えてきたため、整理しておきます。

| プロダクト | 主用途 | 出力 | 実行環境 |
|:---|:---|:---|:---|
| **Claude（claude.ai）** | 汎用チャット・文書作成 | テキスト中心 | クラウド |
| **Claude Code** | コーディング | コード・ファイル編集 | ローカルCLI / クラウド（CCR・Web UI・Routines） |
| **Cowork** | 自律エージェントによる業務代行 | タスク完遂 | クラウド |
| **Claude Design** | ビジュアル・デザイン生成 | プロトタイプ・スライド・モック | クラウド（Webアプリ） |

Claude Codeの実行環境については、関連記事「[Claude Codeの実行場所はどこ？](/blog/claude-code-execution-environments)」で4環境（ローカルCLI / CCR / Cloud Web UI / Routines）を整理しています。**Claude Designはこれらとは独立した別プロダクト**で、コード生成ではなく**ビジュアル成果物の生成**を主目的とします。生成されたプロトタイプのコードを後段でClaude Codeに渡して本実装する、という連携も自然なワークフローです。

---

## 制限・注意点

- **リサーチプレビュー**: 機能・UIは予告なく変更される可能性があります。エンタープライズ本番ワークフローへの組み込みは慎重に。
- **段階的ロールアウト**: Pro以上のプランでも、有効化タイミングはアカウント単位で異なります。
- **画像生成ツールではない**: ChatGPTのDALL-EやGeminiの画像生成機能とは異なり、Claude Designは「**デザインアセットを構成・配置・編集**」するAIアシスタントです。フリーフォームの写真風画像生成は対象外です。
- **複雑なインタラクション設計には不向き**: 高度なステート管理を伴うインタラクティブUIや、ピクセルパーフェクトな仕上げには、Figmaなど既存ツールでの後段編集が依然として必要です。
- **デザインシステム取り込みの精度**: コードベースの構造によっては、ブランドアセット抽出が完全でない場合があります。
- **データ取り扱い**: 組織のコードベース・デザインファイルへのアクセス許可が前提となるため、機密情報の取り扱いポリシーを事前に確認してください。

---

## 【2026年10月】ベータ終了と「Claude の中への統合」、Dashboards・Motion の追加

2026年10月8日（PT）、Anthropic は Claude の新しいアーティファクト群をまとめて更新しました（公式の案内ページ「Claude Dashboards and Motion」より）。

**Docs・Slides・Design がベータを終了**
- ベータを終了し、**Free を含むすべてのプランで利用可能**になりました。Claude で作られた文書・スライド・デザインは累計 4,500 万件以上とされています
- Enterprise 向けにアーティファクトの **CMEK 対応**と、管理者が選ぶアーティファクトテンプレートが加わりました
- 管理者設定: Docs・Slides・Design は **10月15日にデフォルトで有効化**されます（それ以前でも管理者が即時に有効化可能）

**Claude Design は「Claude の会話の中」に統合**
- Design はすべての Claude の会話の中で使えるようになり、独立したサイトは取り込まれていきます
- 独立版の **claude.ai/design は 12月14日まで**使えます。Claude Code v2.1.302 の `/design-sync` と `/design-login` にも「2026年12月14日までに終了する」という通知が入りました
- 管理者はアーティファクトのページから「Migrate team design systems」でチームのデザインシステムを移行できます。独立版のデザインシステムはサイト閉鎖まで変わりません
- 閉鎖後は、独立版のチャットとプロジェクトコメントが利用できなくなり、独立版プロジェクトの公開リンクも機能しなくなります。必要な内容は閉鎖前に移してください

**新しく加わった2つのベータ**
- **Claude Dashboards**（有料プランのベータ）: 平易な質問から Claude がデータにクエリを投げてダッシュボードを作ります。各数値はその背後のクエリにリンクし、各チャートに最終更新時刻が出ます。接続先は Amazon Redshift・BigQuery・ClickHouse・Databricks・Snowflake と、Salesforce などの CRM・コネクタです。深い分析は BI ツール（Amplitude・Grafana・Hex・Mixpanel・Omni・Perplexity・PostHog・Sigma へのハンドオフ）に渡す想定で、公式は Dashboards を「素早い探索的な質問向き」と位置づけています。Looker・Tableau・monday.com・Databricks Genie は「近日対応」とされています
- **Claude Motion**（Team / Enterprise のベータ）: プロンプトから短いアニメーション解説を作り、エディターまたは Claude への依頼で編集して MP4 でダウンロードできます。動画生成モデルは使わず、テキスト・チャート・図形・画像を動かす**コードのアニメーション**なので、文字・数値・タイミングを自由に編集できます。生成映像や AI 生成の人物は出ません
- どちらも**デフォルトでは無効**で、管理者が「Organization settings > Artifacts」で有効化します

出典: [Claude Dashboards and Motion — Claude](https://claude.com/resources/articles/dashboards-and-motion) ／ [Claude Code CHANGELOG（v2.1.302）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 【2026-12-13追記】独立版 claude.ai/design は 2026-12-14 に終了 — 移し方と注意点

12月1日の Claude changelog「Claude Design has moved into Claude」と、ヘルプ記事「Move from standalone Claude Design to Claude」に基づく最終案内です（2026-12-13 時点で確認）。

- **Design は全プランのアーティファクトの種類**として Claude の中にあります（Free / Pro / Max / Ultra / Team / Enterprise）。Claude で新しいデザイン、デザインシステム、スライドを作ると、アーティファクトとして作られます
- **独立版の終了日は 2026-12-14**。それまでは独立版も使えます
- **プロジェクトを残す方法は 2 つ**（プロジェクトの所有者が行う）:
  1. そのプロジェクトで **Move to Claude** を選ぶ
  2. プロジェクトのファイルを **ZIP でダウンロード**する
- **チャットとコメントは、どちらの方法でも含まれません**。独立版に残り、終了後しばらくして削除されます
- **移動は取り消せません**。移したあと、元のプロジェクトは**読み取り専用**になります
- 移せないものを残したいときは、所有者が 12月14日までに ZIP を取ります

**デザインシステムの移行（ヘルプ記事）**
- デザインシステムもプロジェクトと同じ方法で移します。各デザインシステムの所有者が移すか、組織の Owner が**まとめて**移せます。HIPAA 対応の構成では、Owner または Primary Owner が「Move everything」を使ったときだけ移ります
- 移すと、所有者と共有相手はそのまま引き継がれます。所有者が組織を離れていれば、Primary Owner が所有者になります
- **空のデザインシステムと、組み込みの初期テーマから作ったものは、編集していても移りません**
- すでに移したデザインシステムは、独立版では全員が読み取り専用です。移したあとに独立版で編集した分は移っていないので、Claude 側でやり直してください
- 「Organization-wide sharing」がオンのとき、公開済みで非公開でないデザインシステムは組織の全員に共有されます。特定のものを共有したくなければ、**移す前**に独立版で「Published」をオフにします。移したあとにオフにしても、Claude 側は変わりません
- Team / Enterprise の Owner は、アーティファクトとデザインシステムが有効かを確認します（Enterprise ではデザインシステムは既定でオフ）。既定のデザインシステムの設定も、Owner に頼みます

> 10月の整理（上の「【2026年10月】」の節）では、公開リンクが閉鎖後に機能しなくなる点を挙げていました。今回の公式の案内には、公開リンクの扱いは書かれていません。必要なら、公開済みの成果物を閉鎖前に ZIP で保存してください。

出典: [Claude Design has moved into Claude（Claude changelog、2026-12-01）](https://claude.com/changelog/claude-design-has-moved-into-claude) ／ [Move from standalone Claude Design to Claude（ヘルプ）](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)

---


## 【2026-12-19追記】独立版は終了済み — 閉鎖後の移し方

**独立版の claude.ai/design は 2026年12月14日に終了しました**。上の12月13日の節にある「終了日」「独立版も使えます」は、終了前の案内です。公式ヘルプ（2026-12-19 確認）では、次のようになっています。

- claude.ai/design を開くと、Claude が開きます。新しいデザインは、どのチャット、Claude Code、**Artifacts** ページからでも始められ、全画面のキャンバスで開きます（Free / Pro / Max / Ultra / Team / Enterprise）
- 旧サイトでは、プロジェクトを開くことも直すこともできません。**チャットとコメントは移らず、読めなくなりました**
- **残っているプロジェクトは、今からでも移せます**。Artifacts ページ（Free / Pro / Max / Ultra では「Your library」）で、対象の行の「…」メニューから **Move to Claude** か **Download project** を選びます。公式の changelog は「削除される前に」と書いていますが、削除の期日は示されていません
- 移したプロジェクトは、キャンバスではなく1ページずつ開きます。手で直すには「Convert to Artboards」を選びます（利用上限を消費します）

**Claude Code 側の変更（v2.1.349）**: `/design-login`・`/design consent`・`/design revoke` は**削除**され、`/design-sync` の公開先は **Design System のアーティファクトだけ**になりました。本記事の `/design-sync` 周りの過去の記述は、この変更の前のものです。

出典: [Move from standalone Claude Design to Claude（ヘルプ）](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude) ／ [Claude Design is now built into Claude（2026-12-14）](https://claude.com/changelog/claude-design-built-into-claude) ／ [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

---

## まとめ

- Claude Designは2026年4月17日にAnthropic Labsが公開したビジュアル生成プロダクト
- **Opus 4.7の高解像度ビジョン**でプロトタイプ・スライド・ワンページャー・デザインシステムを生成
- 2026年4月の公開時は Pro/Max/Team/Enterprise 向けのリサーチプレビュー。**2026年10月8日にベータを終了し、Free を含む全プランで利用可能に**（独立版 claude.ai/design は12月14日まで）
- 発表当日にFigma株が約7%、Adobeが2.7%下落するなど市場インパクトは大きい
- Anthropicの公式ポジションは「Canva/Figmaの補完」だが、**「ブリーフから初版まで」のレイヤーを単一ツールで埋める**点で破壊的
- Claude Code・Coworkとは独立した別プロダクトで、生成物をClaude Codeで本実装に繋ぐ連携も可能

非デザイナーが「最初の一枚」を素早く立ち上げる手段として、また既存デザイナーがアイデアスケッチの代替として、活用余地の大きいプロダクトです。リサーチプレビューの段階で触れる立場にある方は、まずは社内ピッチ資料やプロトタイプ叩き台での試用から始めてみるとよいでしょう。
