---
title: "【重要Tips】Claude Cowork / ブラウザ / Claude Code（端末） / Claude Code Web の使い分け早わかり"
date: 2026-05-03
updatedDate: 2026-12-19
category: "Claude技術解説"
tags: ["Claude", "Claude Cowork", "Claude Code", "初心者向け", "アクセス方法", "使い分け", "課金", "Agent SDK"]
excerpt: "Claude を使う4つの主要な入り口（Claude Cowork / ブラウザ / Claude Code 端末 / Claude Code Web）について、アクセスURL・実行場所・対象ユーザー・適した用途を初心者向けに整理。2026/6/15予定だったインタラクティブ利用／プログラマティック利用の課金プール分離（施行当日に一時停止・現在は従来どおりサブスク枠）に加え、2026年7月7日のCowork Web/モバイル展開とリモートセッション（PCを閉じてもクラウド側で継続実行）、2026年8月26日のCowork Built-in Browser（デスクトップアプリ専用の隔離ブラウザ）も解説。 2026-12-19更新: Claude for Apple Watch（12/1）を追記。"
draft: false
---

## はじめに

「Claude を使い始めたい」と思ったとき、入り口は1つではありません。**どのアプリ／URLから入るかによって、使える機能・実行場所・対象ユーザーが大きく変わります**。

本記事では、代表的な4つの入り口について **「どこから使うのか」「実際の処理はどこで動くのか」「どんな人向けか」** を初心者向けに整理します。

> 詳細な接続パターンや認証フローは [MCPサーバーとClaudeの接続パターン解説](/mdTechKnowledge/blog/mcp-claude-connection-patterns/) を参照。

---

## 4つのアクセス方法 早見表

| 項目 | Claude Cowork | ブラウザ（claude.ai） | Claude Code（端末） | Claude Code Web |
|:---|:---|:---|:---|:---|
| **アクセスURL／入り口** | **Claude Desktop の Cowork タブ**（**2026-07-07以降は claude.ai（Web）・モバイルアプリからもフル機能で利用可**、補助: Slackコネクタ） | [claude.ai](https://claude.ai/) | ターミナルで `claude` コマンド | [claude.ai/code](https://claude.ai/code) |
| **インストール** | [claude.com/download](https://claude.com/download) からClaude Desktopを取得、または claude.ai / モバイルアプリからそのまま利用 | 不要（ブラウザだけ） | `npm install -g @anthropic-ai/claude-code` | 不要（ブラウザだけ） |
| **実行場所** | **自分のPC（Desktopアプリ）または Anthropicクラウド（Web/モバイル利用時の「リモートセッション」）** | Anthropicクラウド | **自分のPC（端末）** | Anthropic管理の隔離VM |
| **主な用途** | チーム業務の自動化（Slack/Drive/Notion連携・定期実行） | 個人の質問・調べもの | コーディング・ローカル開発 | ブラウザでコード作業（PR作成等） |
| **ローカルファイル操作** | **できる**（Desktop経由） | できない | **できる** | クローンしたリポジトリのみ |
| **対象ユーザー** | チーム（Team以上のプラン） | 個人ユーザー全般 | 開発者 | 開発者（PCを離れているとき等） |
| **課金区分（当初設計・現在は一時停止）** | **インタラクティブ**（サブスク通常枠） | **インタラクティブ**（サブスク通常枠） | 当初設計では対話=**インタラクティブ**／`claude -p`・SDK・GitHub Actions=**プログラマティック**（独立クレジット）。**現在は一時停止で全て従来枠** | 当初設計ではGitHub連携の自動実行は**プログラマティック**寄り。現在は一時停止 |

---

## 課金区分の分離（2026/6/15）は「一時停止」された

> **🚨 2026-06-17 更新**: この課金プール分離は **施行予定日（2026年6月15日）当日に Anthropic が公式に一時停止（pause）** しました（公式サポート記事冒頭 *"For now, nothing has changed."*）。**現在は『インタラクティブ／プログラマティック』の課金プール分離は行われておらず、すべて従来どおりサブスクリプション枠から消費**されます。慌てた対応は不要です。ただし白紙撤回ではなく、**形を変えて再開する可能性**があります（発効前に改めて告知予定）。詳細・最新状況は [Claude Agent SDK / claude -p 課金分離ガイド](/mdTechKnowledge/blog/claude-agent-sdk-billing-split/) を参照。以下は**当初発表されていた（現在は停止中の）設計**です。

当初の発表では、2026年6月15日より Claudeサブスクリプションの利用が **「インタラクティブ利用」** と **「プログラマティック利用」** の2つの課金プールに分かれる予定でした。どの入り口を使うかだけでなく、**「人が対話的に使うのか」「プログラムから自動で叩くのか」** で課金先が変わる——という設計です（**現在は一時停止中**）。

| 区分 | 何が該当するか | 課金先 |
|:---|:---|:---|
| **インタラクティブ利用** | claude.ai のチャット（Web/デスクトップ/モバイル）、ターミナルで**対話的に使う Claude Code**、Claude Cowork | **従来どおりサブスクリプションの通常枠**（変更なし） |
| **プログラマティック利用** | Claude Agent SDK、`claude -p`（非対話/パイプ実行）、Claude Code GitHub Actions、Agent SDK経由で認証するサードパーティアプリ | **独立した月次クレジットプール**（フルAPIレートで従量課金） |

プログラマティック利用向けの月次クレジットは **Pro=$20 / Max 5x=$100 / Max 20x=$200** で、ドル建て・Anthropic API標準価格で消費されます。**毎請求サイクルでリセットされ繰り越し不可**（未使用分は失効）です。

ポイント:
- 普段の使い方（ブラウザでのチャット、Cowork、ターミナルで対話しながらの Claude Code）は **これまでどおりサブスク枠**で、影響は基本ありません。
- 一方で **`claude -p` によるスクリプト実行、Agent SDK を使った自作ツール、GitHub Actions での自動レビュー/PR作成**などは、6/15以降 **別枠のクレジットから消費**されます。同じ Claude Code（端末）でも「対話か `claude -p` か」で課金先が分かれる点に注意。

> クレジット額・対象範囲・上限超過時の挙動など、課金分離の詳細は別記事で解説予定です。

---

## 1. Claude Cowork — チーム業務向けエージェント（Desktop / Web / モバイル）

**入り口（本体）**: Claude Desktop アプリの **Cowork タブ**（macOS / Windows）、**claude.ai（Web）**、**モバイルアプリ（iOS/Android）**（2026-07-07以降、後述の「リモートセッション」経由でWeb/モバイルもフル機能に）
**補助入口**: Slackコネクタ（Cowork内からSlackを参照／投稿）

Cowork は **Claude Desktop アプリに内蔵された3つのモード（Chat / Cowork / Code）の1つ**として登場し、ローカルファイル操作や Computer Use、Routines（定期実行）などを含むエージェント機能を備えます。Team 以上のプラン契約者が利用可能。当初はDesktop限定でしたが、2026年7月7日以降はWeb・モバイルからもアクセスできます（後述）。

```
[ あなたのPC (Claude Desktop) ]
         │
   Coworkタブ ─→ [Anthropicクラウド: 推論・Routines]
         │
         ├─→ ローカルファイル操作
         ├─→ [Slack] 連携（読み取り／投稿）
         ├─→ [Google Drive / Notion / GitHub 等]
         └─→ Computer Use（画面操作の自動化）
```

> **「Slack版Cowork」という独立アプリは存在しない**。Slackは Cowork の入口の1つ（コネクタ）で、本体は Desktop/Web/モバイル。Slack側からClaudeをメンションする `Claude for Slack` (Interactive App) は別アプリで、Coworkのフル機能（ローカルFS操作・Routines等）は持たない。
> **【2026-06-17時点の情報】** 当時は claude.ai（ブラウザ）は Cowork 非対応で Chat のみでしたが、**2026年7月7日以降は Web からも Cowork を利用可能**になっています（詳細は次項）。

### Coworkでチームで利用する例

Cowork は「チームの会話をその場で全員で見る」形ではなく、**共有データソース（Slack/Drive/Notion等）とRoutinesを通じて、チーム業務を分担・自動化する**形が中心です。

| 用途 | 具体例 |
|:---|:---|
| **会議の自動整理** | Google Calendarの予定を読み取り→終了後にSlack/Notionの共有先に議事サマリを自動投稿 |
| **デイリースタンドアップ補助** | 毎朝Routinesで前日のSlackチャンネル要約・GitHub PR/Issue状況を生成→チームチャンネルへ投稿 |
| **問い合わせ対応のドラフト** | 共有Slackチャンネルの質問を読み、過去のNotion FAQから回答ドラフトを生成→担当者がレビュー後に送信 |
| **週次レポート生成** | 共有ドライブの数字を集計→週末にレポート生成→担当者にDM／チャンネル投稿 |
| **コードレビューの下書き** | GitHub PRの差分を取得→レビューコメント案を生成→担当者がチームに投げる前にチェック |
| **議論の論点整理** | 長くなったSlackスレッドを Cowork で要約→「未決事項」「次のアクション」を抽出してピン留め |

ポイント:
- **個々のメンバーがそれぞれDesktop上でCoworkを実行**する。同一会話をリアルタイム共有するのではなく、**結果を共有先（Slack等）に出す**ことでチーム共有する
- **Routines** によって「人がいなくても定期的に走る」ため、チームの定型業務を肩代わりさせやすい
- **Slackコネクタ** はCoworkから「読み」「書き」両方ができるので、Slackをハブにして情報の入出力を集約できる

### 向いている使い方
- チーム共有リソース（Slack/Drive/Notion/GitHub）を横断した定型業務の自動化
- 議事録・週報・ステータスサマリの定期生成と共有チャンネルへの投稿
- Routinesによる無人実行（PCがオンのとき）

### 向かない使い方
- メンバー全員が同じ会話セッションをリアルタイム共有して議論する用途（個人セッションが基本）
- Team未満（Free/Pro個人）プランでの利用（Coworkは Team 以上）

### 【2026-07-07追記】Web・モバイルへの展開とリモートセッション

**Cowork が Web（claude.ai）/ iOS / Android へ展開**されました（Max プランからベータで数週間かけて順次ロールアウト、以降のプランへ拡大予定）。アクセスはモバイルの場合 Claude アプリのサイドバー、Web の場合 claude.ai から。

これに伴い、**「リモートセッション（Remote sessions）」**が導入されました。従来 Cowork はローカルPC上でのエージェント実行が前提でしたが、**セッションがクラウド側で継続**するようになり、次のことが可能になっています。

- **PCを閉じても作業が継続**: デスクで始めたタスクをスマホから進捗確認し、完成物をどのデバイスからでも受け取れる（クロスデバイス継続）
- **デバイス不要のスケジュール実行**: 端末がオンラインでなくても、指定時刻のタスクをクラウドで自律実行できる
- **承認が必要な場面はスマホに通知**: 判断が必要な場面でプッシュ通知が届き、応答後にセッションが再開する

> **旧記述との関係**: 上の早見表・本文で「入り口（本体）＝Desktop」としていたのは2026年6月時点の情報です。現在は**Web/モバイルもフル機能の入り口**であり、実行場所も「自分のPC」に限らず**Anthropicクラウド上（リモートセッション時）**になり得ます。

参考: [9to5Mac（2026-07-07）](https://9to5mac.com/2026/07/07/anthropic-expanding-claude-cowork-to-mobile-and-web-details-here/) ／ [Help Net Security（2026-07-08）](https://www.helpnetsecurity.com/2026/07/08/claude-cowork-phone-mobile-web/)

### 【2026-08-26追記】Cowork Built-in Browser（デスクトップアプリ専用の隔離ブラウザ）

**Cowork デスクトップアプリにビルトインブラウザが追加**されました。サイドパネルで Claude 専用の独立したブラウザを開き、Claude 自身がウェブサイトを**ナビゲート・読み込み・クリック・入力**できます。ユーザーのタブ・ブックマーク・パスワードは一切参照せず、銀行・メール・SSOサイトは既定で除外されます（Pro/Max/Teamは順次展開、Enterpriseは即日利用可）。

これは上記のWeb/モバイル展開（ブラウザからCoworkにアクセスする話）とは別の機能で、**Coworkデスクトップアプリの中にClaude専用ブラウザが組み込まれた**という違いです。詳細は [Claude Cowork アップデートまとめ](/mdTechKnowledge/blog/claude-cowork-updates/) を参照してください。

---

## 2. ブラウザ（claude.ai） — もっとも手軽な入り口

**入り口**: [https://claude.ai/](https://claude.ai/) にログインしてチャット

最も多くの人が最初に触れる形態です。Webブラウザだけあれば動き、インストールも不要。

```
[ユーザー端末] → HTTPS → [claude.ai] → [Anthropicクラウド]
```

### 向いている使い方
- 普段の質問・調べもの
- 文章・メールの下書き
- 画像やファイルをアップロードして内容を聞く
- カスタムコネクタ経由で Notion / GitHub などのSaaSと連携

### 向かない使い方
- 自分のPC内のファイルを直接編集させる（できません）
- 社内ネットワーク内のサーバーに接続させる（Anthropicクラウドからは到達不可）

---

## 3. Claude Code（端末） — 開発者の本命

**入り口**: ターミナルで `claude` コマンド（インストールが必要）

Claude をコマンドラインから使う開発者向けツールです。**処理は自分のPC上で動き**、Claude にローカルファイルを読ませたり編集させたりできます。

```
[ターミナル] → [自分のPC上の claude プロセス] → ローカルファイル操作
                       ↓ HTTPS（推論のみ）
                  [Anthropic API]
```

> **課金の注意（当初設計・現在は一時停止）**: 当初設計では、同じ端末の Claude Code でも対話分はサブスク通常枠、`claude -p`（非対話実行）は別枠のプログラマティック・クレジットから消費——とされていました。**ただし 2026-06-15 に一時停止され、現在は両方とも従来どおりサブスク枠**です。詳しくは上記「課金区分の分離（2026/6/15）は『一時停止』された」を参照。

### 向いている使い方
- リポジトリ内のコードを読んでバグ修正・新機能追加
- 大規模なリファクタリング
- 社内VPN内のAPIや `localhost` ツールへの接続
- 認証情報をAnthropic側に置きたくないケース

### 向かない使い方
- PCを持っていない／Slackやブラウザだけで完結したい場面
- チーム全員で同じセッションを共有したい場面（個人端末ごとの利用が前提）

---

## 4. Claude Code Web — ブラウザで動かす Claude Code

**入り口**: [https://claude.ai/code](https://claude.ai/code)

Claude Code を **ブラウザから動かせる** バージョン。ただし処理は自分のPCではなく、**Anthropic が用意した隔離VM（サンドボックス）**で動きます。

```
[ユーザーブラウザ] → [claude.ai/code UI] → [隔離VM（Claude Code実行）]
                                              ↓ HTTPS
                                          [GitHub等]
```

GitHub と連携し、リポジトリをクローンしてコード編集や PR 作成ができます。**自分のPCに何もインストールせず、コードを触れる**のが大きな利点です。

> **課金の注意（当初設計・現在は一時停止）**: 当初設計では GitHub Actions などプログラムから自動実行するエージェントは別枠のプログラマティック・クレジットから消費——とされていましたが、**2026-06-15 に一時停止され、現在は従来どおりサブスク枠**です。詳しくは上記「課金区分の分離（2026/6/15）は『一時停止』された」を参照。

### 向いている使い方
- 外出先・タブレット・Chromebook など、PCに開発環境がない状況
- 「リポジトリの Issue に従ってPRを作る」などの隔離された自動作業
- 複数の作業を並行に走らせたい

### 向かない使い方
- 社内ネットワーク内のサーバーへの接続（隔離VMからは到達不可）
- 自分のPCのローカルファイルを直接触る作業

---

## アクセスURL一覧

| 入り口 | URL／コマンド |
|:---|:---|
| Claude Cowork（Desktop） | Claude Desktop を [https://claude.com/download](https://claude.com/download) から取得 → 起動後 **Cowork タブ**を選択（Team以上） |
| Claude Cowork（Web、2026-07-07〜） | [https://claude.ai/](https://claude.ai/) からCoworkにアクセス（Max先行ロールアウト） |
| Claude Cowork（モバイル、2026-07-07〜） | App Store / Google Play の Claude 公式アプリ（フル機能のリモートセッション対応） |
| Claude for Slack（別アプリ） | [https://claude.com/claude-for-slack](https://claude.com/claude-for-slack) — Coworkのフル機能ではない |
| ブラウザ（Chatのみの利用） | [https://claude.ai/](https://claude.ai/)（同じURLからCoworkにも遷移可能、2026-07-07以降） |
| Claude Code（端末） | `npm install -g @anthropic-ai/claude-code` → `claude` コマンド |
| Claude Code Web | [https://claude.ai/code](https://claude.ai/code) または [https://code.claude.com/](https://code.claude.com/) |
| Anthropic Console（API管理） | [https://console.anthropic.com/](https://console.anthropic.com/) |

---

## どれを使えばよい？ 簡易フローチャート

```
┌─ 何をしたい？
│
├─ チームでSlack/Drive/Notion等を横断した業務を自動化したい
│     → Claude Cowork（Desktop）+ Slack/各種コネクタ
│       Routinesで定期実行も可
│
├─ 個人でちょっと質問したい・調べたい
│     → ブラウザ（claude.ai）
│
├─ コードを書きたい
│     │
│     ├─ 自分のPCのファイルを編集したい
│     │     → Claude Code（端末）
│     │
│     └─ ブラウザだけで完結させたい／PCがない
│           → Claude Code Web
│
└─ 社内ネットワーク内のサーバーに繋ぎたい
      → Claude Code（端末）一択
        （ブラウザ系・Web系はAnthropicクラウドから繋がるため到達不可）
```

---

## 実行場所のイメージ図

「処理が実際にどこで動いているか」を理解すると、向き不向きが直感的にわかります。

```
[ あなたのPC ]
  ├─ Claude Code（端末・CLI）────┐
  │                              │
  └─ Claude Desktop              │  推論
       └─ Cowork タブ ───────────┤───→ [ Anthropic API ]
            ├─→ ローカルFS       │
            ├─→ Slack/Drive/Notion等
            └─→ Computer Use     │
                                 │
[ ブラウザ／モバイル ]           │
  ├─ claude.ai（Chat）───────────┤
  ├─ claude.ai（Cowork・2026-07〜）┤　← クラウド側で継続実行（リモートセッション）
  ├─ モバイルアプリ（Cowork）─────┤
  │                              │
  └─ claude.ai/code ──→ [Anthropic管理 隔離VM]
                                 │
                                 └─→ [外部MCP/GitHub等]
```

ポイント:
- **Claude Code（端末）と Claude Cowork（Desktop）は「あなたのPC」上で動く**。ローカルファイルや社内ネットワークに自然にアクセスできる理由はこれ。
- **ブラウザ系（claude.ai Chat / claude.ai/code）と Cowork のリモートセッション（Web/モバイル利用時）は Anthropic 側のサーバー上で動く**。便利だが、ローカル資源や社内ネットワークには直接届かない。

---

## 【2026-10-30追記】新しい入口の候補: Claude Duet（別アプリ・リサーチプレビュー）

2026年10月21日、Anthropic は **Claude Duet** のリサーチプレビューを始めました（Pro/Max 向け）。上の4つの入口とは**別の、独立したアプリ**で、Claude が「先に動く」エージェントとして働きます。

- **提供形態**: iOS・Android のスタンドアロンアプリと claude.ai。主要な Claude アプリとは別です。**ウェイトリスト制で、まず米国の Pro/Max から**。Pro/Max のプランに含まれ、利用上限もプランと共有します。モデルは Claude Opus 5.5 が中心です。
- **使い方**: 朝に、接続したアプリの要点をまとめた短いブリーフが届きます。数時間おきに接続アカウントを確認し、注意が必要なときだけメッセージします（通知の内容と頻度は設定可）。作業は専用のブラウザを持つ仮想マシンで動くため、PC やスマホを起動しておく必要はありません。会話は1本のスレッド（文字または音声）で、Claude アカウントのメモリ・スキル・接続済みアプリを引き継ぎます。
- **承認**: 下書きや準備は自動で進めますが、**メッセージの送信・支払い・書類への署名・削除は事前に確認を求めます**。有価証券の売買や口座間の資金移動など、承認があっても許可されない操作もあります。購入は Stripe の Link の仮想カードで行われます。
- **安全性**: パスワードやサインイン用トークンをエージェントが直接見ない設計で、行動の承認には auto mode の分類器を使うとされています。10月23日にも安全性・プライバシー・セキュリティの更新が出ています。
- **限界（公式の記載）**: スレッドの読み違いや緊急度の誤判定があり得ます。チケット予約のような私的な用事は苦手で、ブラウザの画面を見せることはまだできません。バックグラウンドの確認や大きな作業（財務モデルやスライドなど）は、プランの利用上限を消費します。

使い分けの目安としては、**自分から指示して進める作業は Cowork・Claude Code、予定や連絡の見張りを任せたい個人用途は Duet**、という位置づけです。Duet は研究プレビューで対象も限られるため、本記事の4系統の早見表には加えていません。

詳しい仕組み・承認と安全性・使い分けは [Claude Duet 完全ガイド](/mdTechKnowledge/blog/claude-duet-guide/) にまとめています。

出典: [Claude Duet（claude.com）](https://claude.com/resources/articles/claude-duet) ／ [Claude apps リリースノート（2026-10-21）](https://support.claude.com/en/articles/12138966-release-notes)

---

## 【2026-11-13追記】会社が配備する Claude Desktop（3P）は、Chat と Cowork が1つの画面に

本記事の4つの入口は、Claude 本体（claude.ai のアカウント）で使う場合の整理です。これとは別に、**サードパーティ基盤向けに会社が配備する Claude Desktop（Desktop 3P）**では、**Unified Claude**（Chat と Cowork を1つにした画面）が**既定でオン**になる日程が公式ドキュメントに明記されています。

- **何が変わるか**: ホーム画面のメッセージ欄に入力すると、Cowork を動かせる端末では、送ったメッセージが **Cowork セッション**として始まります（bash 実行・サブエージェント・スケジュールタスクを含む）。VM を起動できない端末では、Chat の会話として始まります。**Chat 単独の体験はなくなります**。Code は別のままです。
- **日程**: 管理者向けの公式ドキュメントによると、**2026年11月10日 12:00 PM（太平洋時間）以降に起動した現行バージョン**の Claude Desktop は、未設定の `desktopHome` を `standard` として読み、**既定でオン**です。
- **自分が使うとき**: 会社配備の Desktop 3P を使っている人は、Chat と Cowork を選ぶ画面がなくなり、**最初から Cowork の権限（ファイル操作など）で動く**点が変わります。**個人の claude.ai アカウントで使う通常の Desktop や、ブラウザ（claude.ai）の使い方は、この記述の対象ではありません**。
- **管理者の注意**: この既定は `chatTabEnabled`・`coworkTabEnabled` などが `false` でも適用され、**Cowork を無効にしていた環境でも Cowork がオンになります**。制限するなら `disabledBuiltinTools` や `builtinToolPolicy` を使います。

設定項目と移行の詳細は [Claude Cowork アップデート](/mdTechKnowledge/blog/claude-cowork-updates/) の同日追記にまとめています。

出典: [Unified Claude in Claude Desktop on 3P（claude.com ドキュメント）](https://claude.com/docs/third-party/claude-desktop/unified-claude)

---

## 【2026-12-19追記】腕からの入り口: Claude for Apple Watch

2026年12月1日に、**Apple Watch 版**が使えるようになりました。上の早見表の4系統を置き換えるものではなく、**音声で話しかける手元の入口**です。

| 項目 | 内容（公式ヘルプ） |
|---|---|
| 対象プラン | **全プラン**（Free / Pro / Max / Ultra / Team / Enterprise）。Enterprise は提供開始時点で既定オフで、Owner が有効にする |
| 必要なもの | **watchOS 26 以降**の Apple Watch と、最新版の Claude for iOS が入ったペアリング済みの iPhone |
| 使い方 | 音声の会話。新しい会話か、最近のチャットを選ぶ。ツールの実行は、腕の上のカードで許可・拒否する |
| iPhone との関係 | 設定後は Wi-Fi かセルラーで iPhone が近くになくても使える。**約14日ごと**に、サインインし直すため iPhone を近づける |
| 読めるもの | 設定に応じて位置情報・カレンダー・リマインダーを読める。**予定やリマインダーの作成・変更はできない**。Team と Enterprise では位置情報は使えない |
| 使えない組織 | HIPAA を有効にしている、CMEK を使う、FERPA 向けの設定、Chat をオフ、Claude Mobile をブロックしている組織。Claude for Intune でも使えない |

出典: [Use Claude for Apple Watch（ヘルプ）](https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch) ／ [Claude is now available on Apple Watch（2026-12-01）](https://claude.com/changelog)

---

## まとめ

| 入り口 | 一言で言うと |
|:---|:---|
| **Claude Cowork** | 「Desktop / Web / モバイルで動く、チーム業務自動化エージェント」（2026-07-07以降Web/モバイルもフル対応、Slackは入口の1つ） |
| **ブラウザ** | 「最も手軽な、個人用 Claude」（Chat中心だが、Coworkへのアクセスも可能に） |
| **Claude Code（端末）** | 「自分のPC上で動く、開発者向け Claude」 |
| **Claude Code Web** | 「ブラウザで動かす、サンドボックス版 Claude Code」 |

迷ったら:
- 開発者なら **Claude Code（端末）** を1つ入れておく
- それ以外の用途は **ブラウザ（claude.ai）** で十分
- チーム共有が必要になったら **Claude Cowork** を追加
- PCを離れているときに使いたければ **Claude Code Web**

---

## 参考資料

- [Claude — Anthropic](https://claude.ai/)
- [Claude Code Docs](https://code.claude.com/)
- [MCPサーバーとClaudeの接続パターン解説](/mdTechKnowledge/blog/mcp-claude-connection-patterns/)
- [【重要Tips】Claude Codeの実行場所はどこ？](/mdTechKnowledge/blog/claude-code-execution-environments/)
- [Claude subscriptions get separate budgets for programmatic use — The Decoder](https://the-decoder.com/claude-subscriptions-get-separate-budgets-for-programmatic-use-billed-at-full-api-prices/)
- [Anthropic's June 15 Billing Split — ChatForest](https://chatforest.com/reviews/anthropic-claude-agent-sdk-billing-split-june-15-2026-credit-pool-developer-guide/)

---

*本記事は2026年6月時点の情報に基づいています。各サービスのURL・機能・課金区分は予告なく変更される可能性があります。*
