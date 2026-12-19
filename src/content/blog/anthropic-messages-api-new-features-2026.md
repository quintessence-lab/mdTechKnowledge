---
title: "Anthropic Messages API 新機能まとめ（2026年5〜10月）— Web検索動的フィルタ・キャッシュ診断・会話途中systemメッセージ・Opus5対応・Browser use tool・Fable 5.1/Mythos 5.1・Opus 5.5対応"
date: 2026-06-20
updatedDate: 2026-12-19
category: "Claude技術解説"
tags: ["Anthropic", "Claude API", "Messages API", "Web Search", "Cache Diagnostics", "Prompt Caching", "Opus 4.8", "Opus 5", "プロンプトキャッシュ", "Compliance API", "EU AI Act", "Browser use tool", "Python SDK", "Fable 5.1", "Mythos 5.1", "Haiku 5.5", "Models API"]
excerpt: "2026年5〜10月に Anthropic Messages API・管理系 API へ追加された重要な新機能を公式リリースノート一次ソースで整理。Web検索ツールのGAと動的フィルタリング（精度平均+11%・入力トークン-24%、code_execution併用で無料）、プロンプトキャッシュのミス原因を返す Cache Diagnostics（cache_miss_reason 6種）、Opus 4.8 の会話途中 system メッセージ（キャッシュ維持）、拒否種別を返す stop_details、Workload Identity Federation・APIキー有効期限設定、7月の Admin API User Management ベータ・HIPAA セルフサービス設定、Claude Opus 5 対応の thinking disabled 制限（xhigh/maxで400エラー）・Mid-conversation tool changes・fallbacks defaultモード、8月前半の拒否時課金廃止の明確化・Advisor Tool max_tokensパラメータ・Compliance APIのCowork/Claude Code統合カバー・EU AI Act対応ウォーターマーキングに加え、8月19〜20日集中リリースの Computer use tool GA・新登場 Browser use tool・Files/Skills/Admin API GA・Python SDK v1.0（破壊的変更多数）、9月1日の Fable 5.1/Mythos 5.1リリースに伴うtool_choice制限・thinking保持ルール変更・キャッシュ90%値下げ・Per-Message Effort（9月3日Google Cloud対応拡大）、9月14日のOn-demand conversation compaction（任意タイミングでの会話圧縮ベータ）・9月18日のCompliance APIがClaude in Chromeセッションに対応、9月22日のClaude Opus 5.5リリース（thinking無効化不可・tool_choice any/tool廃止等のAPI破壊的変更）・Inline tools beta（会話途中でのツール定義変更）、9月23日のCache Diagnostics GA化、9月24日のRefusal課金の再開（bio/frontier_llm/reasoning_extractionの3カテゴリは出力前の拒否でも課金）・Compliance API Activity Feedが名称・タイトルを返さなくなった破壊的変更・Claude for Microsoft 365セッションのGA化まで、対応モデル・betaヘッダー・コード例つきで横断解説する。 2026-09-29更新: Claude Sonnet 5.5（9/28）のリリースと5つのAPI破壊的変更を第22章に追加。2026-10-03更新: Claude Sonnet 4.5の廃止通知（9/30、リタイアは11/30・移行先Sonnet 5.5）を第23章に追加。2026-10-09更新: Claude Haiku 5.5（10/7、$0.10/$0.50・Haiku 4.5からの破壊的変更）・Sonnet 5.5のキャッシュ読取半額化・Models APIの`line`/`thinking.types.disabled`/`server_tools`フィールドを第24章に追加。 2026-11-19更新: 第32章に Linked billing（11/17 ベータ）と、Compliance API のセキュリティポスチャ（11/05 ベータ）などを追記。 2026-11-28更新: 第33章に Enterprise Frontier Safeguards（beta・11/23）と組織 webhook の external_storage イベント、Opus 4.5 の廃止通知を追加。 2026-12-13更新: 11月30日〜12月11日の更新（Messages API の async tools、Admin API の IP allowlist・project tags・Connectors、Terraform provider など）を第34章に追記。 2026-12-19更新: 12/14〜18 の更新（Rust SDK・MCP の画像・TLS 証明書の変更など）を追記。"
draft: false
---

> ## 要点
>
> - **Web検索ツールが GA**（betaヘッダー不要）。**動的フィルタリング**で検索結果をコード実行でその場フィルタし、精度を**平均 +11%**、入力トークンを**平均 −24%** 改善。`code_execution` は web search / web fetch 併用時に**無料**。
> - **Cache Diagnostics（public beta）**: `diagnostics.previous_message_id` を渡すと、プロンプトキャッシュのプレフィックスが**どこで食い違ったか**を `cache_miss_reason`（6種）で返す。betaヘッダー `cache-diagnosis-2026-04-07`。
> - **会話途中 system メッセージ（Opus 4.8）**: 会話の途中に `role: "system"` を差し込んでも**プロンプトキャッシュのヒットを維持**できる。betaヘッダー不要。
> - **Mid-conversation tool changes（beta）**: `tool_addition` / `tool_removal` ブロックで**会話途中にツールを増減してもキャッシュを維持**できる。betaヘッダー `mid-conversation-tool-changes-2026-07-01`、対応は Fable 5 / Mythos 5 / Opus 4.8 / Opus 5（Sonnet 5 は非対応）。
> - **Refusal categories**: 拒否レスポンスの `stop_details.category`（`cyber` / `bio` / `null`）でルーティングを分岐できる。betaヘッダー不要。
> - **Advisor Tool** は本記事では概要のみ。詳細は [Advisor Tool ガイド](/mdTechKnowledge/blog/anthropic-advisor-tool-guide/) を参照。

## はじめに — 2026年5〜6月の Messages API は何が変わったか

2026年5月から6月にかけて、Anthropic は Claude の Messages API に複数の重要な新機能を追加しました。モデル本体（Opus 4.8 など）のリリースに注目が集まる一方で、**API そのものの使い勝手・運用性を底上げする機能**が静かに積み上がっています。本記事はそれらを横断的にまとめ、API 利用者がすぐ実装に移せるよう、対応モデル・beta ヘッダー・コード例つきで整理します。

本記事で扱う主要トピックは次の4つです。

1. **Web 検索ツールの GA と動的フィルタリング** — 精度とトークン効率の両取り
2. **Cache Diagnostics** — プロンプトキャッシュのミス原因を API が教えてくれる
3. **会話途中 system メッセージ（Opus 4.8）** — 長時間セッションでも指示変更でキャッシュを壊さない
4. **Refusal categories（拒否種別）** — 拒否レスポンスを分類してルーティングに使う

加えて、**Advisor Tool**（高知能アドバイザー＋高速エグゼキューターのペアリング）も同時期に拡張されていますが、こちらは既に専用記事があるため本記事では1〜2文の概要に留めます。

> 本記事の数値・仕様は、原則として Anthropic 公式の[リリースノート](https://platform.claude.com/docs/en/release-notes/overview)・各機能ドキュメント（platform.claude.com）と公式ブログを一次ソースとして記載しています。公式に明記がない点は本文中で「推測」と明示します。

### 新機能一覧（早見表）

| 機能 | 主な内容 | 対応モデル | beta ヘッダー | 公開日（発表） |
| --- | --- | --- | --- | --- |
| Web 検索ツール GA + 動的フィルタリング | 検索結果をコード実行でフィルタ。精度+11% / 入力トークン−24% | Sonnet 4.6 / Opus 4.6 以降（最新版は Opus 4.8・Fable 5 等も対応） | 不要（GA） | 2026/2/17 |
| code execution が web 系併用で無料 | web search / web fetch と組み合わせ時に課金なし | 同上 | 不要（GA） | 2026/2/17 |
| Web 検索の SEC filing 強化 | 財務リサーチ・デューデリの一次ソース根拠を強化 | web search 対応モデル | 不要 | 2026/5/18 |
| Cache Diagnostics | キャッシュミス箇所と理由（`cache_miss_reason` 6種）を返す | Claude API（Bedrock/Vertex 非対応） | `cache-diagnosis-2026-04-07` | 2026/5/13 |
| 会話途中 system メッセージ | 会話途中の `role: "system"` でもキャッシュ維持 | Opus 4.8 | 不要 | 2026/5/28 |
| Refusal categories（`stop_details`） | 拒否種別 `category` でルーティング分岐 | refusal を返す全モデル | 不要 | 2026/5/28（公式文書化） |
| Advisor Tool（参照のみ） | 助言役モデルと実行役モデルのペアリング | Opus 4.8 等 | `advisor-tool-2026-03-01` | 2026/4/9 |

## 1. Web 検索ツールの GA と動的フィルタリング

### 何が変わったか

2026年2月17日、**web search ツール**と **programmatic tool calling** が GA（一般提供）となり、**beta ヘッダーが不要**になりました。同時に web search / web fetch に **動的フィルタリング（dynamic filtering）** が導入されています。

動的フィルタリングの核心は、Claude が**検索結果をいったんコード実行（code execution）でその場フィルタし、不要な部分を context window に入れない**点にあります。従来の基本 web search では、検索結果の取り込み・複数サイトの HTML 取得・全文に対する推論を行っており、その大半が無関係な内容で、回答品質をかえって落とすことがありました。動的フィルタリングは、Claude が**コードを書いて実行し、結果を post-process（後処理）**してから context に載せることで、これを解消します。

### 効果（公式ブログの数値）

公式ブログ [Improved web search with dynamic filtering](https://claude.com/blog/improved-web-search-with-dynamic-filtering) が報告するベンチマーク結果は次の通りです。

| 指標 | 内容 | Sonnet 4.6 | Opus 4.6 |
| --- | --- | --- | --- |
| 精度（平均改善） | 各ベンチ平均 | **+11%**（全体平均） | **+11%**（全体平均） |
| BrowseComp | ブラウジング系タスク | 33.3% → **46.6%** | 45.3% → **61.6%** |
| DeepsearchQA（F1） | 深掘り検索QA | 52.6% → **59.4%** | 69.8% → **77.3%** |
| 入力トークン | 平均削減 | **−24%**（全体平均） | **−24%**（全体平均） |

> 精度は平均で **+11%**、入力トークンは平均で **−24%** という「品質とコストの両取り」が動的フィルタリングの売りです。なお価格加重トークン（price-weighted tokens）は Sonnet 4.6 では両ベンチで減少、Opus 4.6 では増加しており、コスト影響はフィルタの複雑さで変動する点に注意してください（公式ブログ記載）。

### code execution が無料になる条件

トークン効率に直結する重要ポイントとして、**code execution ツールは web search / web fetch と併用する場合は無料**です（2026年2月17日のリリースノートに明記）。動的フィルタリングは内部で code execution を使うため、**動的フィルタリングを使う限り追加のコード実行課金は発生しない**ことになります。単独で code execution を使う場合は別途課金です。

なお動的フィルタリングを使うには **code execution ツールを有効化する必要があります**。

### 対応モデルとツールバージョン

動的フィルタリングはツールのバージョンで段階的に拡張されています。最新ドキュメントの記載は次の通りです。

| ツールバージョン | 内容 | 動的フィルタリング |
| --- | --- | --- |
| `web_search_20250305` | 基本 web search | 非対応 |
| `web_search_20260209` | 動的フィルタリング対応 | 対応 |
| `web_search_20260318` | 上記 + `response_inclusion` 制御を追加 | 対応 |

最新版（`web_search_20260318`）は **2026年6月11日にリリース**され（同日 web fetch も `web_fetch_20260318`、code execution も `code_execution_20260521` に対応。いずれも **beta ヘッダー不要**）、動的フィルタリングがサポートするモデルは、公式ドキュメントによると **Claude Fable 5 / Opus 4.8 / Mythos 5 / Mythos Preview / Opus 4.7 / Opus 4.6 / Sonnet 4.6** です。`web_search_20260318` は、code execution で消費済みの検索結果ブロックをレスポンスから落とす `response_inclusion`（既定 `"full"`、`"excluded"` で除外）をエージェント向けに追加しています。なお `"excluded"` の除外対象は **code execution で完了消費された結果ブロックに限られ**、直接呼び出しの結果や完了前に pause した呼び出しの結果は次ターンで必要なため常に全文返却されます。

> プラットフォーム制約: web search（動的フィルタリング有無問わず）は Claude API・Claude Platform on AWS・Microsoft Foundry で利用可能。**Vertex AI は基本 web search のみ（動的フィルタリング非対応）**、**Amazon Bedrock は web search 非対応**です（公式ドキュメント）。

### 最小コード例（動的フィルタリング）

`web_search_20260209` 以降を指定し、code execution を有効にすればフィルタリングが既定で働きます。

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "AAPL と GOOGL の現在の株価を調べて、P/E レシオが良い方を計算して。",
        }
    ],
    tools=[{"type": "web_search_20260209", "name": "web_search"}],
)
print(response)
```

### SEC filing 対応の強化（2026年5月18日）

2026年5月18日のリリースノートで、**web search ツールが SEC filing（米国証券取引委員会への開示書類）のデータをよりリッチに返す**よう強化されました。これにより、財務リサーチ・決算分析・デューデリジェンスのワークフローを、引用つきの一次ソースに根拠づけしやすくなっています。財務系エージェントを構築する場合、動的フィルタリングと組み合わせると「一次ソースを引きつつ、context は軽く保つ」運用がしやすくなります。

## 2. Cache Diagnostics — キャッシュミスの原因を API が教えてくれる

### 課題: キャッシュは「壊れても理由がわからない」

[プロンプトキャッシュ](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)はレイテンシとコストを大幅に削減しますが、**プロンプト先頭がバイト単位で前回と同一の場合にしか効きません**。ツールの並び替え、system プロンプトに差し込んだタイムスタンプ、過去メッセージの編集など、ささいな違いでキャッシュは静かに無効化されます。従来、その唯一のシグナルは `usage.cache_read_input_tokens` がゼロに落ちることだけで、**何が変わったのかは推測するしかありませんでした**。

### 解決: `diagnostics.previous_message_id`

2026年5月13日に public beta で登場した **Cache Diagnostics** は、このギャップを埋めます。前回レスポンスの `id` を `diagnostics.previous_message_id` として次のリクエストに渡すと、API が2つのリクエストを比較し、**プレフィックスが最初に食い違った地点（モデル・system・tools・メッセージ履歴のどれか）**をレスポンスの `diagnostics` オブジェクトで返します。

- **beta ヘッダー**: `cache-diagnosis-2026-04-07`
- **対応**: **Claude API のみ**（Amazon Bedrock / Vertex AI 非対応）
- **最初のターン**: `previous_message_id: null` を渡してオプトイン（比較対象がないため `diagnostics` は `null`）
- **保存内容**: 生のプロンプト本文は保存されず、**ハッシュとトークン数推定のみ**のフィンガープリント（ZDR 適格、短期間で失効）

### `cache_miss_reason` の6種類

`cache_miss_reason` は `type` による判別共用体（discriminated union）で、**最も早い食い違いだけ**を報告します（先に出た原因の裏に別の原因が隠れている場合あり）。6種類は次の通りです。

| `type` | 意味 | 直すべきこと |
| --- | --- | --- |
| `model_changed` | `model` が前回と異なる（ルーター・A/B テスト・フォールバックで別モデルが選ばれた等）。キャッシュはモデル単位。 | キャッシュ中の会話ではモデルを固定する |
| `system_changed` | `system` が異なる。タイムスタンプやリクエスト ID 等の毎回値が system に混入しているのが典型。 | system はバイト安定な定数にし、動的データはキャッシュ区切り以降の最初の `user` メッセージへ移す |
| `tools_changed` | `tools` 配列が異なる（追加・削除・並び替え、または `input_schema` の非決定的シリアライズ）。 | 毎ターン同一順序・キーソート済みの決定的シリアライズで送る |
| `messages_changed` | model / system / tools は一致するが、`messages` の過去エントリが追記でなく改変・並び替え・削除された。履歴の切り詰めや、assistant ターン・`tool_result` の再シリアライズが典型。 | 履歴は append-only として扱い、assistant content とツール結果は逐語的に返す |
| `previous_message_not_found` | 指定 `previous_message_id` のフィンガープリントが存在しない（前回が beta ヘッダー未送信／別ワークスペース／時間経過）。リクエストが変わった証拠ではない。 | 毎ターン beta ヘッダーを送り、連続ターンを時間的に近づける |
| `unavailable` | 診断情報が得られなかった。`tool_choice` / `thinking` / `context_management` 等の別パラメータ差や、比較地平を超える超長会話など。リクエスト自体は正常処理。 | プロンプトに影響するパラメータをキャッシュ会話の間は固定する |

> `*_changed` の4種は `cache_missed_input_tokens`（食い違い地点以降に落ちた入力トークン数の推定）も返します。**バイト長ベースの推定**なので、課金値ではなく「失われたプレフィックスの規模感」として扱ってください。

### `diagnostics` の4状態と usage の併読

`diagnostics` フィールドは次の4状態を取ります。

| 値 | 意味 |
| --- | --- |
| フィールドなし | `diagnostics` 未指定、または beta ヘッダー欠落 |
| `null` | 初回（比較対象なし）、または比較したが食い違いなし |
| `{"cache_miss_reason": null}` | 比較がまだ実行中（応答が速すぎた）。次ターンで再確認 |
| `{"cache_miss_reason": {...}}` | 食い違いを検出。`*_changed` は最初の地点を示す |

`diagnostics` は「**リクエストが変わったか**」を、`usage.cache_read_input_tokens` は「**キャッシュがヒットしたか**」を答えるので、併読すると原因の切り分けができます。例えば「`diagnostics` が `null` なのにキャッシュ read トークンが低い」場合はリクエストは一致しているがキャッシュエントリが失効しており、ターン間隔の短縮や [1時間 TTL](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#1-hour-cache-duration) を検討する、といった判断ができます。

### コード例（マルチターンで毎回チェック）

```python
import anthropic

client = anthropic.Anthropic()
SYSTEM = "You are an AI assistant analyzing a large document. <document>...</document>"

messages = []
prev_id = None

for i, user_message in enumerate(
    ["Summarize section 1.", "Now section 2.", "Now section 3."]
):
    messages.append({"role": "user", "content": user_message})

    r = client.beta.messages.create(
        model="claude-opus-4-8",
        max_tokens=1024,
        cache_control={"type": "ephemeral"},
        system=SYSTEM,
        messages=messages,
        diagnostics={"previous_message_id": prev_id},
        betas=["cache-diagnosis-2026-04-07"],
    )

    if r.diagnostics is not None and r.diagnostics.cache_miss_reason is not None:
        print(f"Turn {i + 1} cache_miss_reason: {r.diagnostics.cache_miss_reason.type}")

    messages.append({"role": "assistant", "content": r.content})
    prev_id = r.id
```

> 運用の勘所: フィンガープリントは**短期間で失効**するため、診断は**時間的に近接したリクエスト間**で行うのが前提です。連続するターン間で毎回 `previous_message_id` を引き継ぐと、本番のキャッシュ効率劣化を「インシデント」として早期に拾えます（業界メディアでも「キャッシュミスを本番インシデント扱いする」設計思想として紹介されています）。

## 3. 会話途中 system メッセージ（Opus 4.8）

2026年5月28日、**Claude Opus 4.8** とともに **mid-conversation system messages**（会話途中 system メッセージ）が登場しました。これは `messages` 配列の中で、**user ターンの後に `role: "system"` メッセージを送れる**機能です（[配置ルール](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages#limitations)に従う）。

最大の利点は、**長時間セッションの途中で指示が変わっても、プロンプトキャッシュのヒットを維持できる**ことです。従来、会話途中で方針や制約を変えたい場合は先頭の system プロンプトを書き換える必要があり、それがキャッシュのプレフィックスを壊していました。会話途中 system メッセージなら、変更を**履歴の末尾側に追記**する形で表現できるため、前述の `system_changed` 型キャッシュミスを避けやすくなります。

- **対応モデル**: Claude Opus 4.8
- **beta ヘッダー**: 不要
- **補足（Opus 4.8 のキャッシュ）**: Opus 4.8 ではプロンプトキャッシュの**最小キャッシュ可能長が 1,024 トークン**に引き下げられており（Opus 4.7 より低い）、短めのプレフィックスもキャッシュ対象にしやすくなっています。

> Cache Diagnostics（第2章）と会話途中 system メッセージ（本章）は補完関係にあります。「指示変更をキャッシュを壊さず差し込む」手段（本章）と「壊れたときに原因を特定する」手段（第2章）を組み合わせると、長時間エージェントのキャッシュ運用が安定します。

> **【2026-07-15 追記】会話途中 system メッセージが正式 GA（ベータヘッダー不要）**: 2026年7月15日、会話途中 system メッセージが **Claude Fable 5 / Mythos 5 / Opus 4.8** 上で、**Claude API・Amazon Bedrock・Google Cloud のすべてで正式 GA** になりました（**ベータヘッダー不要**）。当初の Opus 4.8 中心・beta 扱いの記載はこれに合わせて読み替えてください。対応モデルが **Fable 5 / Mythos 5** の最上位クラスにも広がったことで、長時間・大規模タスクでも「指示変更をキャッシュを壊さず差し込む」運用が正式サポートになりました。出典: [Claude Platform リリースノート（2026-07-15）](https://platform.claude.com/docs/en/release-notes/overview)。

## 4. Refusal categories（拒否種別）と `stop_details`

2026年5月28日、拒否レスポンスの **`stop_details`** フィールドが公式に文書化されました。安全性分類器がリクエストを拒否すると、Messages API は `stop_reason: "refusal"` を返し、`stop_details` に次が含まれます。

- `category`: 拒否の種別（文書化当初は `cyber` / `bio` / `null`。現行ドキュメントでは `cyber` / `bio` / `frontier_llm` / `reasoning_extraction` / `general_harms` の5種と `null`。詳細は第21章）
- `explanation`: 人間可読の説明

これにより、アプリ側で**拒否の種類ごとに次のアクションを振り分ける（ルーティングする）**ことができます。例えば「`cyber` 系は社内ポリシー確認フローへ」「`null`（種別なし）は再プロンプト」といった分岐です。**beta ヘッダーは不要**です。

| `category` | 意味 | 想定アクション例 |
| --- | --- | --- |
| `cyber` | サイバー関連の安全制約による拒否 | ポリシー確認・人手レビューへエスカレーション |
| `bio` | 生物関連の安全制約による拒否 | 同上、用途確認 |
| `null` | 種別なしの拒否 | プロンプト言い換え・再試行 |

> **【2026-09-24 更新】以下の「課金されない」という記述は、`bio` / `frontier_llm` / `reasoning_extraction` の3カテゴリについては当てはまらなくなりました**（出力前の拒否でも課金が再開）。現在のルールは第21章を参照してください。
>
> 課金面の合わせ技（2026年6月時点の記述）: 2026年6月2日のリリースノートで、**出力が生成される前に `stop_reason: "refusal"` で返ったリクエストは Claude API では課金されない**ことが明記されました。さらに 2026年6月9日の Fable 5 では、別モデルで再実行する opt-in の `fallbacks` パラメータ（beta）や、`reasoning_extraction` という新カテゴリも追加されています（Fable 5 固有）。本記事の主対象は Messages API 一般機能のため詳細は割愛しますが、refusal ハンドリングは継続的に拡張されている領域です。

## 5. Advisor Tool（概要のみ・参照）

**Advisor Tool**（2026年4月9日 public beta、beta ヘッダー `advisor-tool-2026-03-01`）は、安価で高速な「エグゼキューター（実行役）」モデルに、高知能の「アドバイザー（助言役）」モデルを単一 API コール内でペアリングし、長期エージェントタスクの品質をアドバイザー単独に近づけつつトークン生成の大半を安いモデルで賄う機能です。2026年5月28日に Opus 4.8 対応、6月2日に出力上限を絞る `max_tokens` パラメータが追加されました。

本機能は専用記事で詳しく解説しているため、本記事ではここまでとします。詳細は [Advisor Tool ガイド](/mdTechKnowledge/blog/anthropic-advisor-tool-guide/) を参照してください。

## 6. 2026年6月後半の追加アップデート（コード実行・fast mode・レート制限）

5〜6月前半の機能群に続き、6月後半にも API 周りで3つの実務的な変更が入りました。

### `code_execution_20260120` が全公式SDKに対応（2026-06-18）

**Python・TypeScript・Go・Java・Ruby・PHP・C#** の各 SDK が、コード実行ツールの新バージョン **`code_execution_20260120`** に対応しました。**REPL 状態の永続化**に対応し、**プログラマティックツール呼び出し（programmatic tool calling）の最小バージョン**でもあります。ツールの `type` を `code_execution_20260120` に設定するだけで利用でき、**ベータヘッダーは不要**です（対応モデル: Fable 5 / Mythos 5 / Opus 4.5以降 / Sonnet 4.5以降）。

### Opus 4.7 の fast mode が廃止予告（2026-06-25・削除7/24）

Claude Opus 4.7 の fast mode（`speed: "fast"`）が非推奨化され、**2026年7月24日に削除**されます。削除後、`claude-opus-4-7` に `speed: "fast"` を付けたリクエストは**エラー**になります（standard 速度は引き続き利用可）。継続には **Opus 4.8 の fast mode** への移行が必要です（モデルIDを差し替えるだけ。fast 料金も 4.8 の方が安い）。詳細は [モデル廃止・移行ガイド](/mdTechKnowledge/blog/anthropic-model-deprecation-migration/) を参照。

### API レート制限の大改定（2026-06-26）

**Sonnet / Haiku のレート制限が Opus と同一水準**（RPM/ITPM/OTPM）に引き上げられ、利用ティアが **Start / Build / Scale の3段階に統合**されました。大半の組織は自動で上位ティアへ移行し、操作は不要・降格なしです。詳細・新ティアの数値は [Rate Limits API 完全ガイド](/mdTechKnowledge/blog/anthropic-rate-limits-api-guide/) を参照。

### MCP Tunnels 管理 API が Claude API へ移管（2026-06-22）

リサーチプレビュー中の **MCP Tunnels**（社内プライベートネットワーク上の MCP サーバーへパブリック公開なしで接続する機能）の管理 API が、**Admin API（`/v1/organizations/tunnels`）から Claude API（`/v1/tunnels`）へ移管**されました。新サーフェスは **`anthropic-beta: mcp-tunnels-2026-06-22`** ベータヘッダーと **`workspace:manage_tunnels`** WIF スコープを使用します。**旧 Admin API 側のエンドポイントも移行期間中は利用可能**なので、既存実装は猶予期間内に切り替えれば問題ありません。MCP Tunnels 自体の解説は [MCP アーキテクチャ詳細](/mdTechKnowledge/blog/mcp-architecture/) を参照。

### Code Execution Tool の SDK 対応言語が拡張（Go / Java / Ruby / PHP / C#）

**Code Execution Tool**（Claude がサンドボックス内でコードを書いて実行するツール）の SDK 対応言語が、従来の **Python・TypeScript に加えて Go / Java / Ruby / PHP / C#** へ拡張されました。これにより、各言語の公式 SDK からプログラマティックにツール呼び出しを行い、**REPL 状態の永続化**（実行間で変数・セッションを保持）を扱えます（各言語で対応の最低バージョンが指定されています）。あわせて **Web 検索ツールの取得対象に SEC 提出書類データが拡充**され、財務・企業調査系のワークロードでの一次情報アクセスが強化されました。

> 出典: [Anthropic Release notes](https://platform.claude.com/docs/en/release-notes/overview)

## 7. Workload Identity Federation（WIF）GA — 静的 API キーを OIDC トークンに置換（2026-06-17）

2026年6月17日、**Workload Identity Federation（WIF）が GA** となりました。長寿命の静的 API キー（`sk-ant-...`）を廃止し、**OIDC 準拠の ID プロバイダが発行する短命・スコープ付きトークン**でリクエスト時に認証できます。

| 項目 | 内容 |
|:---|:---|
| GA日 | 2026-06-17 |
| 対応範囲 | 全 Claude API エンドポイント＋各 SDK |
| 対応プロバイダ | AWS IAM ロール／GCP・Kubernetes サービスアカウント／Azure managed identity／GitHub Actions トークン／Okta ほか OIDC 準拠すべて |
| サービスアカウント | `svac_` プレフィックス。ワークロードごとに独自 ID・ロール・監査ログを付与 |
| 移行 | 既存 API キーと**並行利用可**（段階移行）。インタラクティブ用途は `ant auth login` |

CI/CD やクラウド実行環境で「API キーをシークレットに焼き込む」運用が不要になり、**鍵の共有・漏洩リスクを構造的に排除**できます。出典: [Workload Identity Federation 公式](https://claude.com/blog/workload-identity-federation)。

## 8. API キー有効期限設定（2026年7月）

Claude Console で API キー / Admin API キーを作成する際、**有効期限を指定**できるようになりました。

| 項目 | 内容 |
|:---|:---|
| 期限の選択肢 | プリセット（**3時間・1日・7日・30日**）／カスタム期間／**Never**（シークレットマネージャで自身がローテーションする鍵向け） |
| メール通知 | 有効期限が**14日以上**の鍵は**期限7日前**に通知。**7日以上**の鍵は**期限1日前**に通知（作成者宛） |
| Admin API での確認 | List API Keys / Get API Key の各エンドポイントが `expires_at` フィールドで期限を返す |
| Console 表示 | API keys テーブルに各キーの有効期限を表示 |

長寿命キーの放置は漏洩時の被害を広げる要因になりがちです。**「Never」を選べる余地を残しつつ、既定でローテーションを促す**設計になっており、Admin API で `expires_at` を監査すれば、組織内の期限切れ間近キーを一覧で把握できます。前述の Workload Identity Federation（短命トークン化）と合わせて、**長寿命の静的キー依存を段階的に減らす**という一連の流れの一部と位置づけられます。

## 9. Admin API User Management ベータ（2026年7月14日）

Claude Enterprise 組織向けに、**メンバー管理をダッシュボードではなく Admin API から行える**ベータ機能が公開されました。

| 項目 | 内容 |
|:---|:---|
| できること | メンバー一覧・email によるメンバー検索・ロール変更・削除・招待管理・グループ管理・カスタムロールの読み取り |
| beta ヘッダー | グループ／カスタムロール操作は `ce-user-management-2026-07-13` が必須 |
| 必要な権限 | `read:org_audit` スコープの Admin API キーがあれば、user-management 系の GET エンドポイントをすべて呼び出し可能 |

組織のメンバー管理を IdP（Entra ID / Okta 等）や社内ツールと同期させたい場合、これまでダッシュボード操作に限られていたメンバー変更をプログラムから自動化できるようになりました。

> **【2026-08-05追記】関連: Inference hooks（Claude Enterprise beta）**: 同じくEnterprise向けに、**推論実行前に組織のDLPサーバーへプロンプトをHTTPS POSTしallow/deny判定を受ける**仕組みが追加されました。Admin API User Managementが「誰が使えるか」を管理するのに対し、Inference hooksは「何を送信していいか」をリアルタイムで制御する機能です。詳細は [Claude Security Beta](/mdTechKnowledge/blog/claude-security-beta/) の「Inference hooks」節を参照してください。

## 10. HIPAA セルフサービス設定（2026年7月）

Claude Enterprise と Claude Platform 両方で、**HIPAA 対応の有効化がセールス経由不要のセルフサービスフロー**になりました。対象組織の管理者は、①BAA（Business Associate Agreement）のレビュー、②実装ガイドのダウンロード、③HIPAA 設定の有効化を**1つのフローで完結**できます。医療・ヘルスケア系のワークロードを扱う組織にとって、導入までのリードタイム短縮に直結する変更です。

## 11. Claude Opus 5 関連の API 新機能（2026年7月24日）

**Claude Opus 5**（`claude-opus-5`）のリリースに合わせて、Messages API に以下の新機能・破壊的変更が加わりました。モデル本体の詳細は [Claude Opus 4.8 完全ガイド](/mdTechKnowledge/blog/claude-opus-4-8-guide/) の後継案内を参照してください。

| 機能 | 内容 |
|:---|:---|
| **thinking disabled の制限（破壊的変更）** | `thinking: {"type": "disabled"}` は Opus 5 では **effort が `high` 以下の場合のみ**許容。`xhigh` / `max` と組み合わせると **400 エラー**（Opus 4.8 からの破壊的変更） |
| **Mid-conversation tool changes（beta）** | betaヘッダー `mid-conversation-tool-changes-2026-07-01` を指定すると、**会話の途中でツールを追加・削除してもプロンプトキャッシュを維持**できる（詳細は次項） |
| **`fallbacks` パラメータの `"default"` モード** | betaヘッダー `server-side-fallback-2026-07-01` が必須。拒否カテゴリ別に **Anthropic 推奨のフォールバックモデルを自動適用**（従来の `-2026-06-01` は明示リスト指定のみ対応） |

Opus 5 は 1M トークンコンテキストが**デフォルト兼上限**（縮小版バリアントなし）、最大出力 128k トークン、thinking が**デフォルトでオン**という仕様のため、既存の Opus 4.8 向け実装（特に `xhigh`/`max` effort と thinking disabled を組み合わせているコード）は切替前に見直しが必要です。

### Mid-conversation tool changes の詳細

`tools` 配列は、プロンプトキャッシュのハッシュ対象プレフィックスの中で **`system` フィールドよりもさらに先頭**に位置するため、`tools` を編集すると会話全体のキャッシュが無効化されます。Mid-conversation tool changes は、この問題を「会話途中 system メッセージ」と同じ発想で解決します。

仕組みは以下の通りです。

- `tools` 配列には**フルセットを最初に宣言**し、以降変更しない（＝キャッシュされるプレフィックスは不変のまま）
- `role: "system"` メッセージの `content` 配列に、`tool_addition`（ツールを提示） / `tool_removal`（ツールを撤回）ブロックを差し込むことで、**その時点以降にモデルへ提示するツールを動的に増減**できる
- 各ブロックの `tool` フィールドは**ツールの参照**であり、新規定義ではない: `{"type": "tool_reference", "name": "..."}` で `tools` 配列内の名前を参照。MCPコネクタのツールは `mcp_tool_reference`（`server_name`+`name`）または `mcp_toolset_reference`（`server_name`のみ、ツールセット丸ごと）で参照可能
- `tools` に**未宣言の名前を参照すると 400 エラー**
- `defer_loading: true` を付けて宣言したツールは会話冒頭では非表示になり、`tool_addition` で初めて提示される。`tool_removal` で撤回したツールも `tool_addition` で再提示可能

**対応モデル**: Claude Fable 5・Claude Mythos 5・Claude Opus 4.8・Claude Opus 5（Claude Sonnet 5 は非対応）。**対応プラットフォーム**: Claude API・Amazon Bedrock・Google Cloud。

```python
response = client.beta.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    betas=["mid-conversation-tool-changes-2026-07-01"],
    tools=[{
        "name": "get_weather",
        "description": "Get the current weather for a location.",
        "input_schema": {
            "type": "object",
            "properties": {"location": {"type": "string"}},
            "required": ["location"],
        },
    }],
    messages=[
        {"role": "user", "content": "Say OK."},
        # get_weather をこの時点以降のターンから撤回。tools 配列自体は
        # 変更しないため、それ以前のターンのキャッシュはそのまま有効。
        {
            "role": "system",
            "content": [{
                "type": "tool_removal",
                "tool": {"type": "tool_reference", "name": "get_weather"},
            }],
        },
    ],
)
```

出典: [Mid-conversation system messages and tool changes（公式ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages)

## 12. 2026年8月の小規模アップデート（refusal 課金の明確化・Advisor Tool `max_tokens`・Compliance API拡張・EU AI Actウォーターマーキング）

2026年8月のリリースノートで、次の4点が追加・明確化されました。

- **拒否時の課金廃止の一般化**: `stop_reason: "refusal"` で **Claude が出力を一切生成せずに終了したリクエストは課金されない**ことが明記されました。第5章の脚注で触れた6月2日の記述（「出力が生成される前に refusal で返った場合は課金されない」）を**追認・一般化**するもので、安全性分類器による拒否のコストリスクを気にせずリトライ/ルーティング設計ができます。**【2026-09-24 更新】ただしこの一般化は、9月24日に `bio` / `frontier_llm` / `reasoning_extraction` の3カテゴリで課金が再開されたため、現在は当てはまりません（第21章）。**
- **Advisor Tool に `max_tokens` パラメータ追加**: アドバイザーモデル（助言役）の**呼び出し単位で出力量に上限**を設定できるようになりました。助言が長くなりがちなケースでの**レイテンシとコストの削減**が狙いです。Advisor Tool 自体の解説は [Advisor Tool ガイド](/mdTechKnowledge/blog/anthropic-advisor-tool-guide/) を参照してください。
- **Compliance API が Cowork・Claude Code を統合カバー**: 従来 claude.ai チャットが中心だった Compliance API の対象範囲が、**Cowork と Claude Code（デスクトップ／Web／モバイル／CLI）にも拡大**されました。監査・eDiscovery の実務で、セッション内容とメタデータを**一元的に取得**できるようになり、エンタープライズのガバナンス要件（第9章の Admin API User Management とあわせて、組織のメンバー管理・利用状況把握の両輪）に応える形です。
- **EU AI Act 対応のウォーターマーキング実装**: AI が生成したテキストに対する**ウォーターマーキング（電子透かし）**が実装されました。EU AI Act が求める AI生成コンテンツの識別可能性要件への対応で、EU域内でのエンタープライズ利用における規制対応の一環です。

## 13. 2026年8月19〜20日の大型アップデート — Computer/Browser use tool GA・Files/Skills/Admin API GA・Python SDK v1.0

2026年8月19〜20日にかけて、Anthropic Platformのツール群・API群で大型リリースが集中しました。ベータヘッダーが不要になる「GA昇格」が複数同時に起きた点が特徴です。

### Computer use tool が GA（2026-08-19）

`computer_toolset_20260801` として**正式GA**、betaヘッダーが不要になりました。**1ターンに複数アクションをまとめるバッチアクション**、既定で有効になった**`zoom`**、`configs`での**per-member（メンバー単位）設定**が追加されています。

### Browser use tool が新登場（2026-08-19）

`browser_toolset_20260801` として**新規ツール**が公開されました。Computer use tool（デスクトップ画面全体をスクリーンショット+クリックで操作）とは異なり、**アクセシビリティツリーでページを読み取り、要素を直接参照して操作**します。フォーム入力・タブ管理・ダウンロード報告などがサポートされます。対応モデルは Claude Fable 5 / Mythos 5 / Opus 5 / Sonnet 5 / Opus 4.8。詳細は公式ドキュメントを参照してください。

### Files API が GA（2026-08-19）

`files-api-2025-04-14` の**betaヘッダーが不要**になりました。ファイルの有効期限を `expires_in_seconds` / `expires_at` で設定でき、一覧取得は `page` / `next_page` によるページネーションと `ids[]` フィルタが標準仕様になっています。

### Agent Skills（Skills API）が GA（2026-08-19）

`skills-2025-10-02` の**betaヘッダーが不要**になりました。

### Admin API user-management が GA（2026-08-19）

第9章で紹介した Admin API User Management ベータの `anthropic-beta: ce-user-management-2026-07-13` ヘッダーが**不要**になり、Enterprise（claude.ai）組織のメンバー管理エンドポイントが正式GAとなりました。

### `anthropic-workspace-id` レスポンスヘッダー追加

APIレスポンスに **`anthropic-workspace-id`** ヘッダーが追加され、リクエストがどのワークスペースに属するかをレスポンス側からも確認できるようになりました。

### Python SDK v1.0（2026-08-20）— 重大な破壊的変更に注意

Anthropic 公式 Python SDK のメジャーバージョン **v1.0** がリリースされました。**既存コードの動作に直結する破壊的変更が多数**含まれるため、アップグレード前に必ずマイグレーションガイドを確認してください。

| 変更 | 内容 |
|:---|:---|
| HTTPクライアント | `httpx` → **`httpx2`**（API互換フォーク）へ移行 |
| Text Completions API | **削除** |
| Messages APIパラメータ | `temperature` / `top_p` / `top_k` パラメータが**削除** |
| Tool runner | client-side **`compaction_control`** が削除 |
| Python バージョン | **3.10以上が必須**に |
| 非同期クライアント | `.with_raw_response` が **`await response.parse()`** 必須化 |
| `AnthropicBedrock` | AWSリージョン未設定時に**エラー化**（従来はデフォルトリージョンにフォールバック） |

破壊的変更が広範囲にわたるため、本記事の対象範囲（Messages API機能）を超える詳細な移行手順は、SDKリポジトリの [MIGRATION.md](https://github.com/anthropics/anthropic-sdk-python/blob/main/MIGRATION.md) を参照してください。

出典: [Anthropic Platform リリースノート（2026-08-19/20）](https://platform.claude.com/docs/en/release-notes/overview)

## 14. 2026年8月26日のアップデート — Compliance API対象セッション拡大・Admin APIが全主要SDKで`client.beta.organization`化

2026年8月26日（JST: 8月27日）のリリースノートで、コンプライアンス・組織管理まわりに2件の更新がありました。

- **Compliance API の Cowork・Claude Code 対応がベータ卒業**: 第12章で紹介した Cowork・Claude Code セッションへの対象拡大が正式GAとなりました。加えて、**Claude Science**（[専門記事](/mdTechKnowledge/blog/claude-science-ai-workbench/)参照）と **Microsoft 365 統合**（Excel／PowerPoint／Word／Outlook）のセッションも Compliance API のカバー対象に加わりました（こちらはベータ）。監査・eDiscovery で取得できるセッション種別がさらに広がっています。
- **Admin API が全主要SDKで `client.beta.organization` として利用可能に**: 第9章で紹介した Admin API（組織メンバー・招待・ワークスペース・APIキー・レート制限レポート・Workload Identity Federation・CMEK）が、**ant CLI** に加えて Python／TypeScript／C#／Go／Java／PHP／Ruby の各公式SDKで `client.beta.organization` 名前空間から直接呼び出せるようになりました。従来は素のHTTPリクエストや限定的なSDKサポートに頼る必要がありましたが、主要言語で統一的なクライアントコードが書けます。

出典: [Anthropic Platform リリースノート（2026-08-26）](https://platform.claude.com/docs/en/release-notes/overview)

## 15. 2026年8月27日のアップデート — Files/Skills APIがGA・Console個人/サービスアカウントキー追加

2026年8月27日（JST）のリリースノートで、開発者体験まわりに2件の更新がありました。

- **`client.beta.files` / `client.beta.skills` がbetaヘッダー不要に**: Python 1.2.0・TypeScript 0.122.0・Go 1.68.0など各公式SDKで、Files APIとAgent Skills APIがbetaヘッダーなしで呼び出せるようになりました（第13章で紹介したAPI自体のGAに続く、SDK側の追従）。あわせて `BetaSkill`（コンテナ内Skill参照の型）が **`BetaContainerSkill`** にリネームされています。既存コードでこの型名を参照している場合は更新が必要です。
- **Claude ConsoleにPersonal keysとService account keysを追加**: 従来のワークスペースAPIキーに加え、**個人に紐づくキー**と**サービスアカウントに紐づくキー**を発行できるようになりました。組織アカウントにリンクされ、**アカウント削除時に自動的に無効化**される点が特徴です。スコープは**ワークスペース単位**または**Admin API横断**で選択可能で、「誰が発行したキーか」の追跡性が向上します。

出典: [Anthropic Platform リリースノート（2026-08-27）](https://platform.claude.com/docs/en/release-notes/overview)

## 16. 2026年9月1日のアップデート — Claude Fable 5.1/Mythos 5.1 リリースに伴うAPI仕様変更

2026年9月1日、**Claude Fable 5.1（`claude-fable-5-1`）・Claude Mythos 5.1（`claude-mythos-5-1`）**がリリースされました。モデル自体の詳細は [Claude Fable 5.1 / Mythos 5.1 完全ガイド](/mdTechKnowledge/blog/claude-fable-5-1-mythos-5-1-guide/) に譲り、ここではMessages APIの**仕様変更点**を整理します。

- **`tool_choice` の `"any"`/`"tool"` が非対応**: Fable 5.1・Mythos 5.1では、`tool_choice`に`"any"`または`"tool"`を指定すると**400エラー**になります（`"auto"`/`"none"`は従来どおり）。スキーマ準拠のツール入力を保証したい場合は、strict tool useまたはstructured outputsで代替してください。
- **thinking blocksの保持ルールが変更**: Fable 5.1・Mythos 5.1が生成した thinking block は、**生成元と同じモデルか、それより新しいモデルでのみ保持**されます。古いモデルへ会話を渡すと、APIがそのthinking blockを破棄します（Opus 5・Fable 5・Mythos 5・それより古いモデルからは引き続き受理可能）。
- **thinking display に新モード `"updates"` 追加（ベータ）**: `thinking.display`の3つ目の値として`"updates"`が追加されました（`thinking-display-updates-2026-08-18`ベータヘッダー必須）。推論内容自体は空の`thinking`フィールドで返り、代わりに**ツール呼び出し間の短い進捗更新がテキストとして**返されます（ツール呼び出し前は最大1つのthinkingブロックのみ）。
- **キャッシュ読み取り価格が90%削減**: Fable 5.1・Mythos 5.1の入出力価格は Fable 5 と同額（$10/$50 per MTok）ですが、**キャッシュ読み取りのみ $0.25/MTok**（通常の0.025倍）に大幅値下げされています。
- **Per-Message Effort（ベータ）**: Fable 5.1・Mythos 5.1・Opus 5で、メッセージの`output_config.effort`（`"high"`/`"max"`）をターンごとに変更可能に（ヘッダー: `mid-conversation-output-config-2026-07-01`）。ターン間でプロンプトキャッシュは保持されます。
- **Turn-Scoped System Messages（ベータ）**: `role: "system"`メッセージに`clear_at: "next_user_message"`を指定すると、**そのターン限りで自動的に消去されるリマインダー**を挿入できます（ヘッダー: `mid-conversation-system-clear-2026-08-21`）。従来のsystemメッセージは会話全体に残り続けプロンプトキャッシュを壊す要因になっていましたが、この方式では**トークンコストなし・プロンプトキャッシュも無効化なし・後続のthinking blockにも影響なし**で「今回のターンだけ効く指示」を出せます。
- **データ保持要件はFable 5と同様**: 30日データ保持が必須で、Anthropicの明示許可がない限りゼロデータ保持（ZDR）契約では利用できません。
- **テキストウォーターマーク・C2PA Content Credentials**: Fable 5.1・Mythos 5.1のテキスト出力にはAnthropicのテキストウォーターマークが付加され、コード実行ツール経由で生成された画像・動画にはC2PA Content Credentialsが付与されます。
- **`anthropic-version`ヘッダーがAdmin API・Enterprise Analytics API・Compliance APIでも必須化**: 従来Messages APIでは必須だったこのヘッダーが、管理系API群でも明示的に要求されるようになりました。省略していた既存の管理系API呼び出しは、このタイミングで失敗し得るため注意してください（詳細は [Anthropic Enterprise Analytics API 完全ガイド](/mdTechKnowledge/blog/anthropic-enterprise-analytics-api/) も参照）。

出典: [Anthropic Platform リリースノート（2026-09-01）](https://platform.claude.com/docs/en/release-notes/overview)

## 17. 2026年9月3日のアップデート — Per-Message EffortがGoogle Cloudにも対応

前章の **Per-Message Effort（ベータ）** は2026年9月1日時点でClaude API・Amazon Bedrock・Microsoft Foundryが対象でしたが、2026年9月3日に**Google Cloud（Vertex AI）**にも対応が拡大されました。対応モデル（Claude Fable 5.1・Claude Mythos 5.1・Claude Opus 5）とベータヘッダー（`mid-conversation-output-config-2026-07-01`）は前章と同一です。マルチクラウドでモデルを使い分けている場合も、プラットフォームを問わず同じ運用でメッセージ途中のeffort変更が可能になります。

出典: [Anthropic Platform リリースノート（2026-09-03）](https://platform.claude.com/docs/en/release-notes/overview)

## 18. 2026年9月14日のアップデート — On-demand conversation compaction（会話の任意タイミング圧縮）

**Messages API に、会話を任意のタイミングで圧縮できる新機能**が追加されました。ベータヘッダー **`compact-2026-09-04`** で有効化します。

従来のcompaction（`compact-2026-01-12`）は**トークン数のしきい値到達で自動発火**する方式でしたが、on-demand compactionは**開発者側が任意のタイミングでリクエスト**する方式です。公式ドキュメントの説明:

> 「`compact-2026-09-04`ベータヘッダーを使うと、任意のタイミングでサマリーをリクエストできます。このリクエストは会話のターンとは別物で、サマリーのみを返すため、バックグラウンドで実行できます。ブロックが届いたら、それが要約したメッセージ群と差し替えます」

主な特徴:

- **トップレベルの`compaction`パラメータを送信**すると、APIは送信したメッセージ群を要約した**署名付き（signed）`compaction`ブロック**を返す
- 後続のリクエストでは、要約対象だったメッセージの代わりに**このブロックを先頭に送信**する
- **圧縮タイミングは開発者が選択でき、バックグラウンド実行も可能**
- **直近のターンは一字一句そのまま保持**した状態で要約後に付け足せる
- **preserved thinking対応モデルでは、保持したターンのthinkingが有効なまま**使える

対応モデル・プラットフォームは執筆時点で変動があり得るため、正確な対応範囲は[公式ドキュメント](https://platform.claude.com/docs/en/build-with-claude/compaction)で確認してください。

出典: [Anthropic Platform リリースノート（2026-09-14）](https://platform.claude.com/docs/en/release-notes/overview) / [Compaction（公式ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/compaction)

## 19. 2026年9月18日のアップデート — Compliance APIがClaude in Chromeセッションに対応

**Compliance API**のローカルセッションエンドポイントが、**Claude in Chrome（Chromium拡張機能）のセッショントランスクリプトも返す**ようになりました（`product_surface`の値が`claude_in_chrome`）。

- **Claude Enterprise組織向けベータ**
- 既存の**Compliance Access Key**と**`read:compliance_user_data`スコープ**でそのまま利用可能（追加のキー発行は不要）

`product_surface`フィールドは、2026年8月26日のClaude Science（`claude_science`）・Claude for Microsoft 365（`office_agents`始まり）対応に続く形で、監査対象の製品面を拡張し続けているパターンの一つです。

出典: [Anthropic Platform リリースノート（2026-09-18）](https://platform.claude.com/docs/en/release-notes/overview) / [Compliance API（公式ドキュメント）](https://platform.claude.com/docs/en/manage-claude/compliance-api)

## 20. 2026年9月22〜23日のアップデート — Claude Opus 5.5リリースに伴うAPI変更・Inline tools beta・Cache Diagnostics GA

### Claude Opus 5.5（`claude-opus-5-5`）リリース（2026-09-22）

新モデル**Claude Opus 5.5**がリリースされました。1Mトークンコンテキスト（デフォルト）・最大出力128Kトークン・常時オンのAdaptive Thinking、価格は**$4/$20 per MTok**（Opus 5は$5/$25）。Claude API・Amazon Bedrock・Claude Platform on AWS・Google Cloud・Microsoft Foundryに同時対応。モデル自体の詳細は[Claude Opus 5 完全ガイド](/mdTechKnowledge/blog/claude-opus-5-guide/)を参照してください。

**API破壊的変更**（公式ドキュメントより）:

- **thinkingを無効化できない**: `thinking: {"type": "disabled"}`および`thinking: {"type": "enabled", ...}`の明示指定はいずれも**400エラー**。`thinking`フィールド自体を省略し、思考の深さは`effort`パラメータで制御する
- **`tool_choice`の`any`/`tool`が非対応**: Fable 5.1と同様に400エラー。`auto`とstrict tool useの組み合わせに移行する
- **computer useツールの版指定**: Claude APIとGoogle Cloudでは`computer_toolset_20260801`が必須（旧`computer_20251124`は400エラー）。Amazon Bedrockでは`computer_20251124`が引き続き動作

**Fast mode（research preview）**もOpus 5.5向けにClaude APIで利用可能になりました。

出典: [Anthropic Platform リリースノート（2026-09-22）](https://platform.claude.com/docs/en/release-notes/overview) / [Migration guide: Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide)

### Inline tools（ベータ、2026-09-22）

会話途中のsystem メッセージの中で**ツール定義そのものを変更**できるベータ機能が追加されました。ベータヘッダー **`inline-tools-2026-09-15`**。

- `tool_addition`ブロックに**ツールの完全な定義**（`tool: {"type": "tool_definition", "definition": {...}}`）を含められる
- **`tools`配列を編集せずに**、ツールの追加・スキーマ変更・サーバーツールの新バージョンへの切り替えが可能（プロンプトキャッシュを無効化しない）
- 同ヘッダーは参照によるツールの追加・削除もカバー
- MCPコネクタの**`mcp-client-2026-09-15`ベータヘッダーと併用**すると、定義にMCPツールセットを指定可能。レスポンスは各サーバーが取得したツール一覧を`mcp_tool_listing`ブロックとして記録し、それを送り返すことでリストを固定できる

第16〜17章で紹介した会話途中system メッセージ・Mid-conversation tool changesの発展形として、**ツール定義自体の途中変更**という新しい柔軟性が加わった形です。

出典: [Anthropic Platform リリースノート（2026-09-22）](https://platform.claude.com/docs/en/release-notes/overview) / [Mid-conversation system messages（公式ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages#define-tools-in-a-message-beta)

### Cache DiagnosticsがGA（2026-09-23）

第1章で紹介した**Cache Diagnostics**が、Claude APIで正式GAになりました。**`cache-diagnosis-2026-04-07`ベータヘッダーが不要**になり、Messagesリクエストに`diagnostics`オブジェクトを含めるだけでオプトインできます（旧ヘッダーを送るリクエストも引き続き動作）。あわせて`POST /v1/messages`のレスポンスには**常に`diagnostics`フィールドが含まれる**ようになり（`diagnostics`オブジェクトを送らなかった場合は`null`）、キャッシュ診断が標準機能として組み込まれた形です。

出典: [Anthropic Platform リリースノート（2026-09-23）](https://platform.claude.com/docs/en/release-notes/overview) / [Cache diagnostics（公式ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics)

## 21. 2026年9月24日のアップデート — Refusal課金の再開（3カテゴリ）・Compliance API Activity Feedの変更

### Refusal課金が3カテゴリで再開

2026年9月24日、出力が生成される前に返る拒否（`stop_reason: "refusal"`）のうち、**`stop_details.category` が `"bio"`・`"frontier_llm"`・`"reasoning_extraction"` のもの**について、**課金が再開**されました。公式の説明は次のとおりです。

> We're resuming billing for refusals that arrive before any output when stop_details.category is "bio", "frontier_llm", or "reasoning_extraction", the categories where we measure low volumes of false positives. Mid-stream refusals were already billed.
> （`stop_details.category` が `bio`・`frontier_llm`・`reasoning_extraction` で、出力前に届く拒否の課金を再開する。誤検知の量が少ないと測定しているカテゴリである。ストリーム途中の拒否は、すでに課金されていた）

**カテゴリ別の扱い**（現行ドキュメントの表）:

| `category` | 意味 | 出力前の拒否の課金 |
|:---|:---|:---:|
| `cyber` | マルウェアやエクスプロイトの開発など、サイバー被害を可能にしうる依頼（無害なセキュリティ作業でも該当しうる） | 課金されない |
| `bio` | 危険な実験手法など、生物学的被害を可能にしうる依頼（有益なライフサイエンス作業でも該当しうる） | **課金される** |
| `frontier_llm` | 競合AIモデルの開発を支援しうる依頼（商用規約で制限。無害な機械学習作業でも該当しうる） | **課金される** |
| `reasoning_extraction` | モデルの内部推論を応答テキストに再現させる依頼（構造化された形で得たい場合は adaptive thinking を使う） | **課金される** |
| `general_harms` | 上の4種以外の利用ポリシー領域 | 課金されない |
| `null` | 名前付きカテゴリに対応しない拒否 | 課金されない |

**課金の詳細**（`How refusals are billed`）:

- **課金額**: 出力前の拒否でも、対象カテゴリなら**通常のリクエストと同じく、実行したモデルの料金**で課金される。`content` は空で、トークン数は `usage` に出る。
- **レート上限**: 課金の有無にかかわらず、**出力前の拒否もレート上限に算入**される。
- **ストリーム途中の拒否**: 入力トークンと、すでにストリームした出力が**通常料金で課金**される（従来どおり）。
- **フォールバック併用時**: 拒否がストリーム途中だった場合、または課金対象カテゴリだった場合は、**拒否したリクエストとフォールバックのリクエストの両方が課金**される。フォールバッククレジットは、フォールバック側のプロンプトキャッシュミス分を補填する仕組みで、この点は変わらない。
- **適用範囲**: Claude API・Amazon Bedrock・Claude Platform on AWS・Google Cloud・Microsoft Foundry の**全プラットフォーム**。
- **将来の変更**: 誤検知率の測定と改善に応じて、**課金対象のカテゴリは変わりうる**。

**実務への影響**:

- 第5章・第12章で「拒否は課金されないのでリトライ設計のコストを気にしなくてよい」と書いた前提は、**上の3カテゴリでは崩れました**。生命科学・機械学習開発・推論内容の出力を扱うワークロードでは、拒否1回ごとの課金を見積もりに入れてください。
- `reasoning_extraction` は、**内部推論をテキストで出させる指示**が原因になります。推論の可視化が目的なら、指示で引き出すのではなく adaptive thinking を使ってください。
- 正当なライフサイエンス業務で `bio` の拒否が多い場合は、緩和された安全策が使える [Life Sciences Verification Program](/mdTechKnowledge/blog/claude-security-beta/)（別記事で解説）の対象かどうかを確認する価値があります。

出典: [Anthropic Platform リリースノート（2026-09-24）](https://platform.claude.com/docs/en/release-notes/overview) / [Refusals and fallback（公式ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)

### Compliance API: Activity Feedが名称・タイトルを返さなくなった（破壊的変更）

同日、**Compliance API の Activity Feed** から、ファイル名・プロジェクトドキュメント名・アーティファクトのタイトルが**返らなくなりました**。

> The filename and title fields on file, project document, and artifact activities are now always empty or omitted, including on activities recorded before this change.
> （ファイル、プロジェクトドキュメント、アーティファクトの各アクティビティの `filename` と `title` フィールドは、この変更より前に記録された分も含め、常に空か省略される）

- **影響**: 名称・タイトルを画面やレポートに表示している監査・可視化ツールは、**過去分を含めて空欄になる**。
- **対処**: アクティビティに含まれる**IDから名称・タイトルを引く**。そのために、**`read:compliance_user_data` スコープを持つ Compliance Access Key** を使う。

### Compliance API: Claude for Microsoft 365 のセッションがGA

同日、Compliance API のローカルセッション用エンドポイントが、**Claude for Microsoft 365 のセッション**（Excel・PowerPoint・Word・Outlook。`product_surface` が `office_agents` で始まる値）について**ベータを卒業**しました。第14章・第19章で触れた「Claude Science・Claude for Microsoft 365 はベータ」という状況のうち、Microsoft 365 側は**GA**になった形です。

出典: [Anthropic Platform リリースノート（2026-09-24）](https://platform.claude.com/docs/en/release-notes/overview) / [Sessions on users' machines（Compliance API）](https://platform.claude.com/docs/en/manage-claude/compliance-sessions)

## 22. 2026年9月28日のアップデート — Claude Sonnet 5.5 リリースと5つの破壊的変更

### Claude Sonnet 5.5（`claude-sonnet-5-5`）リリース

**2026年9月28日**、Claude Sonnet 5.5 が Claude API・Amazon Bedrock（`anthropic.claude-sonnet-5-5`）・Claude Platform on AWS・Google Cloud・Microsoft Foundry で提供開始されました。価格は Sonnet 5 と同じ **$2/$10 per MTok**（キャッシュ読取は発売時 $0.20 で、2026-10-07 に $0.10 へ値下げ。Batch 50%引き）、コンテキストは 1M、最大出力は 128K（Batch API はベータヘッダー `output-300k-2026-03-24` で 300K）です。モデル一覧では Sonnet 5 が Legacy に移りました。キャッシュ可能な最小プロンプト長は 512 トークン（Sonnet 5 は 1,024）です。

### Sonnet 5 からの破壊的変更は5点

Opus 5.5（第20章）の4点とは内容が異なります。

1. **thinking を切るには `between_tools` を使う**: `thinking: {"type": "disabled"}` と `{"type": "enabled", "budget_tokens": N}` は400エラー。事前の thinking を切りたい場合は `between_tools`（effort が `high` 以下のときだけ）を使う
2. **`tool_choice` の `any` / `tool` が使えない**（400エラー。`auto` と strict tool use に置き換える）
3. **thinking ブロックがモデルと会話に紐付く**: 2026-08-31以降に作成したアカウントでは、履歴を書き換えてからブロックを再送すると400エラー。Sonnet 5.5 の thinking ブロックは、生成したアカウント（またはリンクされたアカウント）でしか使えない
4. **Claude API と Google Cloud で `computer_20251124` が使えない**（`computer_toolset_20260801` へ移行。Bedrock は旧ツールのまま使える）
5. **advisor tool で Opus 4.8・Opus 4.7・Sonnet 5・Haiku 5.5 を助言役に指定できない**（Haiku 5.5 は2026-10-07のリリース後に追加）

エラーにはならない変化として、Opus 5.5 と同じく、ツール呼び出しの間のテキストが `thinking` ブロックで返ります。temperature・top_p・top_k を既定以外にすると400エラーになる点も同じです。

### 拒否カテゴリとフォールバック

`stop_details.category` の拒否カテゴリは cyber / bio / frontier_llm / reasoning_extraction / general_harms の5つです。サーバー側フォールバック（`fallbacks: "default"`、ベータ）が Sonnet 5 で再試行するのは **cyber と frontier_llm だけ**です。Sonnet 5.5 は Sonnet として初めて、最上位モデル向けのサイバー分野の safeguard を搭載しており、リスクの高いサイバー系のタスクは Sonnet 5 に切り替わります。

> **補足**: この時期に報じられた「キャッシュ診断の GA」は2026-09-23、「会話途中の system メッセージでツールを定義してもキャッシュが壊れない」機能は2026-09-22の Inline tools（ベータ）で、どちらも第20章で解説済みです。モデル概要は [Claude Sonnet 5 完全ガイド](/mdTechKnowledge/blog/claude-sonnet-5-guide/) の追記を参照してください。

出典: [Claude Sonnet 5.5 — Anthropic 公式発表](https://www.anthropic.com/claude-sonnet-5-5)（2026-09-28） / [Claude Sonnet 5.5 モデルページ](https://platform.claude.com/docs/en/models/sonnet-5-5/overview) / [What's new in Claude Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5) / [Platform リリースノート（2026-09-28）](https://platform.claude.com/docs/en/release-notes/overview)

## 23. 2026年9月30日のアップデート — Claude Sonnet 4.5 の廃止通知

**2026年9月30日（PT）**、`claude-sonnet-4-5-20250929`（Claude Sonnet 4.5）の廃止がアナウンスされました。公式の文言は次のとおりです。

> We announced the deprecation of the Claude Sonnet 4.5 model (`claude-sonnet-4-5-20250929`), with retirement on the Claude API scheduled for November 30, 2026. We recommend migrating to Claude Sonnet 5.5.

- **リタイア予定日**: **2026年11月30日**（Claude API）
- **推奨移行先**: 前章で解説した **Claude Sonnet 5.5**（`claude-sonnet-5-5`）
- モデル廃止の管理一般については [Anthropic モデル廃止スケジュール & 移行ガイド](/mdTechKnowledge/blog/anthropic-model-deprecation-migration/) に詳細を整理しています

出典: [Anthropic Platform リリースノート（2026-09-30）](https://platform.claude.com/docs/en/release-notes/overview)

## 24. 2026年10月1〜8日のアップデート — Claude Haiku 5.5 リリース・Models APIの新フィールド・Sonnet 5.5のキャッシュ読取値下げ

### Claude Haiku 5.5（`claude-haiku-5-5`）リリース（10月7日）

**2026年10月7日（PT）**、高ボリューム・低レイテンシ向けの **Claude Haiku 5.5** が Claude API・Amazon Bedrock（`anthropic.claude-haiku-5-5`）・Claude Platform on AWS・Google Cloud・Microsoft Foundry で提供開始されました。分類・ルーティング・抽出・サブエージェント用途を想定したモデルで、モデル概要では最速（Fastest）に位置付けられています。

| 項目 | Claude Haiku 5.5 | （参考）Haiku 4.5 |
|------|------------------|-------------------|
| コンテキスト | **1M トークン** | 200k |
| 最大出力 | **128k トークン**（Batch API ベータで 300k） | 64k |
| 入力価格 | **$0.10 / MTok**（100,000トークン超のプロンプトは $0.50） | $1 |
| 出力価格 | **$0.50 / MTok**（100,000トークン超のプロンプトは $2.50） | $5 |
| キャッシュ読取 | $0.01 / MTok（100,000トークン超は $0.05） | — |
| Batch API | 入出力とも 50% 引き | — |
| 思考 | Adaptive thinking（既定オン）＋ `effort`（既定 `medium`） | 手動 extended thinking |
| 知識カットオフ | 2026年6月 | — |

入力・出力とも Haiku 4.5（$1/$5）の **10分の1** 水準です。ただし価格は**プロンプト長で2段階**になっており、100,000トークンを超える長いプロンプトでは単価が5倍になる点に注意が必要です。退役は**2027年10月7日より前にはならない**とされています。

### Haiku 4.5 からの移行で壊れる点

Haiku 4.5 向けのコードは、モデル ID を差し替えるだけでは動かない場合があります。

1. **`budget_tokens`（手動 extended thinking）は400エラー**。adaptive thinking へ置き換える
2. **`temperature` / `top_p` / `top_k` を既定以外にすると400エラー**。指定を外す
3. **assistant メッセージの prefill は400エラー**。`messages` は user ターンで終える
4. **computer use は `computer_toolset_20260801` が必要**（Claude API・Google Cloud で `computer_20250124` は不可）
5. **前のターンを書き換えると thinking ブロックが無効化される**。thinking を送り返す場合は会話を追記のみにする

エラーにはならない変化として、**応答が `thinking` ブロックから始まることがある**（adaptive thinking が既定オンのため、位置ではなく `type` でブロックを選ぶ）、**thinking の本文は既定で省略される**（要約を受け取るには `thinking.display` を `"summarized"` に）、そして **同じテキストが Haiku 4.5 より約30%多いトークンとして数えられる**（Claude 4.7 以降と同じ新トークナイザー）点があります。トークン換算の見積もりと `max_tokens` の見直しが必要です。thinking ブロックは、生成したアカウント（またはリンクされたアカウント）でしか使えません。

> **単価だけで比べない**: 新トークナイザーにより同じ文章でトークン数が約30%増えるため、「$1→$0.10 で10分の1」という名目の比較より、実効コストの削減幅は小さくなります。実際の請求は自社データで再計測して見積もってください。

### Sonnet 5.5 のキャッシュ読取価格を半額に（10月7日）

同日、**Claude Sonnet 5.5 のプロンプトキャッシュ読取価格が $0.20 から $0.10 / MTok に引き下げられました**（基準入力価格の 0.1倍 → 0.05倍）。キャッシュ書き込みなど他の価格は変更ありません。第22章で触れた「キャッシュ読取 $0.20」は、この日以降は $0.10 になります。

### Models API の新フィールド（10月1日・5日・6日）

`GET /v1/models` と `GET /v1/models/{model_id}` に、モデルを機械的に選別するためのフィールドが段階的に追加されました。

| 日付 | フィールド | 内容 |
|------|-----------|------|
| 10月1日 | `line` | モデルが属するラインを返す（Claude Opus 4.5 と Opus 4.6 はともに `opus`）。モデル ID を文字列解析せずにグルーピングできる。どのラインにも属さないモデルは `null` |
| 10月5日 | `capabilities.thinking.types.disabled` | `thinking: {type: "disabled"}`（思考オフ）を受け付けるモデルかどうか |
| 10月6日 | `capabilities.server_tools` | Web検索・コード実行ツールを受け付けるか。コード実行は `capabilities.server_tools.code_execution` で確認（トップレベルの `capabilities.code_execution` は「コードがリクエスト内の他のツールを呼べるか」を表す） |

第22章の Sonnet 5.5 のように「thinking を切る方法がモデルごとに違う」状況では、`capabilities.thinking.types.disabled` を見て分岐するほうが、モデル名のハードコードより安全です。

### その他（10月7〜8日）

- **Python / TypeScript SDK に browser use tool・computer use tool 用のクラス（ベータ）が追加**: クラスを継承し、自前のブラウザ／デスクトップ自動化に対してツールごとに1メソッドを書く方式。ツールループ、ブラウザ向けの URL・ファイルポリシー、承認コールバックは SDK が実行する
- **Claude Max・Team プランに月次 API クレジットが付与**: 受け取り方は公式の「API credits for Max and Team plans」を参照（プラン面の詳細は[全プラン費用比較](/mdTechKnowledge/blog/claude-plans-cost-comparison-2026-09/)）
- **Managed Agents の `allowed_hosts` が `web_search` / `web_fetch` にも適用**（`limited` ネットワーク時）。詳細は[Claude Managed Agents 簡易ガイド](/mdTechKnowledge/blog/claude-managed-agents-guide/)を参照
- **Compliance API のチャット系エンドポイントが、統合された Claude 体験（unified Claude experience）のチャットも返すように**（10月8日。Claude Enterprise 向けベータ、既存の Compliance Access Key で利用可）
- **Dreams（リサーチプレビュー）が Opus 5.5・Fable 5.1・Sonnet 5.5 に対応**（10月1日）

出典: [Anthropic Platform リリースノート（2026-10-01〜10-08）](https://platform.claude.com/docs/en/release-notes/overview) / [Claude Haiku 5.5 モデルページ](https://platform.claude.com/docs/en/models/haiku-5-5/overview) / [What's new in Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/whats-new-haiku-5-5)

## 25. 2026年10月9〜15日のアップデート — Managed Agents の Dynamic workflows・OpenTelemetry export・Opus 5.5 fast mode の正式提供

### OpenTelemetry export（ベータ、10月14日）

**Messages API のリクエストと Claude Managed Agents のセッションを、自社のオブザーバビリティ基盤でトレース**できるようになりました（ベータ）。

- **SDK 側**: Claude SDK が Python・TypeScript・C#・Go・Java・PHP・Ruby でスパンを出力する
- **API 側**: Claude Console で **OpenTelemetry の送信先（destination）を追加**すると、API からもスパンが得られる
- Claude Code でも同時期に OpenTelemetry まわりの拡張が続いている（`api_request` イベントへのキャッシュ書き込みの寿命別トークン数、`tool_decision` への auto mode クラシファイア判定の追加など。[Claude Code バージョン履歴まとめ](/mdTechKnowledge/blog/claude-code-version-history/) の v2.1.300〜301）

### Managed Agents の Dynamic workflows（ベータ、10月9日）

Managed Agents のエージェントが**ワークフロー（多数のエージェントをフェーズに分けて走らせ、結果を統合するプログラム）を自分で書いて実行**できるようになりました。ベータヘッダーは `managed-agents-2026-04-01`、有効化はエージェントの `multiagent` フィールドに `{"type": "multiagent_20261001", "workflows": {"type": "enabled"}}` を指定します。サーバーがバックグラウンドで走らせ、`workflow_run.*` イベントで追跡します。Claude Code の Dynamic Workflows との違いは [Claude Code Dynamic Workflows 完全ガイド](/mdTechKnowledge/blog/claude-code-dynamic-workflows-guide/) の第15章にまとめています。

### Claude Opus 5.5 の fast mode が正式提供に（10月15日）

- Opus 5.5 の **fast mode がリサーチプレビューを終了**し、アクセス申請が不要になった
- リクエストに **`fast-mode-2026-02-01` ベータヘッダーが不要**になった（送り続けても動く）
- Start・Build・Scale の利用ティアに、fast mode の既定のレート制限が設定された
- **Opus 5 と Opus 4.8 の fast mode はリサーチプレビューのまま**で、ベータヘッダーを送り続ける必要がある
- **Claude in Microsoft Foundry**（Azure でホストされるデプロイ）でも Opus 5.5 の fast mode が使えるようになった

### その他（10月14〜15日）

- **Compliance API が「Instructions for Claude」を返すように**（ベータ、Claude Enterprise 向け、10月15日）: claude.ai の「Instructions for Claude」と Cowork の「Global instructions」に各メンバーが保存したテキストを返す。`GET /v1/compliance/organizations/{org_uuid}/user_preferences` を、既存の Compliance Access Key と `read:compliance_user_data` スコープで呼ぶ
- **Managed Agents の scheduled deployments が Claude Platform on AWS で利用可能に**（10月14日）

出典: [Anthropic Platform リリースノート（2026-10-09〜10-15）](https://platform.claude.com/docs/en/release-notes/overview)

---

## 26. 2026年10月15〜22日のアップデート — API version 2026-10-21・User profiles・Organization webhooks

公式リリースノートの10月15日〜22日の項目から、前章（10月9〜15日）以降の変更をまとめます。

### API version `2026-10-21`（10月21日）

- **API version `2026-10-21`** が公開されました。移行は公式の移行ガイド（`/docs/en/api/migration-2026-10-21`）に従います。Claude Code v2.1.307 には、API コードをこの版へ移す **`/claude-api api-version`** が追加されています。
- **公式 SDK と `ant` CLI は、既定でこの API version を送る**ようになりました: Python SDK 2.0.0・TypeScript SDK 1.0.0・C# SDK 13.0.0・Go SDK 2.0.0・Java SDK 3.0.0・PHP SDK 1.0.0・Ruby SDK 2.0.0・`ant` CLI 2.0.0。
- 新しい SDK・CLI には、API version とは無関係の破壊的変更も含まれ、ライセンスが MIT から **Apache 2.0** に変わります。メジャーアップグレード前に移行ガイドと各 SDK の変更履歴を確認してください。

### User profiles と Organization webhooks（10月20日）

- **User profiles**（`/v1/user_profiles`）: API リクエストごとに「どのエンドカスタマー向けか」を Anthropic に伝える仕組み。**不正利用への対処が、組織全体ではなくエンドカスタマー単位**で適用できるようになります。10月21日には `enforcement_status` と `enforcement_actions` のフィールドが加わり、制限や停止の有無を確認できます。`GET /v1/user_profiles` の `enforcement_status[]` フィルタで、制限・停止中のプロファイルを絞り込めます。
- **Organization webhooks**（Admin API、ベータ）: ベータヘッダー `webhooks-2026-10-07`、エンドポイント `/v1/organizations/webhooks`。イベントは、**ユーザープロファイルが制限または停止されたとき**と、**その制限・停止が終わったとき**の2種類です。利用開始は Anthropic のアカウントチームへの申請が必要です。

### 管理・配信まわり

- **Web fetch の組織制御**（10月20日）: 管理者が Web fetch を無効にでき、無効の場合は Web fetch ツールを含む Messages API リクエストが **400** を返します。有効の場合は許可/ブロックドメインを設定でき、Managed Agents の `web_fetch` もこれに従います（詳細は[Managed Agents の記事](/blog/claude-managed-agents-guide/)）。
- **Claude Tag API**（ベータ、Claude Enterprise のみ）: ベータヘッダー `experimental-claude-tag-2026-10-21`、エンドポイント `/v1/organizations/claude_tag/`。`read:claude_tag` / `write:claude_tag` スコープの Admin API キー（claude.ai で primary owner が作成）が必要で、Claude Platform（Console）組織では使えません。
- **Inference hooks** が Claude Enterprise 組織でベータを卒業しました（10月20日）。
- **Claude Models on Google Cloud（Anthropic managed）**（10月22日）: Anthropic が運用する Claude API を、Google Cloud プロジェクト経由で使える提供形態。アクセス制御は Google Cloud IAM、課金は Google Cloud Marketplace です。Opus 5.5 の fast mode も利用できます。
- **Models API**（10月15日）: `GET /v1/models` が `capabilities.thinking.types.between_tools` を返し、モデルが `thinking: {type: "between_tools"}`（最初の思考をオフにする）を受け付けるか確認できます。

出典: [Anthropic Platform リリースノート（2026-10-15〜10-22）](https://platform.claude.com/docs/en/release-notes/overview)

---

## 27. 【2026-10-30追記】API version 2026-10-21 の破壊的変更 — 移行前に確認すること

前章で触れた API version `2026-10-21` について、公式の移行ガイド（Migrating to API version 2026-10-21）に載っている破壊的変更を整理します。ガイドは `2023-06-01` から `2026-10-21` への移行を対象にしています。

### 切り替え方

- SDK を使う場合: **各言語のメジャーバージョンを上げる**（第26章に一覧）と、リクエストが `2026-10-21` を送ります。
- SDK なしで呼ぶ場合: **`anthropic-version: 2026-10-21`** ヘッダーを付けます。
- `ant` CLI は 2.0.0 へ。Go でインストールする場合はモジュールパスが `github.com/anthropics/anthropic-cli/v2/cmd/ant@latest` になります。

### Messages API（トークンカウント・Message Batches にも適用）

- **`temperature`・`top_p`・`top_k` を送ると 400 エラー**（既定値であっても）。3つとも削除する必要があります。送らなければ既定値（`temperature` は 1.0）で動くので、Claude 4.7 以降のように既定値しか受け付けないモデルでは挙動は変わりません。一方、Claude Sonnet 4.6 のように他の値を受け付けるモデルで `temperature` を下げて出力を安定させていた場合は、その効果が失われます。SDK・CLI の最新メジャーはこの3つのパラメータ自体を持ちません。
- **`assistant` メッセージに `document` ブロックを直接置くと 400 エラー**。文書は `user` メッセージで送ります（Claude が返した web fetch ツール結果の中など、他のブロックに入れ子になった文書は引き続き可）。
- **`user` メッセージの `text` ブロックに空でない `citations` を付けると 400 エラー**（`search_result` 内を含む）。`assistant` メッセージの `text` ブロックの `citations`（Claude の過去の返答を送り返す場合）や、文書・検索結果の `"citations": {"enabled": true}` 設定は引き続き使えます。

### Admin API と Claude Enterprise Analytics API（フィールド名の変更）

旧名は応答から消えます。主な変更は次のとおりです。

- RBAC グループ: `roles` → `role_ids`／グループメンバー: `group_id` → `rbac_group_id`／RBAC ロール: `name` → `display_name`
- 組織・ワークスペースのレート制限: `group_type` → `group.type`
- API キー: **`workspace_id` が削除され `scope` に変更**（ワークスペース固定のキーは `scope.workspace_id`、全ワークスペース共通のキーは `{"type": "organization"}`）。`workspace_id` の `null` を「Default ワークスペース」と見なしていたコードは要修正です。
- Enterprise Analytics API: ユーザー別の利用量・コストレポートの `actor.email` → `actor.email_address`、活動サマリの `summaries` → `data`

### SDK・CLI 側の変更

- **API キーは `Authorization: Bearer <key>` で送信**（従来は `X-Api-Key`）。プロキシやゲートウェイが `X-Api-Key` を読み書きしている場合は修正が必要です。
- **クライアントが保持する認証情報は1つ**。`api_key`・`auth_token`・`credentials`・`config`・`profile` のうち複数を渡すと、Python では `ValueError` になります。
- **`MessageParam` がロール別の型（`UserMessageParam`・`AssistantMessageParam`・`SystemMessageParam`）の union に**（辞書リテラルは変更不要）。
- **Text Completions を TypeScript・Go・Java・Ruby の SDK と CLI から削除**（Messages API を使う）。
- **TypeScript・Ruby のツールランナーからクライアント側コンパクションを削除**（サーバー側コンパクションへ）。
- 1値のみの enum は定数に（C#・Go・Java・PHP・Ruby）。
- **ライセンスが Apache 2.0**（旧版は MIT のまま）。

出典: [Migrating to API version 2026-10-21（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/api/migration-2026-10-21)

---

## 28. 【2026-11-01追記】2026年10月28日のアップデート — リクエストサイズ上限が 32 MB から 128 MB へ

**2026-10-28（PT）**、first-party の Claude API で、**Messages API と Token Counting API の最大リクエストサイズが 32 MB から 128 MB に引き上げられました**（公式リリースノート）。画像・PDF などを base64 で大量に載せるリクエストで、サイズ超過（`413 request_too_large`）を避けやすくなります。

公式の「Request size limits」では、現在のエンドポイント別の上限は次のとおりです。

| エンドポイント | 最大リクエストサイズ |
|---|---|
| Messages、Token Counting | **128 MB** |
| Message Batches API | 256 MB |
| Files API | 500 MB |
| Sessions、Agents、Environments（Managed Agents） | 32 MB |

**プラットフォームごとに上限が違う点に注意**: この引き上げは **first-party の Claude API** が対象です。同じ公式ページによると、Amazon Bedrock は 20 MB、Claude Models on Google Cloud（Google managed）は 30 MB、**Claude Platform on AWS・Claude Models on Google Cloud（Anthropic managed）・Microsoft Foundry は Messages と Token Counting で 32 MB** です（各プラットフォームのドキュメントで最新値を確認してください）。複数経路で同じコードを動かしている場合は、最も小さい上限に合わせて設計するか、Files API でファイルを事前アップロードして参照する方法を検討します。

出典: [Claude Platform リリースノート（2026-10-28）](https://platform.claude.com/docs/en/release-notes/overview) ／ [API overview — Request size limits](https://platform.claude.com/docs/en/api/overview#request-size-limits)

---

## 29. 【2026-11-03追記】Message threads（ベータ）— 会話履歴をサーバー側に預け、2ターン目以降は新しいメッセージだけ送る

**2026-11-02（PT）**、Messages API に **Message threads（ベータ）** が追加されました（公式リリースノート）。長い会話やエージェントループで、毎ターン会話全体を送り直す代わりに、**API が会話を短時間サーバー側に保持し、2ターン目以降は新しいメッセージだけを送る**仕組みです。リクエストが小さくなり、会話が長くなっても最初のトークンが出るまでの時間（TTFT）が低く安定します。

- **ベータヘッダー**: `message-threads-2026-08-12`（スレッドの全リクエストに付ける。SDK のスレッドヘルパーは自動で付与）
- **提供先**: Claude API、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic マネージド）、Claude in Microsoft Foundry（いずれもベータ）
- **料金・レート制限**: スレッドによる変更はありません（公式）

### 使い方 — `thread` パラメータ

| 段階 | 送るもの |
|---|---|
| **create** | 通常どおり会話全体・`system`・`tools` と `"thread": {"type": "create"}`。API が Claude の返信を含めて、レスポンスの `id` の下に保存 |
| **continue** | 前回以降の新しいメッセージだけと `"thread": {"type": "continue", "previous_message_id": "<前回の id>"}`。`system` と `tools` は**送らない**（create 時の値をスレッドが保持） |
| **replay** | スレッドは best-effort。`thread_not_found`（404）が返ったら、手元の全会話を新しい create で送り直す |

SDK には `client.beta.messages.thread(...)` のヘルパーがあり、`thread.send(...)` を呼ぶだけで create/continue の切り替え、404 時の再送、`pause_turn` の再開、拒否（refusal）後の新規スレッド化まで面倒を見ます。SDK のベータ版ツールランナーも既定でスレッドを使います（無効化可能）。

### 保持期間

- 最後のリクエストから **5分で失効**し、最後の使用から**遅くとも1時間以内に削除**されます。応答が保存されるたびに5分が延長されます。
- 内容はメモリ上で、サーバー管理の鍵で暗号化され、永続ストレージには書き込まれません。
- 一覧・取得・削除の API はありません。**会話の正本は自分のアプリ側で持ち続ける**前提です（再送経路を最初から作っておく）。

### 送るフィールドのルール

| 区分 | フィールド | 規則 |
|---|---|---|
| create のみ | `system`、`tools` | continue で送ると（`null` でも）400 エラー |
| 固定 | `model`、`tool_choice`、`thinking`、`mcp_servers`（認可トークンを除く）、`context_management`、`output_config`、`container` の `skills`、トップレベルの `cache_control`、`anthropic-beta` の値の集合 | 全リクエストで create と同じ値。違うと 400（`thread_fingerprint_mismatch`） |
| 自由 | `max_tokens`、`stop_sequences`、`stream`、`metadata`、`service_tier` ほか | ターンごとに変更可 |

- スレッドは**追記専用**で、各レスポンスの `id` から continue できるのは**1回だけ**です。過去のメッセージを編集・分岐したいときは新しいスレッドを作ります。
- **ストリーミング**時は、`message_start` で `id` が届いても、`message_stop` を受け取ってから continue します。
- **プロンプトキャッシュ**はスレッドが自動でかけるわけではありません。トップレベルの `cache_control` を全リクエストに付けると、各ターンで過去の会話をキャッシュから読み、新しいターンを書き込めます。スレッド付きリクエストの `cache_control` ブレークポイントは**最大4個**です。
- **フォールバック**（サーバー側）を使うなら、`fallbacks` はスレッドの全リクエストで送るか、全く送らないかのどちらかです。フォールバックモデルが書いた応答は保存されないため、次ターンは新しい create で全会話を送ります。

### エラー

| ステータス | `error_code` | 意味 |
|---|---|---|
| 404 | `thread_not_found` | 失効・未保存・別ユーザー/ワークスペースなどで継続できない。全会話を create で再送 |
| 400 | `thread_fingerprint_mismatch` | 固定フィールドが保存値と違う |
| 400 | `thread_already_continued` | その `id` は既に1回 continue 済み |
| 400 | `thread_continue_in_flight` | 同じ `id` からの continue がまだ実行中 |
| 400 | `thread_unsupported_request` | スレッド非対応の機能・組織設定を使っている |

### 使えない機能・条件

- **Message Batches**、**Token counting**、**Compaction**（オンデマンド含む）、**Context editing**（`clear_thinking_20251015` で `keep: "all"` の場合を除く）。
- **HIPAA 対応を有効にした組織**、**Inference hooks を有効にした組織**。
- **ZDR（ゼロデータ保持）の対象外**です。ただし、この機能を使っても他の ZDR 対象機能の利用には影響しません。
- Fable 5.1 / Mythos 5.1 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5 では、`system` や `tools` を変えると既存の thinking ブロックが無効になり、create が 400 になることがあります。回避するには、送る会話から `thinking` / `redacted_thinking` ブロックを外します。

**対応モデル**: 公式の対応表は、Fable 5.1・Mythos 5.1・Opus 5.5・Sonnet 5.5・Haiku 5.5 から、Opus 4.5 / 4.6 / 4.7 / 4.8、Sonnet 4.5 / 4.6、Haiku 4.5 まで幅広く挙げています（「ベータはすべてのモデルで」と記載）。

**使いどころの目安**（本稿の整理）: 数十ターン以上続くエージェントループや、巨大な `system`・`tools` を毎ターン送っている構成で効果が大きい機能です。一方、短い会話や、ZDR・HIPAA・Inference hooks が前提の組織、バッチ処理では使えない（または効果が小さい）ため、従来どおり全会話を送ります。

出典: [Claude Platform リリースノート（2026-11-02）](https://platform.claude.com/docs/en/release-notes/overview) ／ [Message threads（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/message-threads)

---

## 30. 【2026-11-05追記】テキスト透かし（2026-11-03）と Usage and Cost Analytics API（2026-10-29）

### テキスト透かし（Text watermark）— 2026-11-03（PT）

公式リリースノートによると、**Claude Mythos 5・Claude Opus 4.7・Claude Sonnet 4.6** が生成するテキストに、Anthropic のテキスト透かしが付くようになりました。対象のプラットフォームは、ヘルプセンターの「How Claude marks AI-generated content」に一覧があります。

- **出力への影響**: 公式ドキュメントによると、透かしは出力の意味・品質・読みやすさを変えません。**トークンも不可視文字も追加せず**、あなたや組織に関する情報も含みません。リクエストやレスポンスの扱いを変える必要はありません。
- **サンプリング設定の注意**: **Sonnet 4.6** では、`temperature`・`top_p`・`top_k` を**既定値以外**にしたリクエストの出力には、透かしが付かない場合があります。透かしを前提にするなら、この3つをすべて省きます（フレームワークやクライアントライブラリが自動で設定する値も含む）。
- **関連**: 第12章で触れたウォーターマーキングの項目も参照してください。

出典: [Claude Platform リリースノート（2026-11-03）](https://platform.claude.com/docs/en/release-notes/overview) ／ [Text watermark（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/text-watermark)

### Usage and Cost Analytics API（ベータ）— 2026-10-29（PT）

使用量とコストを取得する新しい分析 API がベータで始まりました。エンドポイントは `/v1/organizations/analytics/usage` と `/v1/organizations/analytics/cost`、ベータヘッダーは `analytics-usage-cost-2026-08-24` です。従来の使用量・コストのエンドポイントはレガシー扱いになりましたが、引き続きサポートされます。詳しい仕様と移行点は [Enterprise Analytics API 完全ガイド](/mdTechKnowledge/blog/anthropic-enterprise-analytics-api/) にまとめています。

出典: [Claude Platform リリースノート（2026-10-29）](https://platform.claude.com/docs/en/release-notes/overview)

---

## 31. 【2026-11-10追記】Claude Fable 5.2 / Mythos 5.2（2026-11-09）と、IP 許可リスト・サインアウト API の補足

### Claude Fable 5.2 / Mythos 5.2（2026-11-09 PT）

公式リリースノートによると、**Claude Fable 5.2（`claude-fable-5-2`）** がリリースされました。**Claude Mythos 5.2（`claude-mythos-5-2`）** は同じ能力を、Cyber Verification Program などの Anthropic の検証プログラムを通った組織だけに提供します。公式ドキュメントは、多くの用途ではまず最新の Claude Opus を使い、**高い effort の Opus で評価しても要件に届かない場合に Fable 5.2 へ移る**ことを勧めています。

| 項目 | 内容 |
|---|---|
| コンテキスト・出力 | 1M トークン（既定かつ最大）、最大出力 128k トークン |
| 思考 | 適応型思考が常時オン。`thinking: {"type": "enabled"}`（`budget_tokens` 付き）と `{"type": "disabled"}` は **400 エラー**。`thinking` を省略するか `{"type": "adaptive"}` を送り、深さは effort（`low`〜`max`、API 既定は `high`）で調整 |
| 強制ツール使用 | `tool_choice` の `any` / `tool` 指定は **400 エラー**（Fable 5.1 からの移行では変更なし。Fable 5 や Opus 5 以前からは破壊的変更）。スキーマ準拠の出力は `strict: true` か JSON 出力で |
| トークナイザ | Opus 4.7 で導入されたもの |
| 料金 | 入力 **$8** / 出力 **$40** per MTok（Fable 5.1・Mythos 5.1 は $10 / $50 だったので**下がった**）。5分キャッシュ書き込み $10、1時間 $16、キャッシュ読み取り $0.20。バッチは $4 / $20 |
| fast mode | Claude API で `speed: "fast"`（ベータヘッダー不要）。出力が最大2.5倍速く、**$16 / $80 per MTok**。Google Cloud・Microsoft Foundry にも提供（Foundry は別モデル `claude-fable-5-2-fast`） |
| データ保持 | **30日のデータ保持が必須**で、Anthropic が明示的に認めない限りゼロデータ保持（ZDR）では使えない |
| 提供先 | Claude API、Amazon Bedrock、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic マネージド・Google マネージド）、Claude in Microsoft Foundry |

**Fable 5.1 から壊れうる4つの変更**（公式の「Breaking changes」）:

1. **prefix check が全アカウントで強制**: `system`・`tools`・以前のメッセージを書き換えたうえで、後のターンの思考ブロックを送り返すと **400 エラー**（メッセージは `The block is bound to a different conversation`）。つなぎとして、ベータヘッダー `thinking-binding-controls-2026-08-01` と `thinking.block_binding.prefix_mismatch_behavior: "drop_block"` で該当ブロックを落として続行できますが、出力トークンが増えることがあります。Claude Code・claude.ai・Managed Agents・Agent SDK が組み立てるリクエストでは、変更不要です
2. **思考ブロックを読めるモデルが限られる**: Fable 5.2 の思考ブロックを読めるのは Fable 5.2 と Mythos 5.2 だけ。他のモデルへ切り替えると、そのターンの思考は失われます（リクエストは成功し、落とされたブロックは課金されません）。Fable 5.2 のフォールバック先は Opus 4.8 と Opus 5 です
3. **`computer_20251124` ツールは 400 エラー**（Amazon Bedrock を除く全プラットフォーム）。`computer_toolset_20260801` を使います
4. **advisor ツール**: Fable 5.2 / Mythos 5.2 を executor にすると、advisor も Fable 5.2 か Mythos 5.2 に限られます。他の advisor は 400 エラー。advisor の `model` を変えるのは `tools` の編集にあたるため、新しい会話で行います

そのほか、思考ブロックは**生成したアカウント（またはリンクされたアカウント）でのみ**有効です。**挙動の違い**として、公式は「考えすぎないで」というプロンプトの一文が medium 以上の effort では効きにくいこと、長いマルチステップ作業で途中でターンが終わることがあること（low・medium で多い）、コードの所有者をプロンプトで明示するとよいこと、長いツール呼び出しの間ユーザー向けの文章が少なくなりうること、サブエージェントへの委任が多く費用の大きな部分になりうること、スタイル規則への追従が強いことを挙げています。

**Claude Code**: v2.1.321 で Fable 5.2 が Fable の既定モデルになりました（[バージョン履歴](/mdTechKnowledge/blog/claude-code-version-history/)）。

### IP 許可リストとメンバー強制サインアウト（2026-11-05）

同じ週に、Claude Console の IP 許可リスト（ベータ、最大1,000件）と、Claude Enterprise メンバーを全デバイスからサインアウトさせる Admin API（ベータ）が追加されました。Messages API・Message Batches・Token Counting・Models・Files・Skills などへのリクエストも、許可リスト外の IP からは `403 permission_error` になります。仕様と運用上の注意は [Enterprise Analytics API 完全ガイド](/mdTechKnowledge/blog/anthropic-enterprise-analytics-api/) の2026-11-07追記にまとめています。

出典: [Claude Platform リリースノート（2026-11-09・2026-11-05）](https://platform.claude.com/docs/en/release-notes/overview) ／ [What's new in Claude Fable 5.2（公式ドキュメント）](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2)

---

## 32. 【2026-11-19追記】Linked billing（2026-11-17）と、11月5〜16日の小さな更新

### Linked billing（ベータ）— アプリの利用料を、顧客の Claude 組織に払ってもらう

**2026-11-17（PT）**、**Linked billing** がベータで始まりました（公式リリースノート）。自分のアプリで Claude を使う**顧客が、自分の Claude 組織の支払いで**その利用料を払えるようにする仕組みです。顧客は組織を一度リンクし、アプリは**リクエストごとに「誰が払うか」を選びます**。

- **ベータヘッダー**: `user-profiles-billing-2026-10-01`（顧客に課金するリクエストに必須）。顧客を指す `anthropic-user-profile-id` ヘッダーも付けます。
- **課金の指定**: 既定は**アプリ側（自分）が払う**です。顧客に課金するには、リクエストに次を入れます。

```json
"billing_policy": {"type": "billing_policy", "bill_to": "user_profile"}
```

  `bill_to: "self"` を指定するか `billing_policy` を省略すると、自分が払います。
- **対応する入口**: `/v1/messages`、`/v1/chat/completions`、`/v1/messages/count_tokens`（`billing_policy` を受け付けるが無視）。**Message Batches は非対応**で、`bill_to: "user_profile"` のバッチは `errored`（`invalid_request_error`）になり、誰にも課金されません。顧客に課金する `/v1/messages` では、課金対象のコード実行機能は使えません（400）。
- **対象の顧客**: **Anthropic に直接払っている組織**（プリペイドクレジットまたは請求書払い）だけです。AWS・Google Cloud・Azure 経由の請求の組織や、Claude のサブスクリプションだけの組織は、`403 user_profile_not_billable` で拒否されます。Max・Ultra・Team の月次クレジットや、パートナー・VC・スタートアップ向けのクレジットは、支払いに使えません。使える資金がないときは `402` が返りえます。
- **どの基盤のルールが適用されるか**: リクエストは**アプリ側の組織で動く**ため、**アプリ側のレート制限・モデルのアクセス・サービス階層・データ保持・暗号鍵**が適用されます。顧客側の ZDR・BAA・CMEK の取り決めは適用されません。公式は、この用途で HIPAA・FERPA・CMEK の対応が必要な顧客はリンクしないよう警告しています。
- **セットアップ**: ① 管理者が Console で **Bill and link to organizations** の OAuth アプリを作る（クライアントシークレットは発行されず、ID プロバイダーの署名つきクライアントアサーションで認証） ② Workload Identity Federation でオペレーターのサービスアカウントを作る ③ 顧客ごとにユーザープロファイル（`POST /v1/user_profiles`）を作り、`scope: "billing:attribution"` などで認可を申請 ④ 顧客の管理者が承認し、コールバックで受け取った `connection_id` を保存する。
- **顧客側の制御**: 承認時に**月額の上限**を設定でき、Console のユーザープロファイルの画面の **Unlink** で解除できます（取り消しエンドポイントでも可）。
- **注意（公式の警告）**: オペレーターのサービスアカウントの既定の認証情報は、アプリ経由でリンクされた**どの顧客にも課金できます**。リクエストが別のプロファイルを指していても、Anthropic はその顧客に課金し、エラーは返しません。ヘッダーが、そのリクエストの顧客と一致していることを確認し、**自分のテストや評価には `bill_to: "user_profile"` を使わない**でください。

詳細は [組織の課金連携（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/manage-claude/oauth-apps/organization-billing-connections) を参照してください。第26章の User profiles の延長にある機能です。

### 11月5日〜16日の小さな更新（公式リリースノート）

| 日付（PT） | 内容 |
|---|---|
| 11/05 | **Compliance API にセキュリティポスチャのデータ（ベータ・Claude Enterprise）**: Activity Feed が、claude.ai の組織設定の「Security posture」ページでの**証明（attestation）の変更**を記録し、`GET /v1/compliance/organizations/{organization_id}/security_posture` が組織の現在の結果を返す。詳細は [Enterprise Analytics API 完全ガイド](/mdTechKnowledge/blog/anthropic-enterprise-analytics-api/) |
| 11/12 | **Self-hosted Claude Managed Agents** を公開（アクセスはアカウントチームに依頼）。詳細は [Claude Managed Agents 簡易ガイド](/mdTechKnowledge/blog/claude-managed-agents-guide/) |
| 11/16 | **テキスト透かしの対象を拡大**: Claude Opus 4.6・Opus 4.5・Sonnet 4.5・Haiku 4.5 のテキストにも、対応プラットフォームで透かしが付く。リクエストで `temperature`・`top_p`・`top_k` を既定以外の値にすると、透かしが付かないことがある（第30章の続き） |

出典: [Claude Platform リリースノート（2026-11-05・11-12・11-16・11-17）](https://platform.claude.com/docs/en/release-notes/overview) ／ [組織の課金連携（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/manage-claude/oauth-apps/organization-billing-connections)

---

## 33. 【2026-11-28追記】Enterprise Frontier Safeguards（ベータ・2026-11-23）と、組織 webhook の保管先イベント

### Enterprise Frontier Safeguards（EFS）— ゼロデータ保持を、顧客のバケットに暗号化コピーを置く形で

**2026-11-23（PT）**、Claude Platform・Claude Platform on AWS・Claude Models on Google Cloud（Anthropic managed）で、**Enterprise Frontier Safeguards（EFS）がベータで始まりました**（公式リリースノート）。

| 項目 | 内容（公式リリースノート） |
|---|---|
| **何か** | 適格な組織が、Claude の**最も高性能なモデル**を使うときの **Zero Data Retention（ZDR）** |
| **データの扱い** | **Anthropic はプロンプトとレスポンスを保持しません**。そのかわり、**暗号化したコピー（Sealed Safety Data）**が、**顧客自身のクラウドアカウントのバケット**に送られます |
| **対象外** | **Anthropic が管理するストレージ上のワークスペースは EFS の対象外**です（その場合は Anthropic が Sealed Safety Data を保管するため） |
| **利用開始** | 公式のセットアップガイドで申し込みます |
| **状態** | ベータ |

**本稿で確認できていないこと**: 「最も高性能なモデル」にどのモデルが含まれるか、適格性の条件、料金は、リリースノートの文面からは分かりません（公式の「Model-specific data retention requirements」の節を参照）。Fable 5.2・Mythos 5.2 などが対象かどうかを、本稿は断定しません。

### 組織 webhook に保管先のイベント（ベータ）

同日、**組織 webhook（ベータ）**に2つのイベントが加わりました。顧客が所有するストレージ（上の EFS のバケット）の**毎日のチェック**の結果を知らせます。

| イベント | 送られる条件 |
|---|---|
| `external_storage.failed` | 顧客所有のストレージとして使うバケットが、毎日のチェックに**失敗**したとき |
| `external_storage.recovered` | チェックに**再び通った**とき |

### 同日のその他の更新

- **Claude Opus 4.5 の廃止通知**（リタイアは 2027-01-22、移行先は Opus 5.5）。詳細は [Anthropic モデル廃止スケジュール & 移行ガイド](/mdTechKnowledge/blog/anthropic-model-deprecation-migration/) の第15章にまとめました。
- **Enterprise Analytics API の過少計上の修正**: [Anthropic Enterprise Analytics API 完全ガイド](/mdTechKnowledge/blog/anthropic-enterprise-analytics-api/) の 2026-11-28 追記を参照。

出典: [Claude Platform リリースノート（2026-11-23）](https://platform.claude.com/docs/en/release-notes/overview) ／ [Enterprise Frontier Safeguards（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview) ／ [組織 webhook（保管先のイベント）](https://platform.claude.com/docs/en/manage-claude/organization-webhooks#customer-owned-storage-events)

---

## 34. 【2026-12-13追記】2026-11-30〜12-11 の更新 — async tools、Admin API、Terraform provider ほか

Claude Platform リリースノート（2026-11-30〜12-11）で確認した内容です。

### Messages API: async tools（2026-12-09、一般提供）

遅いツールの呼び出しに、**すぐ答えて Claude に作業を続けさせ、結果は後で送る**仕組みです。

- アプリは、ツール呼び出しに **`status` が `"running"` の `tool_result` ブロック**ですぐ答えます。Claude は、他の呼び出しやユーザーへの返答などを続けます。結果が出たら、別の `tool_result` で最終結果を送ります
- `tools` に**待機用のツール（wait tool）**を宣言します。Claude は、結果が届くまでやることも言うこともないとき、これを呼びます
- 対象は、**数分かかる custom tools**（テストの実行、ビルド、別システムのジョブなど）です。数秒で返るツールは、普通の結果のほうが簡単です（後から結果を送ると、たいてい追加のリクエストと応答が要るため）
- API は、待機中に接続を開かず、タイムアウトも測らず、どの呼び出しが実行中かも報告しません。**状態は会話（messages）から読み取る**だけで、実行・待機・結果の送信はアプリが行います
- **対応モデル（公式ドキュメント）**: Claude Fable 5.2・Mythos 5.2・Fable 5.1・Mythos 5.1・Fable 5・Mythos 5・Opus 5.5・Opus 5・Sonnet 5.5・Sonnet 5・Haiku 5.5・**Opus 4.8**。コードで確かめるには、Models API の `capabilities.async_tools.supported` を読みます
- **対応基盤**: Claude API、Amazon Bedrock、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed・Google managed）、Microsoft Foundry。`bedrock-runtime` は InvokeModel のみ（Converse は不可）で、AWS GovCloud では使えません
- ZDR（ゼロデータ保持）の対象です。ただし、メッセージスレッドを使うときは、スレッド側の保持が会話全体に適用されます
- リスクのある操作（デプロイや支払い）をするツールは、公式の「Handle async tool output safely」を先に読みます

Managed Agents 版（`async_tools` を `{"type": "enabled"}`、パブリックベータ）は、[Managed Agents ガイド](/mdTechKnowledge/blog/claude-managed-agents-guide/) に書きました。

### Admin API・Compliance API・管理系

| 日付 | 内容 |
|---|---|
| 11-30 | **Enterprise Analytics API** に、新しいプロジェクトの日次の使用量を返す `GET /v1/organizations/analytics/projects`（ベータ）。従来のプロジェクトのエンドポイントは従来のプロジェクトだけを返す。**Compliance API** も新しいプロジェクトに対応（ベータ）。`is_coordinated` が `true` で ID が `chan_` で始まるプロジェクトを返し、リモートセッションの一覧に `project_ids[]` フィルタが加わった |
| 12-03 | Compliance API のリモートセッション一覧で、`order_by=updated_at` と `updated_at.gte`・`updated_at.gt` により、**指定時刻以降に動きがあったセッションだけ**を取れる |
| 12-04 | **Inference hooks の file checks**（Enterprise、ベータ）: claude.ai でメンバーがアップロードするファイルを、保存される前に、AI セキュリティサーバーが許可・拒否できる |
| 12-08 | **Centralized Management が一般提供**。親組織が登録され Claude Enterprise 組織を含むなら、admin.claude.com で**全組織にまたがる Admin API キー**を作れる（claude.ai・Console で作る新しいキーは 1 組織のみ）。1 組織に限定した Compliance API キーが、Activity Feed のサインイン・サインアウトや親組織のセキュリティ設定の変更も読める |
| 12-09 | **IP allowlist の Admin API**（ベータ）: Console または Claude Enterprise 組織の IP allowlist を、読み取り・置換できる |
| 12-09 | **Connectors API**（Admin API、Claude Enterprise のベータ）: `read:compliance_org_data` スコープの Compliance Access Key で、組織のコネクタとコネクタの申請を読める。Activity Feed には Enterprise Admin API キーの承認・拒否・ブロックが記録される |
| 12-09 | Compliance API の Activity Feed が、チャットやプロジェクトにアップロードされたファイルの **Microsoft Purview 機密ラベル（MIP ラベル）**を表示（ベータ） |
| 12-09 | **Security center がベータを終了**（Claude Enterprise） |
| 12-09 | Console の API キー（Admin API キーを含む）は、テレメトリーの送信先を**閲覧・テストだけ**できる。追加・変更・無効化・削除は、Console、管理者としてサインインした `ant` CLI、サービスアカウントの `org:admin` トークンで行う（その場合 `ANTHROPIC_API_KEY` は未設定に） |
| 12-10 | **project tags の Admin API**（ベータ）: Claude Enterprise の使用量とコストを分類するプロジェクトのタグを、タグのキーの一覧、値の追加、プロジェクトへのタグ設定として、自社のシステムから扱える |
| 12-11 | Compliance API が、新しいプロジェクトとそのファイルを**削除**できる。プロジェクトを削除すると、リモートセッションも削除され、そのセッションで続くチャットに影響しうるため、残すものは先にエクスポートする |

### 観測性: Message Batch の OpenTelemetry（2026-12-10）

Message Batch のリクエストを処理するとき、API が `anthropic.messages.create` の span を出します。大きなバッチでは span が多くなり、**Full content** では span にプロンプトと応答が含まれます。バッチの作成リクエストに、サンプリングのフラグをオフにした **`traceparent` ヘッダー**を付けると、そのバッチの span を止められます。

### Terraform provider（ベータ、2026-12-03）

Claude Platform のリソースをコードで管理できます。Terraform Registry の **`anthropics/anthropic`** から入れます。組織のリソース（workspaces・service accounts・Workload Identity Federation の issuers・federation rules）と、Managed Agents のリソース（agents・environments・vaults・skills）が対象です。Claude Models on Google Cloud（Anthropic managed）と Claude Platform on AWS では、多くのリソースを管理でき、**Amazon Bedrock 上の Managed Agents では agents・memory stores・memories** を管理できます。

### 11月30日〜12月1日の更新（再掲）

- **Claude Sonnet 4.5 がリタイア**（11/30）。`claude-sonnet-4-5-20250929` と `claude-sonnet-4-5` への Claude API のリクエストはエラーを返す。Sonnet 5.5 へ移行する
- **Claude Opus 4.8 の fast mode を削除**（11/30）。`speed: "fast"` を指定するとエラー。続けるなら Opus 5.5 へ移行して `speed: "fast"` を維持する。詳細は [モデル廃止スケジュール & 移行ガイド](/mdTechKnowledge/blog/anthropic-model-deprecation-migration/) の第16章
- **Claude Managed Agents on Amazon Bedrock**（12/1、ベータ）。詳細は [Managed Agents ガイド](/mdTechKnowledge/blog/claude-managed-agents-guide/)

### Managed Agents の custom tools の権限ポリシー（2026-12-09）

`auto`（サーバーが各呼び出しを確認）と `always_ask`（毎回自分で承認）を選べます。ポリシーのない custom tools は、レスポンスで `always_allow` と表示されるようになったため、`ant apply` の前に `ant` を更新します。

出典: [Claude Platform リリースノート（2026-11-30〜12-11）](https://platform.claude.com/docs/en/release-notes/overview) ／ [Async tools（公式ドキュメント）](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools) ／ [Terraform provider（公式ドキュメント）](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform)

---


## 35. 【2026-12-19追記】12月14〜18日の更新

| 日付（PT） | 内容 |
|---|---|
| 12/14 | **Plugins API が一般提供**。ベータヘッダー不要に |
| 12/15 | `limited` ネットワークの Managed Agents クラウドサンドボックスから、**別の組織の API キーやトークンを使う呼び出しなどを拒否**し始めた（段階的）。API tracing が Google Cloud（Anthropic 管理）、OpenAI 互換エンドポイント、MCP サーバーへのリクエストに対応。**Terraform provider の最新版に破壊的変更** |
| 12/16 | **OpenTelemetry export がベータ終了**。**Sign in with Claude**（ベータ）。**Rust SDK**（public beta、`cargo add anthropic`）。Enterprise 向けに、使用量と費用のタグ別内訳（ベータ） |
| 12/17 | 承認された企業が、顧客に **Enterprise Frontier Safeguards** を提供できる（ベータ） |
| 12/18 | **MCP コネクタでツールが返す画像を Claude が受け取れる**（ベータ、`mcp-client-2026-11-21`）。組織所有プラグインの Git 同期の更新がスキャン完了を待つように |

**対応が必要になりうるもの**

- **TLS 証明書が P-384 鍵に変わります**。多くのクライアントは変更不要です。TLS 1.2 で P-384 に対応していないクライアントやプロキシは、TLS 1.3（推奨）か P-384 を今のうちに有効にします。**Claude API は将来 TLS 1.3 が必須**になります。証明書をピン留めしている場合は、ピンを確認してください
- **Terraform provider**: 一部の引数と属性がオブジェクトになりました。文字列で指定すると `terraform plan` が止まります。**文字列と比較している場合はエラーにならず、リソースの変更・削除・作成につながる**おそれがあります。[provider の CHANGELOG](https://github.com/anthropics/terraform-provider-anthropic/blob/main/CHANGELOG.md) を確認してから更新してください

出典: [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)

---

## まとめ — どの機能をいつ使うか

2026年5〜6月の Messages API 新機能は、「**品質を上げる**」「**コストを下げる**」「**運用を見通せるようにする**」の3方向に効きます。

- **検索を伴う回答の品質とコストを両取りしたい** → Web 検索 GA + 動的フィルタリング（`web_search_20260209` 以降 + code execution）。財務系は SEC filing 強化も追い風。
- **長時間セッションでキャッシュが効かない理由を突き止めたい** → Cache Diagnostics（`cache-diagnosis-2026-04-07`、`cache_miss_reason` 6種で原因特定）。
- **会話途中で指示を変えてもキャッシュを壊したくない** → Opus 4.8 の会話途中 system メッセージ。
- **拒否の種類に応じて後段処理を分けたい** → `stop_details.category` でルーティング。
- **長期エージェントの品質をコストを抑えて底上げしたい** → Advisor Tool（[専用記事](/mdTechKnowledge/blog/anthropic-advisor-tool-guide/)参照）。

これらは独立機能ですが、特に **Cache Diagnostics × 会話途中 system メッセージ** はキャッシュ運用で補完し合うため、長時間エージェントを運用するチームは両方をセットで導入する価値があります。

- **Opus 5 に切替予定/済みで `xhigh`/`max` effort を使っている** → thinking disabled の可否を確認（400 エラー回避）。**会話途中でツール構成を変えたい** → Mid-conversation tool changes beta。**拒否時のフォールバックを自動化したい** → `fallbacks` の `"default"` モード。
- **ブラウザ操作を自動化したい** → Browser use tool（`browser_toolset_20260801`）。**PC画面全体の操作が必要** → Computer use tool（GA済み、betaヘッダー不要）。**Files/Skills/Admin APIをbetaヘッダーなしで使いたい** → いずれも2026-08-19にGA昇格済み。**Python SDKをこれから更新する** → v1.0の破壊的変更（`httpx2`移行・サンプリングパラメータ削除等）を事前確認。
- **Cowork・Claude Code・Claude Science・M365セッションを監査対象にしたい** → Compliance API（Cowork/Claude CodeはGA、Claude Science/M365はベータ）。**Admin APIを自社言語のSDKから直接呼びたい** → `client.beta.organization`（ant CLI・Python/TypeScript/C#/Go/Java/PHP/Ruby対応）。
- **Files/Skills APIをSDKからbetaヘッダーなしで呼びたい** → 各SDK最新版（Python 1.2.0以降等）に更新（`BetaSkill`→`BetaContainerSkill`のリネームに注意）。**キー発行者を個人/サービスアカウント単位で追跡したい** → Console の Personal keys / Service account keys。
- **大量の分類・抽出・サブエージェント処理を安く速く回したい** → Claude Haiku 5.5（$0.10/$0.50、100Kトークン超は単価5倍の2段階）。Haiku 4.5 からは `budget_tokens`・サンプリング指定・prefill が400エラーになるため事前に洗い出す。**モデルの能力をコードで判定したい** → Models API の `line` / `capabilities` フィールド。
- **Fable 5.1/Mythos 5.1に切替予定** → `tool_choice`の`any`/`tool`指定コードを事前に洗い出す（400エラー回避）。**古いモデルとthinking blockを共有する構成がある** → 保持ルール変更でblockが破棄される点に注意。**キャッシュ多用のワークロードでコストを下げたい** → キャッシュ読み取り90%削減の恩恵が大きい。
- **拒否（refusal）のコストを見積もりたい** → 2026-09-24 以降、`stop_details.category` が `bio` / `frontier_llm` / `reasoning_extraction` の拒否は**出力前でも課金**される（`cyber` / `general_harms` / `null` は課金されない）。`category` で分岐し、対象カテゴリの拒否コストを見積もりに入れる。**Compliance API の Activity Feed で名称・タイトルを表示している** → 常に空になったため、IDから引く（`read:compliance_user_data` の Compliance Access Key）。

## 参考資料

- [Claude Platform リリースノート（公式・一次ソース）](https://platform.claude.com/docs/en/release-notes/overview)
- [Message threads（公式ドキュメント・第29章の出典）](https://platform.claude.com/docs/en/build-with-claude/message-threads)
- [Text watermark（公式ドキュメント・第30章の出典）](https://platform.claude.com/docs/en/build-with-claude/text-watermark)
- [What's new in Claude Fable 5.2（公式ドキュメント・第31章の出典）](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2)
- [Web search tool（公式ドキュメント）](https://platform.claude.com/docs/en/agents-and-tools/tool-use/web-search-tool)
- [Improved web search with dynamic filtering（公式ブログ・ベンチ数値の出典）](https://claude.com/blog/improved-web-search-with-dynamic-filtering)
- [Cache diagnostics（公式ドキュメント・`cache_miss_reason` 6種の出典）](https://platform.claude.com/docs/en/build-with-claude/cache-diagnostics)
- [Mid-conversation system messages（公式ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages)
- [Refusals and fallback / `stop_details`（公式ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
- [Prompt caching（公式ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Code execution tool（公式ドキュメント・併用無料の出典）](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool)
- [Advisor tool（公式ドキュメント）](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)
- [Anthropic 公式: Claude Opus 5 の変更点](https://platform.claude.com/docs/en/about-claude/models/whats-new-opus-5)
- 関連記事: [Advisor Tool 完全ガイド](/mdTechKnowledge/blog/anthropic-advisor-tool-guide/)
- 関連記事: [Claude Opus 4.8 完全ガイド](/mdTechKnowledge/blog/claude-opus-4-8-guide/)
- 関連記事: [Anthropic Rate Limits API 完全ガイド](/mdTechKnowledge/blog/anthropic-rate-limits-api-guide/)
- [Browser use tool（公式ドキュメント）](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool)
- [Anthropic Python SDK（公式ドキュメント）](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python)
- [Python SDK v1.0 移行ガイド（公式GitHub）](https://github.com/anthropics/anthropic-sdk-python/blob/main/MIGRATION.md)
