---
title: "Claude Code の Effort レベルを /effort で選ぶ — low〜max と ultracode（xhigh + workflows）の6段階ガイド"
date: 2026-06-19
updatedDate: 2026-12-19
category: "Claude技術解説"
tags: ["Claude Code", "effort", "ultracode", "Dynamic Workflows", "xhigh", "Opus 4.8", "設定"]
excerpt: "Claude Code の /effort コマンドで選べる Effort レベル（low / medium / high / xhigh / max / ultracode）を、実際のスライダー画面とともに解説。各レベルの『速度 vs 知能・トークン消費』のトレードオフ、Opus 4.8 の既定（high）、最上位の ultracode が『xhigh + workflows』＝xhigh 推論に Dynamic Workflows の自動オーケストレーションを足したものである正体、永続レベルとセッション限定レベルの違い、操作方法に加え、v2.1.267で追加された`maxEffortLevel`設定（Bedrock/Vertex/Foundryを含む全プロバイダ横断でeffortの上限をキャップ）までをまとめる。 2026-11-19更新: Claude Fable 5.2 以降、Claude Code の既定 effort が medium になった点（API の既定は high のまま）を追記。 2026-12-19更新: 管理者が effort を固定する lockedEffortLevel（v2.1.340）を追記。"
draft: false
---

## はじめに — /effort で「速度と知能のバランス」を選ぶ

Claude Code には、応答にどれだけの推論リソース（思考の深さ・トークン）を使うかを切り替える **Effort レベル** があります。`/effort` コマンドを実行すると、**`Faster`（速い）〜`Smarter`（賢い）** の軸でレベルを選ぶスライダー UI が表示されます。

実際の画面はこうです：

![Claude Code の /effort コマンドの Effort レベル選択スライダー。low / medium / high / xhigh / max と、別枠の ultracode（xhigh + workflows）](/mdTechKnowledge/images/claude-effort-slider.png)

スライダーは **low → medium → high → xhigh → max** と「速い→賢い」に並び、その先に特別枠として **ultracode（xhigh + workflows）** が置かれています。操作は **`+` / `>`（または ←/→）で調整、`Enter` で確定、`Esc` でキャンセル**です。

### 動画で見る（22秒）

`/effort` でスライダーを動かし、最右の **ultracode（xhigh + workflows）** を選ぶまでの操作を、短い動画で示します。

<iframe width="100%" style="aspect-ratio: 16 / 9;" src="https://www.youtube.com/embed/2bIInRbHcUw" title="Claude Code /effort で ultracode を選ぶ操作" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

---

## 1. Effort レベルは6段階

| レベル | 位置づけ | 向くタスク | 永続性 |
|:---|:---|:---|:---|
| **low** | 最速・最軽量 | レイテンシ重視、知能をあまり要さない単純作業 | セッションをまたいで永続 |
| **medium** | 軽量 | コスト重視で多少の知能低下を許容できる作業 | 永続 |
| **high** | バランス（**Opus 4.8 の既定**） | トークンと知能のバランスを取りたい通常作業 | 永続 |
| **xhigh** | 高負荷 | より深い推論が要る難しい作業（Opus 4.7 の既定） | 永続 |
| **max** | 最深 | 最も難しい単発タスク。トークン上限なし | **セッション限定** |
| **ultracode** | xhigh + workflows | 構造が決まった大規模タスクを自動でワークフロー化 | **セッション限定** |

> **永続レベルとセッション限定レベル**：`low`〜`xhigh` は設定として永続します（次回セッションでも維持）。一方 **`max` と `ultracode` はセッション限定**で、`/effort high` などで通常レベルに戻すまでの一時設定です。設定ファイル（`effortLevel`）に書けるのは `low / medium / high / xhigh` のみで、`max` と `ultracode` は書けません。

---

## 2. max と ultracode は「使いどころを選ぶ」

スライダーで `max` や `ultracode` 側にカーソルを合わせると、警告が表示されます：

> *"May use excessive tokens, resulting in long response times or overthinking. Use sparingly for the hardest tasks."*
> （過剰なトークンを消費し、応答が長時間化したり「考えすぎ」になったりする可能性があります。最も難しいタスクにのみ控えめに使ってください）

`max` は「最深の推論・トークン上限なし」ですが、**過剰思考（overthinking）で収穫逓減**になりやすく、常用は非推奨です。`high` を基準に、本当に難しいタスクだけ一段上げるのが実務的です。

---

## 3. ultracode の正体 —「xhigh + workflows」

スライダー上で ultracode の下に **`xhigh + workflows`** と書かれているとおり、ultracode は単なる「最も賢い effort レベル」ではありません。正確には：

- **xhigh 相当の推論**をモデルに送りつつ、
- **タスクごとに Claude が Dynamic Workflows（動的ワークフロー）を自動でオーケストレーションする**設定

です。つまり1つのリクエストが「理解 → 変更 → 検証」といった連続ワークフローになり、**多数のサブエージェントが並列で動く**ことがあります（Dynamic Workflows は同時最大16・総計最大1000サブエージェント）。仕組みの詳細は関連記事を参照してください。

### `/effort ultracode`（設定）と `ultracode`（トリガー語）の違い

紛らわしいのですが、`ultracode` には2つの使い方があります：

| 使い方 | 効果 | 範囲 |
|:---|:---|:---|
| **`/effort ultracode`**（このスライダー） | セッション全体を「xhigh + ワークフロー自動化」モードに | **全タスク**がワークフロー化されうる（トークン・時間が増える） |
| **プロンプトに `ultracode` と一語添える** | その単発タスクだけをワークフロー化 | **単発のみ** |

セッション全体を高負荷モードにしたいなら `/effort ultracode`、単発だけワークフロー化したいなら本文に `ultracode` と書く、と使い分けます。`/effort high` でいつでも通常モードに戻せます。

---

## 4. どう選ぶか（実務の目安）

- **日常のコーディング・調べもの** → `high`（既定のまま）でOK
- **軽い定型作業でコスト・速度を優先** → `low` / `medium`
- **設計が難しく深く考えさせたい単発** → `xhigh`（永続）か `max`（セッション限定・使い切り）
- **大規模な移行・監査・多視点検証など、構造が決まった大量処理** → `ultracode`（ワークフローで大量並列）

迷ったら **`high` を基準**に、難しいタスクだけ一段上げるのが、コストと品質のバランスを取りやすい運用です。

## 5. Claude Sonnet 5 が新デフォルトに（2026-07-01 追記）

2026年6月30日（PT）に **Claude Sonnet 5** がリリースされ、**Claude Code・Free・Pro の新デフォルトモデル**になりました。effort 周りで押さえるべき変更は2点です。

- **Claude API でのデフォルト effort は `high`**。Sonnet 5 を API で使うと既定で高めの effort になるため、コスト重視なら明示的に下げる。
- **新トークナイザを採用し、同一テキストで約30%トークン増**。effort とは別に、入出力トークン量そのものが増えるため、コスト試算・コンテキスト消費に影響する。

Claude Code では `/effort` で従来どおり段階を選べます。Sonnet 5 の詳細は [Claude Sonnet 5 完全ガイド](/mdTechKnowledge/blog/claude-sonnet-5-guide/) を参照。

---

## 6. `maxEffortLevel` — 全プロバイダ横断でeffortの上限をキャップ（v2.1.267）

**Claude Code v2.1.267** で、**`maxEffortLevel`** 設定が追加されました。組織やチーム単位で「これ以上のeffortは使わせない」という上限を設定できる機能です。

- **設定場所**: トップレベル、または`modelSettings`配下でモデルごとに個別指定も可能
- **適用範囲**: **Bedrock・Vertex・Foundryを含む全プロバイダ**でキャップが効く（特定のプロバイダだけの制限ではない）
- **ユーザー側の挙動**: 上限より**低いレベルは引き続き自由に選択可能**。`/effort`で上限を超えるレベルを指定してもキャップされる

コスト管理の観点で、`xhigh`/`max`のような高effortレベルを組織全体で使わせたくない場合に、個々のユーザーが`/effort`で誤って高負荷な設定を選んでしまうのを防げます。第2章で触れた「maxとultracodeは使いどころを選ぶ」高コストなレベルに対して、組織側から機械的に歯止めをかける手段と言えます。

出典: [Claude Code CHANGELOG（v2.1.267）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 7. 【2026-11-19追記】Fable 5.2 では Claude Code の既定が `medium` — API の既定とは違う

**2026年11月9日（PT）**に Claude Fable 5.2 が出て、Claude Code と Claude apps の既定の effort が **`medium`** になりました。Anthropic の発表ページは「Medium effort（Claude apps と Claude Code の既定）では、Fable 5.2 は難しいタスクを Fable 5.1 より少ないトークンで処理する」と説明しています。Claude Code の公式ドキュメント（モデル設定）は、既定を次のように書いています。

> Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 の既定は `medium`、Opus 4.7 の既定は `xhigh`。effort レベルの表にある他のモデルの既定は `high`。

| モデル | Claude Code の既定 | Claude API の既定（`effort` 省略時） |
|:---|:---:|:---:|
| **Fable 5.2** | **medium** | **high** |
| Opus 5.5 | medium | medium |
| Sonnet 5.5 | medium | high |
| Haiku 5.5 | medium | medium |
| Opus 4.7 | xhigh | high |
| 上記以外（Opus 4.8 など、表にあるモデル） | high | high |

**押さえるべき点**

- **Claude Code と API で既定が違うモデルがあります**。Fable 5.2 は、Claude Code では `medium`、Messages API では `high` です。API の公式ドキュメントは、Fable 5.2 でも「まず `high` から始める」としています（`xhigh` は最も難しい長時間のコーディング・エージェント作業で、効果を測れたときに。`max` はモデルの上限を測るときなど）。同じモデルでも、使う入口によって既定が違うことを前提にしてください。
- **本稿の第1章・第4章の「`high` が既定」は、Opus 4.8 など `high` が既定のモデルの話です**。Fable 5.2・Opus 5.5・Sonnet 5.5・Haiku 5.5 では、Claude Code の既定の出発点が `medium` です。第5章の「Sonnet 5 は `high`」も、Sonnet 5.5 では当てはまりません。
- **effort はモデルごとに保存されます**。`/effort` のスライダーで `Enter` を押すか、レベルを入力して確定すると、**そのモデルの既定として保存**され、以降のセッションに適用されます。`s` を押すと**そのセッションだけ**に適用されます。以前の `effortLevel`（最上位のキー）は、Opus 5.5 には効きません。Opus 5.5 以降は、自分で選ぶまでそのモデルの既定で始まります。
- **Claude Code が使う effort は、次の順で決まります**（最初に当てはまるもの）: ① 環境変数 `CLAUDE_CODE_EFFORT_LEVEL` ② セッション中の選択（`/effort`・`/model` ピッカー） ③ `--effort` フラグ ④ 設定（モデル別に保存されたレベル、または `effortLevel`） ⑤ モデルの既定。
- **Fable 5.2 のプロンプトの注意**（Platform ドキュメント）: 「考えすぎないで」という行は、`medium` 以上では thinking を止めないことがあります。簡単なターンは、プロンプトではなく effort を下げて対処します。`low` や `medium` では、長い多段のタスクで、残りの一覧を示して途中でターンを終えることが多くなります。

Fable 5.2 の API 側の変更点は [Anthropic Messages API 新機能まとめ](/mdTechKnowledge/blog/anthropic-messages-api-new-features-2026/) の第31章、料金は [Claude 単価総覧](/mdTechKnowledge/blog/claude-pricing-overview/) を参照してください。

出典: [Claude Fable 5.2 と Mythos 5.2（Anthropic 公式、2026-11-09）](https://www.anthropic.com/claude-fable-and-mythos-5-2) ／ [Model configuration — Adjust effort level（Claude Code ドキュメント）](https://code.claude.com/docs/en/model-config) ／ [Effort（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/build-with-claude/effort)

---

## 8. 【2026-12-19追記】`lockedEffortLevel` — 管理者が effort を固定できる（v2.1.340）

**v2.1.340**（2026-12-08 PT）で、管理設定（managed settings）に **`lockedEffortLevel`** が追加されました。組織の管理者が、**組織の effort レベルを固定**できます。

- 第6章の `maxEffortLevel` は「上限」を決める設定で、下のレベルは自由に選べます。`lockedEffortLevel` は**固定**です
- 同じ版で、`maxEffortLevel` や `forceLoginMethod` の綴り間違いなどが、警告なしに無視される問題も修正されました

出典: [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

---

## 関連記事

- [Claude Code Dynamic Workflows 完全ガイド](/mdTechKnowledge/blog/claude-code-dynamic-workflows-guide/) — ultracode が起動する「最大1000サブエージェントの並列実行」の仕組み
- [Agent Teams と Dynamic Workflows は何が違うのか](/mdTechKnowledge/blog/agent-teams-vs-dynamic-workflows/) — サブエージェント方式と独立セッション方式の違い

---

*本記事は2026年6月時点の Claude Code の挙動・公式ドキュメントに基づきます。Effort レベルの名称・既定・挙動はバージョンにより変わる可能性があります。*
