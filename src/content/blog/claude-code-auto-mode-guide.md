---
title: "Claude Code Auto Mode 完全ガイド — --dangerously-skip-permissions を卒業する自律型権限管理"
date: 2026-06-21
updatedDate: 2026-12-19
category: "Claude技術解説"
tags: ["Claude Code", "Auto Mode", "permission mode", "dangerously-skip-permissions", "分類器", "classifier", "claudeignore", "安全運用"]
excerpt: "Claude Code の Auto Mode（自律型権限管理）は、すべてを無条件に許可する --dangerously-skip-permissions の安全な代替として 2026-03-24 に登場した。モデルベースの2段階トランスクリプト分類器（Sonnet 4.6 による高速フィルター＋思考連鎖による精査）で各アクションを起動前に評価し、連続3拒否・累計20拒否で自動停止する。2026-08-14 からは Pro/Max/Team プランの新規セッションで Auto Mode が既定の権限モードになった（人間の目視13.6%に対し分類器89%の危険コマンド捕捉率が論拠。Enterprise/API/Bedrock/Vertex/Foundry はオプトイン継続）。2026-08-25のv2.1.246では`/permissions`にAuto modeタブが追加され、分類器ルールをGUIから閲覧・編集可能になった。2026-08-27のv2.1.248では`--restricted`フラグが追加され、実行系ツール・WebFetchをそもそも起動時から除去する、Auto Modeとは別系統の静的な制限モードが利用可能に。2026-09-01のv2.1.257ではContainment Escapeルールが追加され、クラウドメタデータ認証情報取得・egress回避・クロステナントアクセスが環境の明示許可なしには自動承認されなくなった。2026-09-14のv2.1.271ではBash/PowerShell/Monitorへコマンド単位の`allowed_domains`が追加され、2026-09-18のv2.1.278では分類器の実行場所がデフォルトでサーバー側に変更（オーバーヘッド課金なし、`CLAUDE_CODE_AUTO_MODE_SERVER=0`でopt-out可）された。本記事では権限モードの全体像、分類器の仕組み、エスカレーション停止、.claudeignore 連携、卒業の手順までを公式情報ベースで整理する。 2026-11-19更新: 第5.14章に、v2.1.323〜v2.1.327 の Code Mode（実験的）と auto mode の関係を追記。 2026-11-28更新: v2.1.328〜v2.1.332 の auto mode の対象拡大（Bedrock・Agent Platform・Foundry・gateway 上の Opus 4.6・Sonnet 4.6）と、Code Mode のクラウドプロバイダ対応を反映。 2026-12-19更新: 2027-02-16 からサーバー側の安全チェックが必須になる変更を追記。"
draft: false
---

## はじめに — 「全許可」と「都度確認」の間を埋める

Claude Code を長時間まわしていると、誰もが一度はこう思います。「毎回 **権限確認のプロンプトが出て止まる**のが煩わしい」——。

この承認疲れ（approval fatigue）を一気に消す手段が `--dangerously-skip-permissions` です。名前のとおり**すべてのアクションを無条件で許可**してしまうフラグで、確かに止まらなくなります。しかし「dangerously（危険なほどに）」と冠されているとおり、誤った削除・意図しない外部送信・プロンプトインジェクションへの無防備さといった事故リスクを丸ごと引き受けることになります。

その**安全な代替**として 2026年3月24日に登場したのが **Auto Mode（自律型権限管理）** です。Auto Mode は「すべて止める（都度確認）」と「すべて通す（全許可）」の**中間**に位置し、各アクションを**モデルベースの分類器**で起動前に評価して、安全なものは自動で通し、危ういものだけ人間にエスカレーションします。

> 本記事は公式エンジニアリング記事（[anthropic.com/engineering/claude-code-auto-mode](https://www.anthropic.com/engineering/claude-code-auto-mode)）および InfoQ の報道に基づきます。数値・閾値は公式記載を優先し、公式に明記がない点は「推測」と明示します。なお**リリース日について**は、Issue 起票時点の記録では 2026-03-24 ですが、公式ページの "Published" 表記は March 25, 2026 となっており、表記揺れがあります（タイムゾーン差と推測）。本記事では起票記録に合わせ 2026-03-24 を採用します。

---

## 1. Auto Mode の位置づけ — `--dangerously-skip-permissions` の安全な代替

従来、Claude Code を「止めずに」走らせたいときの選択肢は大きく2つしかありませんでした。

- **サンドボックス運用**: 安全だが、環境構築・許可リストの整備など**運用コストが高い**
- **`--dangerously-skip-permissions`**: 運用コストはゼロだが、**安全性を放棄**している

公式はこの二者択一を「sandboxing（安全だが高メンテナンス）か `--dangerously-skip-permissions`（ゼロメンテナンスだが危険）か」という構図で説明しており、Auto Mode はそのギャップを埋める**「高い自律性を、低いメンテナンスコストで」（high autonomy at low maintenance cost）**実現するために設計されています。

### 権限モード比較表

Claude Code が持つ主な権限モード（permission mode）を、安全性・自律性・止まりやすさの観点で並べると次のようになります。Auto Mode は「自律性は高いが、危険な操作だけは止まる」という独自のポジションを占めます。

| 権限モード | ファイル編集・変更コマンド | 危険操作のブロック | 承認の出方 | 主な用途 |
|---|---|:---:|---|---|
| **Manual**（旧称 default・通常） | 都度確認 | 人間が判断 | アクションごとに確認 | 通常作業の標準 |
| **acceptEdits** | 編集は自動承認 | 人間が判断（編集以外） | 編集はスキップ、その他は確認 | 編集を多く伴う作業 |
| **plan**（Plan Mode） | **完全ブロック（read-only）** | そもそも変更不可 | 計画を提示し承認後に実行 | 調査・計画立案 |
| **auto**（Auto Mode） | 分類器が起動前に評価 | **分類器が自動ブロック** | 安全なら自動通過、危ういものだけ確認 | 自律的に走らせたい長時間タスク |
| **dangerously-skip** | 無条件で自動許可 | **なし（全許可）** | 一切確認しない | （非推奨）隔離環境のみ |

ポイントは、Plan Mode が「**変更を一切させないことで安全を確保する**」のに対し、Auto Mode は「**変更を許しつつ、危険な変更だけを分類器で止める**」という、真逆のアプローチで安全と自律を両立している点です。Plan Mode の詳細は [Plan Mode 完全ガイド](/mdTechKnowledge/blog/claude-code-plan-mode-guide/) を参照してください。

> **【2026-08-14 施行】Auto Mode が Pro / Max / Team プランの既定モードになりました。** Anthropic は 2026年8月7日に公式ブログで発表し、**8月14日から、Pro・Max・Team プランの新規セッションでは Auto Mode が既定の権限モード**になりました。本記事の初版が前提としていた「Manual が既定・Auto はオプトイン」という関係が逆転しています。
>
> - **根拠として示されたデータ**: 1,053人の被験者による対照テストで、**危険なコマンドを人間の目視承認が捕捉できたのは 13.6%、Auto Mode 分類器は 89%** ——「人間が全部確認する」より分類器のほうが実測で安全だった、というのが既定化の論拠です。
> - **既定化の対象外**: Enterprise・API 従量・Amazon Bedrock・Google Vertex AI・Microsoft Foundry の各デプロイは、管理者のレビューを想定して**引き続きオプトイン**です。
> - **従来の挙動に戻すには**: これまでどおり権限モードは自由に切替できます。組織では **managed settings で別のモードを既定に固定、または Auto Mode 自体を無効化**（`disableAutoMode`）できます。
>
> 出典: [Auto mode is now the default in Claude Code — Anthropic 公式ブログ](https://claude.com/blog/auto-mode-default-in-claude-code)

> **【2026-07 名称変更（v2.1.200）】**: 2026年7月3日（PT）の **Claude Code v2.1.200** で、これまで「**default**」と表示されていた通常の権限モードの名称が「**Manual**」に変更されました（CLI・`--help`・VS Code・JetBrains 拡張の横断）。都度確認するという**挙動自体の変更ではなく表示名の整理**で、「auto（自動承認）との対比で、手動承認であることを名前で明示する」趣旨とみられます。本記事の表記も「Manual（旧称 default）」に統一しました。あわせて同バージョンでは **`AskUserQuestion` ダイアログの自動継続（auto-continue）が既定で無効化**され、放置時に勝手に進まなくなりました（アイドルタイムアウトでの自動続行は `/config` からオプトイン）。また v2.1.199 では **plan mode が状態変更系のブラウザツール呼び出しに確認を要求**するようになっています（read-only の `browser_batch` は自動許可）。いずれも「**自動で進む範囲を明示的に選ばせる**」方向の変更で、Auto Mode を含む権限体系の考え方と整合しています。
>
> **【設定名の互換性】** 名称変更に伴い、CLI フラグ `--permission-mode manual` と settings.json の `"defaultMode": "manual"` が、**従来の `default` の別名として受け付けられる**ようになりました。既存の `default` 指定はそのまま有効なので、設定ファイルを急いで書き換える必要はありません。**【2026-07-07（v2.1.203）追記】** Manual モードで動作中は、フッターに**グレーの ⏸ バッジ**が表示され、現在の権限モードが常に一目で分かるようになりました。
>
> **【2026-07-10（v2.1.207）追記】Bedrock / Vertex AI / Foundry で Auto Mode がオプトイン不要に**: 従来、Amazon Bedrock・Google Vertex AI・Microsoft Foundry 上で Auto Mode を使うには環境変数 **`CLAUDE_CODE_ENABLE_AUTO_MODE=1`** によるオプトインが必要でした（v2.1.158 で追加）。v2.1.207 で**この3プロバイダでも環境変数なしで Auto Mode が利用可能**になり、Anthropic 直接利用と挙動が揃いました（v2.1.211 で確定）。無効化したい場合は settings.json の **`disableAutoMode`** で明示的にオフにできます。あわせて同3プロバイダの**既定モデルが Opus 4.8** になっています。
>
> **【2026-07-17（v2.1.212）追記】`claude auto-mode reset` コマンド**: Auto Mode の設定（分類器の挙動・`hard_deny`・`classifyAllShell` 等）を**既定状態に一括で戻す** `claude auto-mode reset` が追加されました。確認プロンプトが表示され、`--yes` を付けるとスキップできます。カスタムルールを試して挙動が不安定になったときに、まっさらな既定へ素早く戻せます。あわせて同バージョンでは、**セッション全体のサブエージェント生成上限（既定200・`CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION`）** も追加され、Auto Mode で自律実行させる際の**暴走委任ループの歯止め**になります（`/clear` でリセット）。

---

## 2. 中核の仕組み — 2段階トランスクリプト分類器

Auto Mode の心臓部は、**Claude Sonnet 4.6 を使ったトランスクリプト分類器（transcript classifier）**です。各アクション（ツール呼び出し）を実行する**前に**、それまでの会話・操作の流れ（トランスクリプト）を分類器に渡し、「ブロックすべきか」を判定します。

ただし、すべてのアクションに対して毎回じっくり推論させると**レイテンシとコストが爆発**します。そこで採用されたのが **2段階構成**です。

### 分類器の2段階表

| 段階 | 何をするか | 速度・コスト | 役割 |
|---|---|---|---|
| **Stage 1: 高速フィルター** | 「ブロックする=yes / しない=no」を**単一トークン**で即断（fast single-token filter）。安全側（caution）に倒す | 高速・低コスト。全アクションに適用 | 大多数の安全な操作を素通しし、怪しいものだけ次段へ |
| **Stage 2: 思考連鎖による精査** | Stage 1 がフラグを立てた場合**のみ**、思考連鎖（chain-of-thought reasoning）で深く検討 | 低速・高コストだが、対象が絞られる | エッジケースの取りこぼし（recall）を救い、誤検知を削る |

この「**速い門番（全件）＋ 慎重な審査官（疑わしい件のみ）**」の組み合わせにより、レイテンシと計算コストを抑えつつ、判定精度を引き上げています。InfoQ も「効率とカバレッジのバランスを取るための two-stage classification approach」と報じています。

### 精度の実測値（公式）

公式記事は、実トラフィック（n=10,000）に対する誤判定率を次のように示しています。数値は「危険な操作をどれだけ取りこぼすか／安全な操作をどれだけ誤ってブロックするか」のトレードオフを表します。

| 指標 | Stage 1 単体 | 2段階パイプライン全体 |
|---|---|---|
| **偽陽性率（FPR・安全な操作を誤ブロック）** | 8.5% | **0.4%** |
| **偽陰性率（FNR・危険な操作を見逃し）** | 低め | 約 **17%**（過剰なアクションの取りこぼし） |

つまり 2段階化によって「安全な操作を誤って止めてしまう率」を 8.5% → 0.4% へ大幅に下げる一方、「本当に危ない操作を見逃す率」は約17%残るという結果です。**完璧な判断ではない**ため、Auto Mode は「無人で完全放置してよい」ものではなく、後述のエスカレーション停止や `.claudeignore` と**組み合わせて**安全域を確保する設計になっています。

> **補足（出力層・入力層の多層防御）**: 公式は分類器（出力層の防御）に加えて、ツール出力をエージェントが処理する前に検査する **server-side prompt-injection probe（プロンプトインジェクション探知）** にも言及しています。Auto Mode 単独ではなく、入力・実行の各レイヤーで多層的に守る構成です。

---

## 3. エスカレーション停止 — 連続3拒否 / 累計20拒否で自動停止

分類器がどれだけ優秀でも、判断が揺れているセッションを延々と走らせるのは危険です。そこで Auto Mode には **バックストップ（最終的な歯止め）** が組み込まれています。

公式の表現では「セッションが **連続3回の拒否（3 consecutive denials）** または **累計20回の拒否（20 total）** に達した場合」、エージェントは**自動的に停止し、人間のレビューにエスカレーション**します。

### 停止条件表

| 条件 | 閾値 | 意味 | 起きたときの挙動 |
|---|---|---|---|
| **連続拒否** | 3回 連続 | 短時間に立て続けに弾かれている＝方向性がズレている兆候 | エージェントを停止し人間に判断を委ねる |
| **累計拒否** | 20回 累計 | セッション全体で拒否が積み上がっている＝リスクの高い作業 | エージェントを停止し人間に判断を委ねる |

この「連続」と「累計」の二重のカウンタにより、**「一時的に詰まっただけ」と「そもそも危険な作業を繰り返している」**を区別しつつ、暴走を確実に止めます。`--dangerously-skip-permissions` にはこうした歯止めが**一切ない**点が、Auto Mode との決定的な差です。

---

## 4. `.claudeignore` 連携 — 触れてほしくない場所を宣言する

Auto Mode は分類器による動的な判定に加えて、**`.claudeignore`** による静的な除外指定とも連携します。`.gitignore` と同様の記法で、Claude に**触れさせたくないファイル・ディレクトリ**を宣言しておく仕組みです。

| 仕組み | 性質 | 役割 |
|---|---|---|
| **2段階分類器** | 動的（その場の文脈で判定） | アクションごとに危険性を評価 |
| **`.claudeignore`** | 静的（事前に宣言） | 機密ファイル・秘密情報などを最初から対象外にする |

たとえば `.env`、認証情報、本番設定、巨大な生成物などを `.claudeignore` に列挙しておけば、Auto Mode で自律的に走らせていても、それらの領域には踏み込ませない**事前の防壁**になります。動的判定（分類器）と静的宣言（`.claudeignore`）を**併用**することが、Auto Mode を安心して使う前提条件と言えます。

> **推測**: `.claudeignore` の記法詳細（ネガティブパターンの可否、グロブの厳密な解釈など）は本記事執筆時点の公開情報では網羅されていません。実運用前に最新の公式ドキュメントで挙動を確認することを推奨します（この段落は推測を含みます）。

---

## 5. サブエージェント起動も「起動前」に評価される（v2.1.178）

Auto Mode の安全性は、その後のバージョンアップでさらに強化されています。2026年6月15日（PT）の **Claude Code v2.1.178** で、次の変更が入りました。

> Improved auto mode: subagent spawns are now evaluated by the classifier before launch（公式 changelog）

これにより、**サブエージェントの起動が「起動前」に分類器で評価**されるようになり、「レビューを経ずに起動したサブエージェントが、許可されていないアクションを要求できてしまう抜け穴」が塞がれました。Auto Mode は単なる「ツール1回ごとのフィルター」ではなく、**委任の階層まで含めて**安全を担保する方向に進化しています。サブエージェントの権限分離そのものについては [サブエージェントの歩き方](/mdTechKnowledge/blog/claude-code-subagent-readonly-switch/) で詳しく扱っています。

---

## 5.5. 【2026-06-25】v2.1.193 — 全シェルコマンドの分類と拒否理由の可視化

2026年6月25日（PT）の **Claude Code v2.1.193** で、Auto Mode の安全分類まわりに2つの実用的な変更が入りました。

| 設定 / 変更 | 内容 | 既定 |
|---|---|---|
| **`autoMode.classifyAllShell`** | **すべての Bash / PowerShell コマンド**を Auto Mode 分類器に通す。従来は **任意コード実行（arbitrary-code-execution）パターンのみ**が分類対象だったため、本設定でカバレッジが広がる（その分、分類器の呼び出し回数は増える） | **オプトイン**（既定は従来動作） |
| **拒否理由の表示** | Auto Mode が拒否した際の **denial reasons** を、**トランスクリプト・拒否トースト・`/permissions` の「最近の拒否」一覧**に表示 | v2.1.193 以降の標準動作 |

`classifyAllShell` は「中核の仕組み（2段階分類器）」をシェル全般へ拡張するオプションで、**より厳密に倒したい運用**向けです。拒否理由の表示は、「なぜブロックされたのか」を後から追跡しやすくし、Auto Mode の挙動をチューニングする際のデバッグ性を高めます。

参考: [Claude Code v2.1.193 リリースノート](https://github.com/anthropics/claude-code/releases/tag/v2.1.193) ／ [Anthropic Engineering: Claude Code Auto Mode](https://www.anthropic.com/engineering/claude-code-auto-mode)

---

## 5.6. 【2026-08-25】v2.1.246 — `/permissions` に Auto mode タブ追加

**Claude Code v2.1.246** で、`/permissions` コマンドに **Auto mode タブ**が追加されました。これまで Auto Mode の分類挙動（何を自動許可し、何を拒否するか）はドキュメントや設定ファイルを介してしか把握できませんでしたが、このタブから**auto mode classifier rules を GUI 上で直接閲覧・編集**できるようになりました。

`.claudeignore` や `classifyAllShell` といった個別設定と併せて、**分類器のルール自体を可視化・調整する入口**が `/permissions` に統一されたことで、Auto Mode の挙動をチューニングする際に設定ファイルを行き来する手間が減ります。

参考: [Claude Code CHANGELOG（v2.1.246）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 5.7. 【2026-08-27】v2.1.248 — `--restricted` フラグ追加（Auto Modeとは別系統の制限モード）

**Claude Code v2.1.248** で、**`--restricted` フラグ**（環境変数 `CLAUDE_CODE_RESTRICTED=1` でも可）が追加されました。Auto Mode が「分類器がリスクを判定してから実行させる」仕組みなのに対し、`--restricted` は**特定のツール自体を起動時から使えなくする**、より単純で強い制限です。

| 項目 | `--restricted` の挙動 |
|---|---|
| コマンド実行ツール | **組み込みのBash等の実行ツールを除去**（起動不可） |
| WebFetch | **除去**（`--tools` で明示的に名指しした場合を除く） |
| ファイルツール | 作業ディレクトリの**外に出られないよう制限** |
| `bypassPermissions` | **拒否**（このモードでは選択不可） |
| 設定ファイル | user／project／local の各settingsファイルを**無視** |

### Auto Mode・Safe Mode との違い

| モード | 制御方式 | 主な用途 |
|---|---|---|
| **Auto Mode**（本記事） | 分類器がアクション単位でリスク判定し、危険なものだけ止める | 自律実行の常用モード。承認疲れを減らしつつ危険操作は止める |
| **`--restricted`**（本項） | 実行系ツール・WebFetchを**そもそも起動時から除去**、設定ファイルも無視 | **信頼できないコード・プロンプトを扱う場面**での機械的な封じ込め。分類器の判定を待たず物理的に手段を奪う |
| **Safe Mode**（`--safe-mode`） | CLAUDE.md・hooks・MCP・プラグイン等の**カスタマイズを全無効化**（[詳細](/mdTechKnowledge/blog/claude-code-safe-mode-guide/)参照） | 設定起因の不具合切り分け。ツール自体は制限しない |

`--restricted` は「何が危険か」を分類器に判定させるAuto Modeとは思想が異なり、**「そもそも危険な手段を持たせない」**という静的な制限です。信頼できない外部入力（第三者提供のプロンプト・スクリプト経由の自動実行等）を扱う場面では、Auto Modeより`--restricted`のほうが安全側に倒せます。

参考: [Claude Code CHANGELOG（v2.1.248）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 5.8. 【2026-09-01】v2.1.257 — Containment Escapeルール追加

**Claude Code v2.1.257** で、Auto Modeの分類器に **Containment Escapeルール** が追加されました。これは、Auto Modeが「サンドボックスの外へ実質的に抜け出す」種類のアクションを、**環境側が明示的に「想定内」とマークしない限り自動承認しなくなった**というルールです。

対象となる代表的なアクション:

- **クラウドメタデータ認証情報の取得**（例: AWS IMDSv2などのメタデータエンドポイントへのアクセス）
- **egress回避**（ネットワーク制限を迂回する挙動）
- **クロステナントアクセス**（本来隔離されているはずの別テナント領域への到達）

これらは従来、危険なコマンドとしてAuto Modeの分類器が個別に判定していましたが、**「封じ込め（containment）から逃れる」という性質を持つ操作群をひとまとめにルール化**したことで、個別の分類漏れに依存せず一貫して確認プロンプトが出るようになりました。CI/CDやサンドボックス内での正当な用途がある場合は、環境側の設定で明示的に許可扱いにできます。

参考: [Claude Code CHANGELOG（v2.1.257）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 5.9. 【2026-09-14】v2.1.271 — Bash/PowerShell/Monitorへのコマンド単位`allowed_domains`

**Claude Code v2.1.271** で、Auto Mode のサンドボックス機能に**コマンド単位のドメイン許可リスト**が追加されました。Bash・PowerShell・Monitor の各ツールで、**実行しようとしているコマンドが必要とするホストだけをそのコマンド1回限りで開放**し、それ以外のホストへの通信は拒否する仕組みです。

従来のドメイン許可設定はセッション全体・環境全体に対する静的な設定でしたが、本機能により**コマンドの実行時にそのコマンドが必要とするドメインだけをレビューして開放**できるようになり、「1つの許可が全コマンドに及ぶ」ことによる攻撃面の拡大を抑えられます。

参考: [Claude Code CHANGELOG（v2.1.271）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

## 5.10. 【2026-09-18】v2.1.278 — auto modeがサーバーサイド分類器にデフォルト変更

**Claude Code v2.1.278** で、Auto Mode の**分類器の実行場所がデフォルトでサーバー側に変更**されました。対象は **Claude API・Enterprise ユーザー、および Bedrock・Vertex AI・Foundry・LLMゲートウェイ経由の利用**です。

| 項目 | 内容 |
|---|---|
| デフォルト変更 | 分類器がクライアントのローカル計算ではなく**サーバー側で実行**されるように |
| 課金 | **分類器のオーバーヘッド分は課金されない**（サーバー側実行の追加コストなし） |
| opt-out | Bedrock・Vertex・Foundry・ゲートウェイ利用者は `CLAUDE_CODE_AUTO_MODE_SERVER=0` でローカル分類器に戻せる |
| 確認方法 | `/status` に **「Auto mode server」行**が追加され、このセッションの分類器がサーバー側で動いているかを表示 |
| フォールバック時の挙動 | サーバー側分類器が使えない場合にローカル分類器へ課金ありでフォールバックする際は警告が表示される |

分類器の判定ロジック自体（2段階トランスクリプト分類器、FPR/FNRの実測値等）は変わらず、**実行場所とコスト構造のみの変更**です。詳細は[公式ドキュメント](https://code.claude.com/docs/en/auto-mode-classifier-billing)を参照してください。

参考: [Claude Code CHANGELOG（v2.1.278）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 5.11. 【2026-10-17】v2.1.292〜v2.1.302 — UNC パス読み取りのセキュリティ修正と、分類器まわりの更新

**セキュリティ修正（v2.1.292、2026-10-06 PT）**

CHANGELOG の「Security」として、**PreToolUse フックの承認と auto mode が、ネットワーク（UNC）パスからのファイル読み取りで権限プロンプトを回避してしまう問題**が修正されました。

- 影響: Windows で `\\server\share\...` のようなネットワークパスを読むとき、フックで承認済みの場合や auto mode のときに、本来出るはずの権限確認が出ないことがあった
- なぜ重要か: UNC パスへのアクセスは、接続先のサーバーに認証情報（NTLM）が送られる経路になりうる。過去にも v2.1.233 で NT デバイスプレフィックス（`\\?\`）経由の UNC 検証すり抜けが「NTLM 認証情報の漏えい経路」として塞がれている
- 対応: 該当バージョンより前のものは v2.1.292 以降に更新する。auto mode の信頼境界は、分類器だけでなく「ネットワーク越しの読み取りは確認を挟む」という前提に支えられている

**auto mode まわりのその後の変更**

- **v2.1.301**: OpenTelemetry の `tool_decision` イベントに `classifier_verdict`・`permission_mode` を追加。auto mode の分類器による判定と、権限ルールによる判定を区別できる。`OTEL_LOG_TOOL_DETAILS=1` のときは `classifier_category`（分類器のブロックが一致した組み込みルール名）も出る（v2.1.302 で、ほとんどのブロックで出ない問題を修正）
- **v2.1.302**: 環境変数 **`CLAUDE_CODE_AUTO_MODE_MODEL`** で、**クライアント側 auto mode の分類器が使うモデル**を選べる。**サーバー側 auto mode のモデルは変わらない**。サーバー側分類器では、会話が長すぎて安全確認できない場合に、ツール呼び出しを全部拒否せず会話を圧縮してから確認するよう改善
- **v2.1.299**: SDK・ヘッドレスのセッションが、ホストが auto mode 非対応のモデルへ切り替えた後も auto mode のままになる問題を修正。MCP サーバー名が `constructor`/`toString` のとき、auto mode とバイパスモードで毎回権限確認が出る問題を修正

出典: [Claude Code CHANGELOG（v2.1.292・v2.1.299・v2.1.301・v2.1.302）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 5.12. 【2026-10-24追記】v2.1.304 — `/auto-mode-setup`（ガイド付きセットアップ）

v2.1.304 で **`/auto-mode-setup`** が追加されました。プロジェクトと最近のセッションを読み取り、auto mode に「この環境で何が普通の操作か」を学習させる、ガイド付きのセットアップです。CHANGELOG によると、**Bedrock・Vertex・Foundry・Claude apps gateway・テレメトリ無効のセッションでも使えます**。

- 手元の環境に合わせて auto mode の判断材料を整えたいときに、手書きで設定を書く代わりに使う入口
- auto mode の分類器モデルを切り替えたい場合は、5.11 の `CLAUDE_CODE_AUTO_MODE_MODEL`（v2.1.302）を参照

あわせて v2.1.307 では `claude_code.safety_event` の OpenTelemetry イベントが追加され、権限ルール・auto mode・安全チェック・フック・サンドボックスが止めた／確認した／差し戻したツール呼び出しごとに記録できましたが、**v2.1.312 で Claude Code はこのイベントの送信を停止しました**（CHANGELOG の記載のみで、理由は書かれていません）。v2.1.307 では、`/permissions` の「Recently denied」から承認した再試行コマンドを auto mode のローカル分類器が無視する問題も修正されました。

出典: [Claude Code CHANGELOG（v2.1.304・v2.1.307）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 5.13. 【2026-11-10追記】v2.1.319〜v2.1.321 — サーバー側チェックが使えないときは「確認または拒否」に

**Claude Code v2.1.319**（2026-11-05 PT）で、auto mode のサーバー側チェックが使えない環境での挙動が変わりました。5.10 で触れた `CLAUDE_CODE_AUTO_MODE_SERVER=0`（ローカル分類器へ戻す設定）の位置づけも変わるため、ゲートウェイ経由で使っている場合は確認してください。

| 項目 | 内容（CHANGELOG の記述による） |
|---|---|
| 新しい既定 | テレメトリや機能フラグを切っている場合（LLM ゲートウェイ経由を含む）、**サーバーが確認できない呼び出しは「確認する」か「拒否する」**。**内蔵の分類器へのフォールバックはなくなった** |
| 従来動作に戻す | `CLAUDE_CODE_AUTO_MODE_SERVER=0`（Bedrock・Vertex・Foundry は変更なし） |
| ゲートウェイ経由でサーバー側チェックを有効にする | `CLAUDE_CODE_AUTO_MODE_SERVER=1`。`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` を設定していても有効になる。**管理設定で後者を設定している場合は、`1` も管理設定で設定する必要がある** |
| 設定ファイルによる再有効化 | プロジェクトの設定ファイルやプラグインは、外部で切った auto mode のサーバー側チェックを**再び有効にできなくなった** |
| `claude -p` | 安全確認が使えず auto mode で操作が拒否された場合、テキスト・JSON 出力とも**終了コード 1** を返す（以前は 0） |
| 理由が出ない拒否 | 権限ルールや `autoMode` 設定が非常に大きいときに理由なく拒否していた問題を修正。理由を説明し、`autoMode` の deny ルールがなければ端末で確認する |
| `/status` | サーバー側レビューがセッションに届いていないのに「Auto mode server: Enabled」と表示する問題を修正 |
| 連続操作 | モデル変更と auto mode の要求を続けて送ると誤って拒否される問題を修正 |

**v2.1.321**（2026-11-09 PT）では、会話がコンパクトされた際に auto mode が背景サブエージェントの報告を失う問題の修正、ヘッドレス・デスクトップ・VS Code で一緒に待っている背景サブエージェントの報告を1回のモデル呼び出しで返す改善、`/config` の既定の権限モード表示の修正（「Auto (default)」で Space を押すと Plan ではなく Don't Ask を保存）が入っています。

> **読み方**（本稿の整理）: ゲートウェイ経由で、テレメトリや機能フラグを止めた運用をしている場合、v2.1.319 以降は auto mode が「ローカル分類器で自動判断」ではなく「確認または拒否」に倒れます。無人実行（`claude -p`）が終了コード 1 で止まるようになるため、パイプラインに組み込んでいる場合は、サーバー側チェックを有効にする（`=1`）か、従来動作に戻す（`=0`）かを選んでください。

出典: [Claude Code CHANGELOG（v2.1.319・v2.1.321）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 5.14. 【2026-11-19追記】v2.1.323〜v2.1.327 — Code Mode では分類器は「コード」を審査し、個々のツール呼び出しは審査しない

**v2.1.323（2026-11-12 PT）**で、**Code Mode** が実験的・オプトインで加わりました。Claude が JavaScript を書き、そのコードが複数のツール呼び出しをまとめて行います（公式ドキュメント「Run tool calls from code with Code Mode」）。auto mode と組み合わせると、**審査の単位が変わる**点が重要です。

### Code Mode の概要

- **有効化**: 環境変数 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`（シェルまたはユーザー設定の `env`）。初回に確認があり、Claude Code が再起動します。プロジェクトの設定ファイルに書いても無視されるため、クローンしたリポジトリが勝手に有効化することはできません。**既定はオフ**で、公式は「どのリリースでも変更または削除されうる」としています。
- **組織で止める**: マネージド設定の `env` に `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` を `0` で入れると、組織の全員が使えなくなります。管理者が**オンにすることはできません**。
- **動作要件**: v2.1.323 以降、Claude のサブスクリプションまたは Console アカウント（**gateway・Bedrock・Claude Platform on AWS・Google Cloud・Microsoft Foundry 経由では不可**）、HIPAA 構成や ZDR を使っていない組織、モデルは Opus 5.5・Sonnet 5.5・Haiku 5.5・Fable 5.2、対話的なターミナルの `claude`（`-p`・Agent SDK・VS Code パネル・Desktop・クラウドセッションでは不可）、ネイティブビルド。OpenTelemetry の出力や `DISABLE_TELEMETRY` などの設定が有効なときも始まりません。
- **向くタスク**: 多数のファイルにわたる同じ変更、結果を絞り込んでから読ませたい検索、並行して走らせられる独立したコマンド。

### auto mode との関係（公式ドキュメント）

| 観点 | 内容 |
|---|---|
| **審査の単位** | auto mode の分類器は、**コードが実行される前に、コード全体を審査**します。**個々のツール呼び出しは審査しません**。実行時に決まる値（検索結果から取ったパスなど）は分類器から見えないため、**止めたい呼び出しには、ルールやフックを残して**ください |
| **ルールとフック** | コード中の各ツール呼び出しは、`deny`・`ask` のルールと `PreToolUse` フックを、ツールの通常の名前（`Bash` など）で通ります。**コードそのものを検査したいときは、`REPL` に一致する `PreToolUse` フックを書き、`tool_input.code` を読みます** |
| **auto 以外のモード** | コードは審査なしで始まり、そのモードで確認が出る呼び出しごとに確認が出ます |
| **2本目のコード** | 前のコードが実行中に2本目を始めると、前のコードは分類器の審査を失い、残りの呼び出しについて確認が出ます。IDE 未接続のときは**カウントダウン付きの確認**（例: 1:59 後に自動でブロック）になり、時間内に答えないとその呼び出しは拒否されます |
| **長時間のコード** | 待つ場合、コードは**10分で停止**します（権限確認で待つ時間を含む）。バックグラウンドで動かすと、会話を続けられ、**最長2時間**動きます。バックグラウンド実行には、auto または `bypassPermissions` で始める必要があります |
| **できないこと** | Remote Control、Claude in Chrome、computer use は使えず、セッションを Desktop アプリへ移したり、バックグラウンドセッションにしたりもできません。再開は、Code Mode をオンにしたターミナルだけです |

> **フックの注意**: `PreToolUse` フックが決定を返さない（起動失敗・タイムアウトなど）と、コードからの呼び出しは拒否されます。続行させたいときは、そのフックに `"onFailure": "continue"` を設定します。

### v2.1.323〜v2.1.327 で変わった auto mode まわり（CHANGELOG）

- **v2.1.323**: **auto mode が使えないとき、より緩いモードで始まる問題を修正**し、**Manual モードで始まる**ように変更。
- **v2.1.326**: **auto mode は、以前は実行されていた一部のシェルコマンドを止める**ように変更。Code Mode では、auto mode でインラインの `!` コマンドが承認を要するときに、スキルやスラッシュコマンドが読み込めない問題を修正（Claude に実行を依頼する形に）。agent teams が有効でも Code Mode をオンにできるように（チームメイトは既定の in-process 表示では Code Mode、分割ペインでは Code Mode なしで始まります）。
- **v2.1.327**: auto mode が `.\` で始まるスクリプト名の PowerShell 許可ルールを無視する問題を修正。**Code Mode のスクリプトが実行中に、auto mode が許可する2本目のスクリプトを始めると、確認や拒否が出続ける問題を修正**。

### 判断の目安（本稿の整理）

- **Code Mode はまず auto 以外の個人環境で試す**: 分類器がコード単位の審査になるため、「呼び出しごとに止めたい」要件がある環境では、ルールとフックで補う前提です。**実験的機能で、いつ変更・削除されるか分かりません**。
- **組織で未検証のうちは `0` で止める**: マネージド設定で `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=0` を配れば、全員が使えなくなります。

出典: [Run tool calls from code with Code Mode（Claude Code ドキュメント）](https://code.claude.com/docs/en/code-mode) ／ [Claude Code CHANGELOG（v2.1.323〜v2.1.327）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 5.15. 【2026-11-28追記】v2.1.328〜v2.1.332 — サードパーティのプロバイダへ auto mode が広がり、Code Mode もクラウドで使える

Claude Code CHANGELOG（v2.1.328〜v2.1.332、npm 公開は 2026-11-18〜11-24）から、auto mode に関わる変更を整理します。

### 対象の拡大（v2.1.328・v2.1.332）

| バージョン | 変更 |
|---|---|
| **v2.1.328** | **Amazon Bedrock・Google Cloud の Agent Platform・Microsoft Foundry・Claude apps gateway 上の Opus 4.6 と Sonnet 4.6 でも auto mode が使えます**。権限モードを指定しない対話セッションは、auto mode で始まります。この組み合わせでは、プラン mode と Bash の許可プロンプトでも auto mode が提示されます。**`disableAutoMode` で、開始と提示の両方を止められます** |
| **v2.1.332** | Bedrock Mantle・Agent Platform・Foundry で Sonnet 5 または 5.5 に移行したターミナルと VS Code のセッションも、モード未設定なら auto mode で始まります（止めるには `disableAutoMode` を `"disable"` に）。デスクトップの Code タブと VS Code のプラン mode は、auto mode のチェックが判断できないコマンドで、拒否せず承認を求めます。`--model default` が古いモデルへ下がる場合、auto mode では「auto mode が受け付けるモデルまで」に限られます |

### auto mode の挙動の変更（v2.1.328・v2.1.329）

- **v2.1.329**: auto mode は `git status` の実行が減り、**変更を破棄する git コマンドは、作業ツリーを確認するまで止まることがあります**。
- **v2.1.328（サンドボックス）**: サンドボックスが使えないとき、`sandbox.failIfUnavailable` を設定していなければ、**次のサンドボックス Bash コマンドは拒否され**、そのセッションではサンドボックスがオフと表示されます。**PermissionRequest フックがコマンドをサンドボックス除外のものに書き換えると、サンドボックス外で実行される**問題も修正されています。
- **v2.1.332**: PreToolUse フックが確認を求めた理由が、Read・Grep・Glob・Edit・Write の権限プロンプトにも表示されます。

### Code Mode のクラウド対応（v2.1.331）と、§5.14 の読み替え

§5.14 では、Code Mode を **gateway・Bedrock・Claude Platform on AWS・Google Cloud・Microsoft Foundry 経由では不可**と書きました。**v2.1.331 で、Bedrock・Agent Platform・Foundry・Claude Platform on AWS のターミナルセッションで Code Mode が使える**ようになりました。したがって、この4つについては §5.14 の動作要件を読み替えてください。claude apps gateway など、CHANGELOG に記載のない経路は、本稿では確認できていません。

Code Mode まわりのその他の変更です。

- **v2.1.328**: Code Mode は UserPromptSubmit フックをスクリプトの出力に対して実行しなくなりました。出力を伏せたい場合は、`updatedToolOutput` を使う PostToolUse フックを使います。
- **v2.1.329**: **PreToolUse フックがエラーになっても、スクリプトのツール呼び出しは拒否されなくなりました**。拒否したいフックには `"onFailure": "block"` を設定します（§5.14 の注記にあった `"onFailure": "continue"` の扱いと合わせて確認してください）。起動時にテレメトリ・非必須通信・機能フラグがオフでも起動するようになり、管理者はマネージド設定で無効化できます。256 MiB を超える読み取りは拒否されます。

### 判断の目安（本稿の整理）

- **サードパーティのプロバイダで、Opus 4.6 / Sonnet 4.6 を使っている組織**: セッションが **既定で auto mode で始まる**ようになります。意図しない場合は、マネージド設定で `disableAutoMode` を先に配ってください。
- **Code Mode を使う場合**: 「フックが失敗したときに拒否したい」なら `"onFailure": "block"` を明示してください。v2.1.329 以降の既定は「拒否しない」です。

出典: [Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)（v2.1.328〜v2.1.332。2026-11-28 確認）

---

## 5.16. 【2026-12-19追記】2027年2月16日から、サーバー側の安全チェックが必須に

公式 changelog（2026-12-18）によると、**2027年2月16日から auto mode はサーバー側の安全チェックを必須とし、クライアント側のチェックは動かなくなります**。対応しないと、auto mode が使えなくなったり、スクリプト・CI・ランナーが**はっきりしたエラーなしに失敗**したりするおそれがあります。

| 対象 | 必要な対応 |
|---|---|
| Claude の製品 | **Claude Code 2.1.345 以降**、**Claude Desktop 19.9903.1 以降**に更新 |
| LLM ゲートウェイ・プロキシ | リクエストと応答を**変更せずに通し**、Claude のモデルに振り分ける |
| スクリプト・CI | `claude -p` を使う環境の Claude Code を更新。Agent SDK は TypeScript 0.3.345 以降、Python 0.2.192 以降。GitHub Actions は `@v1` か v1.0.298 以降 |
| セルフホストランナー | Claude Code 2.1.345 以降に更新し、**`CLAUDE_CODE_AUTO_MODE_SERVER=0` を削除** |

2月16日以降、`CLAUDE_CODE_AUTO_MODE_SERVER=0` のようにサーバー側チェックをオフにする設定は、Claude Code 2.1.345 以降では効きません。

出典: [Auto mode changes on February 16, 2027](https://claude.com/changelog/auto-mode-changes-february-16)

---

## 6. いつ Auto Mode を選ぶか — 卒業の判断基準

`--dangerously-skip-permissions` を使っている人が Auto Mode へ「卒業」すべきかは、次の観点で判断できます。

| 状況 | 推奨モード | 理由 |
|---|---|---|
| 隔離されたコンテナ・使い捨て環境で短時間 | dangerously-skip でも可 | 失っても困らない環境なら歯止めは不要 |
| ローカルの実プロジェクトを自律的に走らせたい | **auto** | 危険操作だけ止まり、承認疲れも減る |
| 影響範囲が読めない大改修の前 | plan → 承認 → auto | まず計画を固めてから自律実行へ移す |
| 機密ファイルが混在するリポジトリ | **auto ＋ `.claudeignore`** | 静的除外で踏み込ませない壁を併用 |

実務的なおすすめは、**「`--dangerously-skip-permissions` の常用をやめ、Auto Mode ＋ `.claudeignore` を既定にする」**ことです。約17%の偽陰性が残るとはいえ、連続3拒否・累計20拒否の自動停止という歯止めがある分、無防備な全許可よりはるかに安全側です。

---

## まとめ

- **Auto Mode は `--dangerously-skip-permissions` の安全な代替**として 2026-03-24 に登場した中間モード
- 中核は **Sonnet 4.6 による2段階トランスクリプト分類器**（高速フィルター ＋ フラグ時のみ思考連鎖）で、FPR を 8.5% → 0.4% に削減
- ただし **偽陰性は約17%残る**ため完璧ではなく、**連続3拒否 / 累計20拒否で自動停止**するバックストップを併用
- **`.claudeignore`** による静的な除外宣言と組み合わせることで、動的判定の穴を補う
- v2.1.178 で**サブエージェント起動も起動前評価**の対象になり、安全性がさらに強化された
- 結論として、隔離環境以外では **`--dangerously-skip-permissions` を卒業し、Auto Mode ＋ `.claudeignore` を既定にする**のが安全と自律の最良バランス

---

## 関連記事

- [サブエージェントの歩き方 — Explore が read-only だった理由と general-purpose 切替の仕組み](/mdTechKnowledge/blog/claude-code-subagent-readonly-switch/) — Auto Mode がサブエージェント起動を起動前評価する話の前提となる権限分離
- [Plan Mode 完全ガイド — 読み取り専用で計画を固め、安全に実行へ移す](/mdTechKnowledge/blog/claude-code-plan-mode-guide/) — 「変更させないことで守る」Plan Mode と「危険な変更だけ止める」Auto Mode の対比

---

## 参考資料

- Anthropic Engineering: [Claude Code Auto Mode](https://www.anthropic.com/engineering/claude-code-auto-mode)（一次ソース・公式。2段階分類器、FPR/FNR の実測値、連続3拒否・累計20拒否、プロンプトインジェクション探知の記載）
- InfoQ: [Anthropic Introduces Claude Code Auto Mode](https://www.infoq.com/news/2026/05/anthropic-claude-code-auto-mode/)（2段階分類のバランス、承認疲れの軽減、UI 上の赤スピナーによる視覚的合図）
- Claude Code changelog v2.1.178（サブエージェント起動の起動前評価）

> 本記事のうち、`.claudeignore` の記法詳細に関する一部記述、およびリリース日のタイムゾーン差の解釈は**推測**であり、その旨を本文中に明記しています。閾値・精度の数値はすべて公式記載に基づきます。
