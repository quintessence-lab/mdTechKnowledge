---
title: "Anthropic モデル廃止スケジュール & 移行ガイド — 1Mコンテキストβ廃止・Sonnet/Opus 4 廃止の対応"
date: 2026-05-02
updatedDate: 2026-12-03
category: "Claude技術解説"
tags: ["Claude", "Anthropic", "API", "モデル廃止", "移行", "1Mコンテキスト", "Sonnet 4", "Opus 4", "Opus 4.1", "Opus 4.8", "Sonnet 4.5", "Sonnet 5.5", "extended thinking", "Agent SDK", "課金"]
excerpt: "2026年4月30日に1Mコンテキストβ（context-1m-2025-08-07）が廃止、2026年6月15日にSonnet 4 (claude-sonnet-4-0)とOpus 4 (claude-opus-4-0)が廃止された（リタイア済み）。本稿では緊急度の高い2件の廃止について、影響範囲・移行手順・extended thinkingの変更点・テストスニペット・ロールバック戦略まで体系的に整理する。【2026-06-08更新】6/15は同日にAgent SDK／claude -p（headless）の課金分離（独立クレジットプール: Pro $20／Max 5x $100／Max 20x $200、ロールオーバーなし）も発生（§10）。さらに2026-06-05にOpus 4.1（claude-opus-4-1-20250805）がDeprecated通知され、2026-08-05リタイア・移行先claude-opus-4-8に確定。【2026-06-16更新】6/15のSonnet 4／Opus 4リタイアは実施済み。旧モデルID指定はエラー化するため移行完了の確認を推奨。【2026-08-06更新】Opus 4.1も予定通り8/5にリタイア完了を公式ページで確認、未移行はエラーになる。【2026-09-30更新】Claude Sonnet 4.5（claude-sonnet-4-5-20250929）の廃止を新たに通知、Claude APIでのリタイアは2026年11月30日・移行先はClaude Sonnet 5.5。 2026-11-28更新: Claude Opus 4.5 の廃止通知（2026-11-23、リタイアは2027-01-22）を第15章に追記。 2026-12-03更新: Sonnet 4.5 のリタイアと Opus 4.8 の fast mode 削除が 2026-11-30 に実施されたことを第16章に追記。"
draft: false
---

> ## ✅ 【実施済み】Sonnet 4 / Opus 4 はリタイア完了
>
> **2026年6月15日（PT基準の日付）に `claude-sonnet-4-20250514`（Sonnet 4）と `claude-opus-4-20250514`（Opus 4）がリタイアしました。** リタイア日を過ぎたため、これらのモデルIDを指定したAPIリクエストは**失敗（エラー応答）**します（[公式: Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)）。**まだ移行が済んでいない場合は、本番・CI・バッチで旧モデルID（`claude-sonnet-4-0` / `claude-opus-4-0` / `-20250514` サフィックス）が残っていないか至急確認してください。**
>
> - **対象モデルID**: `claude-sonnet-4-20250514`（別名 `claude-sonnet-4-0`） / `claude-opus-4-20250514`（別名 `claude-opus-4-0`）
> - **公式推奨の移行先**: Sonnet 4 → **`claude-sonnet-4-6`** ／ Opus 4 → **`claude-opus-4-8`**（※Opus 4.8 リリース後、公式の推奨移行先は 4.7 から **4.8** に更新されました。段階移行で1世代前の `claude-opus-4-7` を経由する選択肢も実務的に有効）
> - **影響**: リタイア後は旧モデルIDへのロールバックが原理的に不可。多くのケースはモデルID文字列の置換（≒1行変更）で済みますが、**Opus 4.8 へ移す場合は `budget_tokens` 非対応・`temperature`/`top_p`/`top_k` の非デフォルト値で 400 エラー**となる点に注意（本記事 §5・§9 参照）。
> - **対応の目安**: リタイアは**完了済み**です。未対応の箇所がある場合は、エラー発生を前提にフォールバックを挟みつつ即時に移行を完了させてください。
>
> 注: リタイア日は公式ページ上『June 15, 2026』という日付表記であり、**具体的な時刻（時分・タイムゾーン）はAnthropic公式に明記がありません**。日付境界はPTを想定し、JSTでは余裕をもって6月15日中の完了を推奨します。

> ## 🔔 【2026-09-30追記】Claude Sonnet 4.5 の廃止を新たに通知 — リタイアは2026-11-30
>
> **2026年9月30日（PT）、Anthropicは `claude-sonnet-4-5-20250929`（Claude Sonnet 4.5）の廃止を通知しました。** Claude API上でのリタイア予定日は **2026年11月30日**です。公式の文言は次のとおりです。
>
> > "We announced the deprecation of the Claude Sonnet 4.5 model (`claude-sonnet-4-5-20250929`), with retirement on the Claude API scheduled for November 30, 2026. We recommend migrating to Claude Sonnet 5.5."
>
> - **対象モデルID**: `claude-sonnet-4-5-20250929`
> - **リタイア予定日**: **2026年11月30日**（Claude API）
> - **公式推奨の移行先**: **Claude Sonnet 5.5**（`claude-sonnet-5-5`）。Sonnet 5.5はAnthropic APIの既定Sonnetモデルで、価格はSonnet 4.5と同額帯（$2/$10 per MTok）のまま出力速度が向上しています。詳細は[Claude Sonnet 5 完全ガイド](/mdTechKnowledge/blog/claude-sonnet-5-guide/)の後継節、および[公式移行ガイド](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45)を参照
> - **【2026-12-03更新】2026-11-30 に実施されました**（Claude API）。**`claude-sonnet-4-5-20250929` と日付なしの `claude-sonnet-4-5` は、Claude API でエラーを返す状態です**。9月30日の通知時点では「廃止通知」段階でしたが、現在は第16章のとおり**リタイア済み**です
>
> 出典: [Anthropic Platform リリースノート（2026-09-30）](https://platform.claude.com/docs/en/release-notes/overview)

## はじめに

Anthropic API利用者にとって、2026年5月初旬は**緊急度の高いモデル廃止が2件同時進行する**節目です。

1. **2026-04-30**: ベータヘッダー `context-1m-2025-08-07` が廃止 — Sonnet 4.5 / Sonnet 4 で1Mコンテキストが無効化
2. **2026-06-15**: `claude-sonnet-4-0` (Sonnet 4) と `claude-opus-4-0` (Opus 4) がリタイア — APIエラー化

本記事では、両者の影響範囲・移行手順・運用上の注意点を**API直叩き／SDK経由／Bedrock・Vertex・Foundry**の各経路別に整理し、最後に**extended thinkingの変更点**と**確認用テストスニペット**、**ロールバック戦略**まで一気通貫で解説します。

---

## 1. 廃止スケジュール一覧

### 直近で対応が必要なリタイア

| リタイア日 | 対象 | 種別 | 推奨移行先 |
|:---|:---|:---|:---|
| **2026-04-30** | `context-1m-2025-08-07` ベータヘッダー | ヘッダー | ヘッダー削除＋Sonnet 4.6へ移行 |
| **2026-06-15** | `claude-sonnet-4-20250514` (Sonnet 4) | モデル | `claude-sonnet-4-6` |
| **2026-06-15** | `claude-opus-4-20250514` (Opus 4) | モデル | `claude-opus-4-8`（公式推奨。段階移行なら `claude-opus-4-7` も可） |
| **2026-06-30** | `claude-mythos-preview` (Mythos Preview) | モデル | `claude-mythos-5`（⚠️輸出管理で停止中／一般版は `claude-fable-5`） |

### 公式ステータステーブル（2026年6月24日時点抜粋）

| API モデル名 | 状態 | 廃止通知日 | リタイア予定日 |
|:---|:---|:---|:---|
| `claude-opus-4-8` | **Active（最新フラッグシップ）** | — | 2027-05-28 以降 |
| `claude-opus-4-7` | Active | — | 2027-04-16 以降 |
| `claude-opus-4-6` | Active | — | 2027-02-05 以降 |
| `claude-opus-4-5-20251101` | Active | — | 2026-11-24 以降 |
| `claude-opus-4-1-20250805` | **Retired（2026-08-06追記・完了確認）** | 2026-06-05 | **2026-08-05** |
| `claude-opus-4-20250514` | **Retired（完了）** | 2026-04-14 | **2026-06-15（完了）** |
| `claude-sonnet-4-6` | Active | — | 2027-02-17 以降 |
| `claude-sonnet-4-5-20250929` | Active | — | 2026-09-29 以降 |
| `claude-sonnet-4-20250514` | **Retired（完了）** | 2026-04-14 | **2026-06-15（完了）** |
| `claude-haiku-4-5-20251001` | Active | — | 2026-10-15 以降 |
| `claude-mythos-preview` | **Deprecated（6/30 リタイア予定）** | — | **2026-06-30** |
| `claude-3-haiku-20240307` | **Retired** | 2026-02-19 | 2026-04-20（**完了**） |

> **【2026-06-24追記】Claude Mythos Preview が 2026-06-30 にリタイア予定**: 公式の Model deprecations ページにより、初代セキュリティ特化版 `claude-mythos-preview` は **2026年6月30日にリタイア**します（残りわずか）。公式の移行先は後継の **`claude-mythos-5`** ですが、**Mythos 5 は 2026-06-12 の米輸出管理指令で全ユーザー向けにアクセス停止中**との報道があり（復旧時期未発表）、一般提供の同等代替 `claude-fable-5` も同じ停止対象とされています（公式 docs は停止に触れず Mythos 5 を移行先として案内し続けている点に注意。両論併記）。Mythos 系を利用中の場合、移行先が実質利用不可となるリスクを織り込んでください。詳細は [米政府、Claude Fable 5 と Mythos 5 を停止](/mdTechKnowledge/blog/claude-fable-5-export-control-suspension/) 参照。

> **【2026-06-08追記】Claude Opus 4.1 が Deprecated に**: 2026年6月5日（PT）、Anthropic は `claude-opus-4-1-20250805`（Opus 4.1）の廃止を通知しました。**リタイア予定日は 2026年8月5日**、**公式推奨の移行先は `claude-opus-4-8`** です。6/15 の Sonnet 4 / Opus 4 リタイアに続く対応として、Opus 4.1 利用者は 8/5 までに `claude-opus-4-8` への移行を計画してください。
>
> **【2026-08-06追記】予定通りリタイア完了を確認**: 公式の[Model deprecationsページ](https://platform.claude.com/docs/en/about-claude/model-deprecations)で、`claude-opus-4-1-20250805` のステータスが **`Retired`** になっていることを確認しました。**未移行のリクエストは現在エラーを返します。** 移行先は引き続き `claude-opus-4-8`（同額の `claude-opus-5` も選択可）です。

リタイア後は該当モデルIDを指定したリクエストはエラー応答（典型的には`404 not_found_error` または `400 invalid_request`）となります。

### モデル状態の用語整理

| 状態 | 意味 |
|:---|:---|
| **Active** | 正式サポート、推奨 |
| **Legacy** | 更新は止まったが利用可。将来の廃止候補 |
| **Deprecated** | 利用は可能だが推奨外。リタイア日が確定 |
| **Retired** | リタイア完了。リクエストは失敗する |

---

## 2. 影響範囲（経路別）

廃止の影響は、API利用経路によって細かく異なります。

### 2.1 Anthropic API 直叩き

| 影響 | 詳細 |
|:---|:---|
| 1Mコンテキスト | `anthropic-beta: context-1m-2025-08-07` ヘッダーが**4/30以降は無視される**。200kトークン超のプロンプトは `400 invalid_request_error` で拒否 |
| Sonnet 4 / Opus 4 | 6/15以降、`claude-sonnet-4-0` `claude-opus-4-0` を指定したリクエストが失敗 |

### 2.2 公式SDK（Python / TypeScript / Go / Java / .NET / PHP / Ruby）

SDKは内部で`messages.create`等のAPIをラップしているだけなので、**モデルID文字列の参照箇所**を更新する以外の対応は基本不要です。ただし、SDKメジャーバージョンによってはdeprecatedモデルへの自動フォールバックが入っていないため、明示的な置換が必要です。

```python
# Before
client.messages.create(model="claude-sonnet-4-0", ...)

# After
client.messages.create(model="claude-sonnet-4-6", ...)
```

### 2.3 Amazon Bedrock

| 影響 | 詳細 |
|:---|:---|
| モデルID | Bedrock経由のARN（例: `anthropic.claude-sonnet-4-v1:0`）も同期して廃止される。**Bedrock側のリリースノートで対応版モデルARNへ移行** |
| 1Mコンテキスト | Bedrockでは元から1Mベータが提供されていない地域があり、ヘッダー方式とは挙動が異なる。**地域別の最新告知を確認** |

### 2.4 Google Cloud Vertex AI

| 影響 | 詳細 |
|:---|:---|
| パブリッシャーモデル | `publishers/anthropic/models/claude-sonnet-4` 等のパスが廃止対象。**4.6/4.7パスへ更新** |
| 認証 | Vertexは`anthropic-beta`ヘッダーを直接渡せないため、SDK側のVertex対応版で**ベータ機能の有無自体が異なる**点に注意 |

### 2.5 Microsoft Foundry（Azure AI Foundry）

| 影響 | 詳細 |
|:---|:---|
| デプロイメント名 | Foundryでデプロイ時に付けた名前は保持されるが、**裏側のモデルバージョンは更新が必要** |
| 通知タイミング | Anthropic本家より遅れて反映されるケースがある。Foundry管理画面の通知も並行確認 |

---

## 3. 1Mコンテキストβ廃止の詳細

### 何が変わるか

2026年4月30日付で、**`context-1m-2025-08-07`** ベータヘッダーは Sonnet 4.5 / Sonnet 4 から廃止されます。これにより:

1. ヘッダーは**無視され、200kトークン上限が適用**される
2. 200k超のプロンプトは**`400` エラー**で拒否される
3. 専用の**長コンテキストレート制限**（プレミアム枠）は標準制限に統合される

### 価格面の変化

廃止前: 200kトークン超の入力には**長コンテキストプレミアム**として、入力2倍・出力1.5倍が課金されていました。

廃止後: 後継のSonnet 4.6では、**$3 / $15 の標準価格を900kトークンまで適用**する形に変わり、追加料金なしで長コンテキストが扱えます（Opus 4.7も同様に1M標準価格）。

### 移行ステップ（SDK利用例）

```python
import anthropic

client = anthropic.Anthropic()

# === 廃止前（〜2026-04-30） ===
response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=4096,
    messages=[{"role": "user", "content": large_text}],
    extra_headers={"anthropic-beta": "context-1m-2025-08-07"},
)

# === 廃止後（2026-04-30以降の推奨） ===
response = client.messages.create(
    model="claude-sonnet-4-6",   # モデルIDを更新
    max_tokens=4096,
    messages=[{"role": "user", "content": large_text}],
    # ベータヘッダーは不要（標準で長コンテキスト対応）
)
```

### コードベース全体の置換

```bash
# プロジェクト内を grep して、ヘッダー指定箇所を洗い出す
grep -rn "context-1m-2025-08-07" .

# 環境変数化していれば一括差し替え
# .env: ANTHROPIC_LONG_CONTEXT_BETA=context-1m-2025-08-07 → 削除
```

### Sonnet 4 → Sonnet 4.6 の互換性

API面の主要な互換性は維持されており、`messages.create`のパラメータ・レスポンス構造はそのままです。ただし、**プロンプトキャッシュのキー**はモデルIDに紐づくため、**キャッシュは再ウォーミングが必要**です。バッチで動かしているシステムでは、初回のレスポンスタイムが一時的に伸びる点を運用通知に含めると安全です。

---

## 4. Sonnet 4 / Opus 4 廃止の詳細

### 廃止対象と推奨移行先

| 廃止モデル | 廃止日 | デフォルト移行先（公式） | 代替候補（コスト/段階移行） | パフォーマンス重視 |
|:---|:---|:---|:---|:---|
| `claude-sonnet-4-20250514`<br>（Claude 4.0 初回リリース世代） | 2026-06-15 | `claude-sonnet-4-6` | `claude-sonnet-4-5-20250929` | `claude-opus-4-7` |
| `claude-opus-4-20250514`<br>（Claude 4.0 初回リリース世代） | 2026-06-15 | `claude-opus-4-8`（公式推奨） | `claude-opus-4-7` / `claude-opus-4-6` / `claude-opus-4-5-20251101` | `claude-opus-4-8` |

> Anthropic 公式（[Model deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)）の推奨移行先は、Sonnet 4 → **`claude-sonnet-4-6`**、Opus 4 → **`claude-opus-4-8`** です（Opus 4.8 リリース後、Opus 4 の推奨移行先は 4.7 から 4.8 へ更新されました）。プロンプト互換性検証や段階移行のリスク低減のため、Opus 系では **1世代前の `claude-opus-4-7` を経由する**、あるいはさらに前の **4-5系（2026年9月末まで Active 維持予定）を経由する**選択肢も実務的に有効です。なお Opus 4.8 へ直接移す場合は `budget_tokens` 非対応・`temperature`/`top_p`/`top_k` の非デフォルト値で 400 エラーとなる点に留意してください（§9 参照）。

価格・速度バランスを保つなら**Sonnet 4 → Sonnet 4.6**、知能優先で完全に置換するなら**Sonnet 4 → Opus 4.7**を選びます。

### モデルIDの典型パターン

```python
# === 古い指定（リタイア対象） ===
MODEL = "claude-sonnet-4-0"
# または
MODEL = "claude-sonnet-4-20250514"
MODEL = "claude-opus-4-0"
MODEL = "claude-opus-4-20250514"

# === 推奨指定（2026年5月19日時点） ===
MODEL = "claude-sonnet-4-6"      # Sonnet系の最新
MODEL = "claude-opus-4-7"        # Opus系の最新
```

### コードベース内の更新ステップ

#### Step 1: 監査

Anthropic Consoleの**Usage**画面 → **Export** から、API キー × モデル別のCSVを取得し、**廃止対象モデルの利用箇所**を特定します。

```bash
# CSVから対象モデルの利用APIキーを抽出する例
awk -F',' '$3 ~ /claude-(sonnet|opus)-4-2025/' usage.csv
```

#### Step 2: モデルIDを環境変数化

ハードコーディングされたモデルIDは、まず環境変数 or 設定ファイルへ集約します。

```python
# config.py
import os

CLAUDE_MODEL_DEFAULT = os.getenv("CLAUDE_MODEL_DEFAULT", "claude-sonnet-4-6")
CLAUDE_MODEL_HEAVY   = os.getenv("CLAUDE_MODEL_HEAVY",   "claude-opus-4-7")
```

これによりリタイア時の置換が**1箇所修正で済む**ようになります。

#### Step 3: ステージングで先に動作確認

リタイア日の**少なくとも2週間前**にステージングを切り替え、品質劣化・プロンプト互換性・コスト変動を確認します。

#### Step 4: 本番をローリング切替

トラフィックを段階的にシフト。問題があれば即時にロールバックできるよう、新旧モデルIDを切り替えるフィーチャーフラグを用意するのが推奨です。

---

## 5. extended thinking の変更点

### `budget_tokens` 廃止と新方式

旧 Sonnet 4 / Opus 4 では、extended thinkingの推論バジェットは**`thinking.budget_tokens`** で指定していました。

```python
# === 旧方式（Sonnet 4 / Opus 4） ===
response = client.messages.create(
    model="claude-opus-4-0",
    max_tokens=4096,
    thinking={"type": "enabled", "budget_tokens": 16000},
    messages=[...],
)
```

新世代（Sonnet 4.5以降、Opus 4.5以降）では、**`effort`** パラメータによる**抽象レベル指定**が標準になりました。

```python
# === 新方式（Sonnet 4.6 / Opus 4.7） ===
response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=4096,
    thinking={"type": "enabled", "effort": "xhigh"},  # standard / high / xhigh / max
    messages=[...],
)
```

### `effort` レベルの目安

```
standard  →  high  →  xhigh  →  max
 軽量      標準    コーディング  最大限の
                   ・複雑エージェント   推論
                   推奨スタート点
```

### 移行時の注意

| 項目 | 旧 (`budget_tokens`) | 新 (`effort`) |
|:---|:---|:---|
| 指定単位 | トークン数 | 抽象レベル |
| 上限制御 | プログラムで厳密 | モデル側でレベルに応じた可変 |
| コスト見積もり | 上限固定で読みやすい | 平均値ベースで運用 |
| マイグレーション | `budget_tokens` を `effort` レベルへマップ | 16k 程度なら `high`、コーディングは `xhigh` から |

レガシー互換のため、Sonnet 4.6 / Opus 4.7でも当面は`budget_tokens`相当の指定を受け付けるラッパーがSDK側に残っているケースがありますが、**正式には`effort`への移行が推奨**です。

---

## 6. 確認用テストスニペット

### Python（公式SDK）

```python
import os
import anthropic

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

def smoke_test(model: str) -> bool:
    """指定モデルが利用可能か簡易チェック"""
    try:
        resp = client.messages.create(
            model=model,
            max_tokens=64,
            messages=[{"role": "user", "content": "Reply with OK."}],
        )
        text = resp.content[0].text.strip()
        print(f"[{model}] -> {text}")
        return "OK" in text
    except anthropic.NotFoundError:
        print(f"[{model}] retired or not available")
        return False
    except anthropic.APIStatusError as e:
        print(f"[{model}] API error: {e.status_code} {e.message}")
        return False

if __name__ == "__main__":
    for model in [
        "claude-sonnet-4-6",   # 期待: OK
        "claude-opus-4-7",     # 期待: OK
        "claude-sonnet-4-0",   # 6/15以降: NG
        "claude-opus-4-0",     # 6/15以降: NG
    ]:
        smoke_test(model)
```

### curl（直接叩いて確認）

```bash
# Sonnet 4.6 の疎通
curl -s https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 32,
    "messages": [{"role":"user","content":"Reply with OK."}]
  }' | jq '.content[0].text'

# 長コンテキスト（Sonnet 4.6 で900kまで標準対応・ヘッダー不要）
# 古い context-1m ベータを付けても無害（4/30以降は無視される）
```

### 1Mベータヘッダー残存検出（リポジトリ全体）

```bash
# 残存する古いベータヘッダーを洗い出す
rg -n "context-1m-2025-08-07" .
rg -n "claude-(sonnet|opus)-4-(0|20250514)" .
```

### extended thinking の動作確認

```python
resp = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=2048,
    thinking={"type": "enabled", "effort": "xhigh"},
    messages=[{"role": "user", "content": "1から100までの素数を列挙し、その合計を計算してください。"}],
)
for block in resp.content:
    if block.type == "thinking":
        print("[THINKING]", block.thinking[:200], "...")
    elif block.type == "text":
        print("[OUTPUT]", block.text)
```

---

## 7. ロールバック戦略・代替案

### 戦略1: フィーチャーフラグで瞬時切替

```python
# config.py
USE_LEGACY_MODEL = os.getenv("USE_LEGACY_MODEL", "false").lower() == "true"

MODEL = "claude-sonnet-4-0" if USE_LEGACY_MODEL else "claude-sonnet-4-6"
```

リタイア日（2026-06-15）は経過済みのため、**旧モデルへの戻しは原理的に不可**です（6/15 以前はロールバック可能でした）。**未移行の箇所はフォールバック（後述の戦略3）を入れたうえで即時に切替**てください。

### 戦略2: A/Bテストでの段階移行

```python
import random

def pick_model() -> str:
    # 10% を新モデルに振って品質を比較
    return "claude-sonnet-4-6" if random.random() < 0.1 else "claude-sonnet-4-0"
```

- 1日目: 10%
- 3日目: 30%
- 1週間後: 70%
- 2週間後: 100%

### 戦略3: 失敗時のフェイルオーバー（リタイア後はサーバー側でエラー）

リタイア後は旧モデルを呼ぶと`404`が返るため、**try/exceptで捕捉して新モデルにフォールバック**するセーフティネットを挟むのが定石です。

```python
def call_with_fallback(messages):
    try:
        return client.messages.create(model="claude-sonnet-4-6", max_tokens=2048, messages=messages)
    except anthropic.NotFoundError:
        # まずありえない経路だが、転ばぬ先の杖
        return client.messages.create(model="claude-haiku-4-5", max_tokens=2048, messages=messages)
```

### 戦略4: コスト最適化を狙った再選定

廃止を機に**モデル選定そのものを見直す**のも合理的です。たとえば「軽い分類タスクはHaiku 4.5に寄せる」「Heavy推論はOpus 4.7のxhigh effort一択にする」など、コスト＝品質バランスの再設計を組み込みやすい節目です。

| 旧構成 | 移行先候補 | 想定効果 |
|:---|:---|:---|
| Sonnet 4 (一般タスク) | Sonnet 4.6 | 同等価格・同等以上の知能・900k標準対応 |
| Sonnet 4 (大量分類) | Haiku 4.5 | コスト大幅減・速度向上 |
| Opus 4 (重推論) | Opus 4.7 + xhigh | 1M標準対応・推論深度ジャンプ |
| Sonnet 4 + 1Mベータ | Sonnet 4.6 | プレミアム廃止で**実質コスト減** |

---

## 8. 移行チェックリスト

```
[ ] Anthropic Console > Usage で旧モデルの利用箇所を抽出
[ ] context-1m-2025-08-07 ヘッダーの残存を grep で確認
[ ] claude-sonnet-4-0 / claude-opus-4-0 / -20250514 サフィックスの残存確認
[ ] 環境変数化（CLAUDE_MODEL_DEFAULT 等）で1箇所管理に
[ ] ステージング環境で新モデルの動作確認（疎通・出力品質）
[ ] extended thinking 利用箇所で budget_tokens → effort へ書き換え
[ ] プロンプトキャッシュの再ウォーミング計画
[ ] 本番ローリング切替の段取り（A/B、フィーチャーフラグ）
[ ] 6/15 リタイア日まで2週間以上の余裕を持って完了
[ ] Bedrock / Vertex / Foundry 経由は各プラットフォームの告知も並行確認
```

---

## 9. 【2026年5月追記】Claude Opus 4.8 リリースと移行上の留意点

2026年5月28日（PT）／5月29日（JST）、新フラッグシップ **Claude Opus 4.8（`claude-opus-4-8`）** がリリースされ、各プラットフォームでデフォルトモデルに昇格しました。Opus 4.7 からの移行・モデル選定に関わる留意点を整理します。

### 9.1. Opus 4.7 の廃止スケジュール

現時点（2026年5月末）で、**Opus 4.7（`claude-opus-4-7`）の廃止（Deprecated）は告知されていません**。ステータスは Active のままで、リタイア予定日も「2027-04-16 以降」と従来どおりです。Opus 4.8 は 4.7 の置き換えを推奨されますが、**4.7 が即座に使えなくなるわけではありません**。今後の公式廃止告知に注意してください。

### 9.2. 価格と Fast mode

標準価格は **Opus 4.7 据え置きの入力 $5 / 出力 $25 per MTok** です。一方、Fast mode は **入力 $10 / 出力 $50 per MTok**（標準の2倍単価・約2.5倍速）で、**従来モデルの Fast mode より約3倍安く**なりました（※「3倍安」は従来モデル比であり、Opus 4.7 比と断定された数値ではありません。金額は報道ベースのため公式料金ページで最終確認を推奨）。

| モデル | 標準（in/out） | Fast mode（in/out） |
|:---|:---|:---|
| Opus 4.7 | $5 / $25 | $30 / $150 ※報道ベース |
| **Opus 4.8** | $5 / $25（据え置き） | **$10 / $50 ※報道ベース** |

### 9.3. Claude Code 側の廃止された環境変数

Claude Code では、Opus 4.8 への移行に伴い **`CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE` 環境変数が廃止**されました。この変数を設定しているスクリプト・CI 設定がある場合は削除してください（残しても無視されますが、設定の混乱を避けるため除去推奨）。

### 9.4. API 移行時の最大の注意点

Opus 4.8 では **手動の extended thinking（`budget_tokens` 指定）が非対応**で、指定すると **400 エラー**になります。`budget_tokens` を使っている箇所は、本記事「§5 extended thinking の変更点」のとおり **effort レベル（`low`/`medium`/`high`/`xhigh`/`max`、既定 `high`）** へ書き換えてください。詳細は [Claude Opus 4.8 完全ガイド](/mdTechKnowledge/blog/claude-opus-4-8-guide/) を参照。

### 9.5. 移行チェックリスト（Opus 4.7 → 4.8）

```
[ ] モデルID claude-opus-4-7 → claude-opus-4-8 の置換箇所を grep で特定
[ ] budget_tokens 指定の残存を確認し effort へ書き換え（残すと 400 エラー）
[ ] CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE の設定を削除
[ ] コーディング/エージェント用途は /effort xhigh 開始 + max_tokens を大きく
[ ] A/B で出力品質・コスト・レイテンシを実測してから本番切替
```

---

## 10. 【2026-06-06追記】同日（6/15）に発生する**予定だった** Agent SDK / `claude -p` の課金分離（※施行当日に一時停止）

> ⚠️ **【2026-06-27 訂正】この課金分離は施行当日（2026-06-15）に一時停止されました。** Anthropic 公式は「変更を一時停止する。当面、何も変わらない。Agent SDK・`claude -p`・サードパーティアプリの利用は引き続きサブスクリプションの利用上限から消費される」と表明しています（[公式サポート](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)）。したがって本節の「施行済み」記述は当面は適用されていません（恒久撤回ではなく一時停止で、将来再導入の可能性あり）。経緯の記録として残します。

モデル廃止（6/15）と**同じ日**に施行予定だった、サブスクリプション利用のもう一つの大きな変更です。**Agent SDK・`claude -p`（headless）などの「自動実行（エージェント）系」利用を、サブスクリプションの共有枠から切り離し、独立した「Agent SDK クレジットプール」（API 従量レート課金）へ移行**する内容でした（※上記のとおり一時停止中）。

### 何が変わるか

| 区分 | 対象 |
|:---|:---|
| **独立クレジットプールへ移行**（API レート課金） | Claude **Agent SDK**（Python / TypeScript）、**`claude -p`**（非対話 CLI）、**Claude Code GitHub Actions**、サブスクリプション認証で動く**サードパーティ製エージェント**（ACP 経由など） |
| **従来どおりサブスクリプションのまま** | 端末／IDE での**対話型 Claude Code**、**Claude.ai チャット**（Web・デスクトップ・モバイル）、**Claude Cowork** |

### プラン別の月額 Agent SDK クレジット

| プラン | 月額クレジット |
|:---|:---|
| Pro | **$20** |
| Max 5x | **$100** |
| Max 20x | **$200** |

- **発効日**: 2026-06-15（PT 基準）
- **ロールオーバーなし**: 未使用クレジットは翌請求サイクルへ繰り越されない（"Unused credits don't roll over to the next billing cycle."）
- **超過分**: 月額クレジットを超えた利用は標準 API レートで課金。残高（設定済みの usage クレジット）が尽きるとジョブは停止する

> **影響を受けやすい運用**: CI/CD に組み込んだ `claude -p`、GitHub Actions による自動レビュー、Agent SDK で常時稼働させているバッチ・エージェントは、6/15 以降クレジットを消費します。**対話的に使う Claude Code（端末・IDE）やチャット・Cowork は対象外**なので、まずは「自動実行している処理がどれだけあるか」の棚卸しを推奨します。
>
> 注: 移行に「一回限りのオプトインが必要」とする解説もありますが、一次・二次ソース間で記述に差があります。自動適用される可能性が高いため、**6/15 を待たずに公式案内で自組織の扱いを確認**してください。

詳細な意思決定（自動実行の維持／対話運用への切替／API 直契約への移行）は、本記事とは別に専用ガイド記事での整理を予定しています。

---

## 11. 【2026-07-24追記・削除実施】Opus 4.7 fast mode を削除 — Opus 4.8 へ移行

「モデルの廃止」とは別に、**モデルの特定モード（fast mode）の廃止**も発生しています。2026年6月25日（PT）に非推奨化が予告されていた **Claude Opus 4.7 の fast mode（`speed: "fast"`）が、2026年7月24日に削除されました**。`claude-opus-4-7` に `speed: "fast"` を指定したリクエストは**エラーを返します**（Opus 4.7 自体は **standard 速度では引き続き利用可能**）。

移行は容易で、**モデルIDを `claude-opus-4-7` から `claude-opus-4-8` に変更するだけ**です。`speed: "fast"` とベータヘッダー `fast-mode-2026-02-01` はそのまま使えます。fast mode 料金も Opus 4.8 の方が安く、移行にメリットがあります。

| モデル | fast mode 料金（入力 / 出力, per MTok） | 状態 |
|---|---|---|
| **Opus 4.8** | $10 / $50 | 推奨（移行先） |
| Opus 4.7 | $30 / $150 | **2026-07-24 削除済み**（`speed:"fast"` は**エラー**） |
| Opus 4.6 | $30 / $150 | 2026-06-29 削除（以降は**standard 速度へフォールバック**＝エラーにはならない） |

> **挙動の違いに注意**: Opus 4.7 fast mode は削除後**エラー**、Opus 4.6 fast mode は削除後**standard 速度へフォールバック**します。4.7 を使っていた場合は速やかに Opus 4.8 へ移行してください。
>
> **【2026-06-29】GitHub Copilot でも Opus 4.8 fast mode が Preview 開始**（[GitHub Changelog](https://github.blog/changelog/2026-06-29-claude-opus-4-8-fast-mode-is-now-in-preview-for-github-copilot/)）。Copilot 経由で 4.7 fast 相当を使っていた場合の受け皿も 4.8 に揃いつつあります。

出典: [Fast mode — Claude Platform Docs](https://platform.claude.com/docs/en/build-with-claude/fast-mode) ／ [Release notes](https://platform.claude.com/docs/en/release-notes/overview)

---

## 12. 【2026-10-11追記】Claude Haiku 4.5 → Haiku 5.5 移行時の破壊的変更

2026-10-07（PT）に **Claude Haiku 5.5**（`claude-haiku-5-5`）がリリースされました。これは廃止ではなく新モデルの追加ですが、公式リリースノートが「**Haiku 4.5 向けに書いたコードは Haiku 5.5 で壊れうる**」と警告しているため、モデルIDを差し替える前に次の変更を確認してください。

**400 エラーになるもの**（公式リリースノートの記載）

- 手動の extended thinking（`budget_tokens`）
- サンプリングパラメーター `temperature` / `top_p` / `top_k`
- assistant メッセージの prefill
- `computer_20250124` ツール。Claude API と Google Cloud では `computer_toolset_20260801`、Amazon Bedrock では `computer_20251124` に切り替える
- `system`・`tools`・過去のターンを変更した後に、thinking ブロックを送り返すリクエスト

**挙動が変わるもの**

- **Adaptive thinking が既定で ON**。レスポンスが `thinking` ブロックから始まることがあり、そのテキストは `thinking.display` を `"summarized"` にしない限り省略される
- 同じ文章が **より多いトークン数**に数えられる（新トークナイザー）。公式リリースノートは「より多いトークンに数えられる」とのみ記しています（Haiku 5.5 ガイド記事では約30%増としています）。入力の見積もりやコンテキスト上限の余裕を見直す
- **Amazon Bedrock では Haiku 5.5 の structured outputs が使えない**

本章の元になった Issue には「5件」と書かれていましたが、公式の記載には上記のとおり thinking ブロック再送の 400 と Bedrock の制約も含まれます。件数は第三者の解説記事によって数え方が揺れるため、公式の列挙を基準にしてください。

移行の流れは、第5章の `budget_tokens` → adaptive thinking + `effort` の方針と同じです。`temperature` などのサンプリング指定と prefill を使っているコードを先に洗い出し、検索には第6章のリポジトリ全体検索の考え方が使えます。Haiku 5.5 の価格（$0.10/$0.50、100Kトークン超は $0.50/$2.50）と性能は別記事 [Claude Sonnet 5.5 / Haiku 5.5 ガイド](/mdTechKnowledge/blog/claude-sonnet-5-5-haiku-5-5-guide/) を参照してください。

> **Haiku 4.5 の扱い**: 本章の時点で Haiku 4.5 の廃止は公式に告知されていません。第7章で「軽い分類は Haiku 4.5 に寄せる」と書いた方針も、現在は Haiku 5.5 への移行が選択肢になります。

出典: [Claude Platform リリースノート（2026-10-07）](https://platform.claude.com/docs/en/release-notes/overview)

---

## 13. 【2026-10-31追記】API version 2026-10-21 への移行 — 破壊的変更の要点

2026-10-21 に、2023-06-01 以来の新しい API バージョン `2026-10-21` が公開されました（[リリースノート](https://platform.claude.com/docs/en/release-notes/overview)）。モデルの廃止ではありませんが、**旧版向けのコードが 400 エラーになる変更を含む**ため、移行ガイドの要点をここにまとめます。詳細な一覧は [Claude Messages API 新機能ガイド](/mdTechKnowledge/blog/anthropic-messages-api-new-features-2026/) の第27章にあります。

**切り替え方**

- SDK を使う場合: 各言語の新しいメジャーバージョンに上げると `2026-10-21` を送ります（Python 2.0.0／TypeScript 1.0.0／C# 13.0.0／Go 2.0.0／Java 3.0.0／PHP 1.0.0／Ruby 2.0.0／`ant` CLI 2.0.0）。
- SDK を使わない場合: `anthropic-version: 2026-10-21` ヘッダーを送ります。
- **Amazon Bedrock では `2026-10-21` は Claude 4.7 以降のモデルのみ**です。それ以前のモデルを呼んでいる場合は、今のバージョンのままにするか、先に 4.7 以降へ移します。

**API バージョンに依存する破壊的変更（`2026-10-21` で 400 エラー）**

- `temperature`・`top_p`・`top_k` を送ると、既定値でも 400 エラー。Claude 4.7 以降のように既定値しか受け付けないモデルでは挙動は変わりませんが、Sonnet 4.6 のように他の値を受け付けるモデルで `temperature` を下げていた場合は、その効果が失われます。非既定値に依存するリクエストは、パラメータを外すか `2023-06-01` のままにします。
- `assistant` メッセージに `document` ブロックを直接置く、`user` メッセージの `text` ブロックに `citations` を付ける、のどちらも 400 エラー。
- Admin API と Claude Enterprise Analytics API の応答で、一部フィールドの旧名が消える（例: API キーの `workspace_id` → `scope`）。

**SDK・CLI の変更（API バージョンとは別）**

- API キーは `Authorization: Bearer` で送られる（従来は `X-Api-Key`）。ヘッダーを読み書きするプロキシ／ゲートウェイは要確認。
- クライアントが保持する認証情報は1つ。
- SDK・CLI のライセンスは **MIT から Apache 2.0** へ（新バージョン以降。旧バージョンは MIT のまま）。

第5・12章のとおり、サンプリング指定は Opus 4.8 や Haiku 5.5 でもすでに 400 になる項目です。モデル移行と合わせて、リポジトリ全体で `temperature` などの指定を洗い出しておくと、`2026-10-21` への移行も一度で済みます。

出典: [Migrating to API version 2026-10-21](https://platform.claude.com/docs/en/api/migration-2026-10-21)、[Claude Platform リリースノート（2026-10-21）](https://platform.claude.com/docs/en/release-notes/overview)

---

## 14. 【2026-11-01追記】Opus 4.8 の fast mode を非推奨化 — 2026-11-30 に削除、Opus 5.5 へ移行

§11 の Opus 4.7 に続き、**Claude Opus 4.8 の fast mode**（`speed: "fast"`）も廃止が始まりました。モデル自体（Opus 4.8 の standard 速度）の提供は変わりません。

| 項目 | 内容 |
|---|---|
| 非推奨化 | **2026-10-30**（Claude Platform リリースノート。Claude Code の CHANGELOG では v2.1.316） |
| 削除予定 | **2026-11-30** |
| 削除後の挙動 | `claude-opus-4-8` に `speed: "fast"` を付けたリクエストは**エラー**（Claude Code の CHANGELOG は「標準の Opus 4.8 にはフォールバックしない」と明記）。Opus 4.6 のようなフォールバックではなく、Opus 4.7 と同じエラー型 |
| 移行先 | **Claude Opus 5.5**（高速化を維持するには移行） |

**移行時に見る点**

- fast mode の単価は、Claude Code の公式ドキュメント（fast mode）では **Opus 5.5 が入力 $8 / 出力 $40**、Opus 5 と Opus 4.8 が **$10 / $50**（per MTok）です。Opus 5.5 は標準単価も下がっているため（$4 / $20）、移行すると fast mode も安くなります。
- Claude Code では、v2.1.280 以降で **fast mode の既定モデルが Opus 5.5** です。`/fast` を使うだけの利用者は、削除日の前に Claude Code を更新しておけば影響は小さくなります。
- API で `claude-opus-4-8` ＋ `speed: "fast"` を直接指定している実装は、モデル ID を `claude-opus-5-5` に変更します（移行ガイドは Opus 5.5 の migration guide の「Migrating from Claude Opus 4.8」）。Opus 5.5 特有の変更点は別途確認してください。
- fast mode は引き続き Claude API（Anthropic 直接）と、サブスクの usage credits が対象です。Amazon Bedrock・Google Cloud の Agent Platform・Microsoft Foundry・Claude Platform on AWS では使えません（Claude Code 公式ドキュメント）。

出典: [Claude Platform リリースノート（2026-10-30）](https://platform.claude.com/docs/en/release-notes/overview) ／ [Claude Code CHANGELOG（v2.1.316）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md) ／ [Speed up responses with fast mode（Claude Code）](https://code.claude.com/docs/en/fast-mode)

---

## 15. 【2026-11-28追記】Claude Opus 4.5 の廃止を通知 — リタイアは 2027-01-22、移行先は Opus 5.5

**2026-11-23（PT）**、Anthropic は **Claude Opus 4.5** の廃止を通知しました（公式の Model deprecations ページ・Claude Platform リリースノート）。

| 項目 | 内容 |
|---|---|
| 対象 | `claude-opus-4-5-20251101`（日付なしの `claude-opus-4-5` を含む） |
| 廃止通知日 | 2026-11-23 |
| **リタイア日（Claude API）** | **2027-01-22** |
| 推奨の移行先 | **`claude-opus-5-5`**（Claude Opus 5.5 の移行ガイドの「Migrating from Claude Opus 4.5 or earlier」を参照） |
| 通知期間 | 公式は、公開済みモデルのリタイアは**少なくとも60日前**に通知するとしています |

- **日付が適用される範囲**: 公式ページによると、このページの日付は Anthropic が運用するプラットフォーム（Claude API・Claude Platform on AWS・Claude Models on Google Cloud〔Anthropic managed〕・Microsoft Foundry）に当てはまります。**Amazon Bedrock と Google Cloud の Google managed は独自のスケジュール**で、状態や日付が異なることがあります。
- **リタイア後の挙動**: Claude API の Messages API は **404 `not_found_error`** を返します。
- **利用状況の洗い出し**: Console の Usage ページで **Export** すると、API キーとモデル別の CSV で、廃止予定のモデルを使っている箇所を確認できます。

### 直近の廃止予定（2026-11-28 時点、公式ステータステーブルより）

| API モデル名 | 状態 | 廃止通知日 | リタイア予定日 |
|:---|:---|:---|:---|
| `claude-sonnet-4-5-20250929` | Deprecated | 2026-09-30 | **2026-11-30**（移行先 `claude-sonnet-5-5`） |
| `claude-opus-4-8` の fast mode | 非推奨（2026-10-30） | — | **2026-11-30** に削除（第14章） |
| `claude-opus-4-5-20251101` | Deprecated | 2026-11-23 | **2027-01-22**（移行先 `claude-opus-5-5`） |
| `claude-haiku-4-5-20251001` | Active | — | 2026-10-15 より前にはならない（暫定。廃止通知はテーブル上まだない） |

> **Sonnet 4.5 のリタイアは 2026-11-30 です**（本稿の冒頭の注意書きと同じ）。Opus 4.5 は Sonnet 4.5 より約2か月後です。**Fable 5.2・Mythos 5.2 は 2027-11-09 より前にはリタイアしません**（暫定）。

出典: [Model deprecations（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/about-claude/model-deprecations)（2026-11-28 確認）／ [Claude Platform リリースノート](https://platform.claude.com/docs/en/release-notes/overview)（2026-11-23）

---

## 16. 【2026-12-03追記】2026-11-30 に実施 — Sonnet 4.5 がリタイア、Opus 4.8 の fast mode を削除

§14 と冒頭の注意書きで予告していた 2 件が、**2026-11-30（PT）に実施されました**（Claude Platform リリースノートの 2026-11-30 の項目、および Model deprecations ページで確認）。

| 項目 | 実施内容 | 対応 |
|---|---|---|
| **Claude Sonnet 4.5**（`claude-sonnet-4-5-20250929`、日付なしの `claude-sonnet-4-5` を含む） | **Claude API でリタイア**。公式は「このモデルへの Claude API のすべてのリクエストはエラーを返す」と説明 | **`claude-sonnet-5-5`** へ移行（公式の移行ガイド「Migrating from Claude Sonnet 4.5 or earlier」）。Model deprecations の状態表も **Retired** に変わった |
| **Claude Opus 4.8 の fast mode** | `claude-opus-4-8` に `speed: "fast"` を付けたリクエストは**エラー**になった。Opus 4.8 自体は引き続き使える（状態表は Active） | Opus 4.8 を使い続けるなら**リクエストから `speed` を外す**。fast mode を続けるなら **`claude-opus-5-5` に移行して `speed: "fast"` を維持** |

- **Claude Managed Agents を使っている場合**: `speed: "fast"` を指定した Opus 4.8 のエージェントは、それぞれ更新が必要です（更新すると新しいエージェントのバージョンができる、と公式は説明しています）。fast mode のリクエストが Opus 4.8 にフォールバックする構成なら、そのモデルのフォールバックの項目も確認します。
- **日付が適用される範囲**: Sonnet 4.5 のリタイアは、Anthropic が運用するプラットフォーム（Claude API など）に当てはまります。Model deprecations ページの注記では、**Amazon Bedrock（`bedrock-runtime`）では Sonnet 4.5 は引き続き「Deprecated」のモデルとして使える**とされています。Bedrock・Google Cloud の Google managed は独自の日程なので、自分の経路の状態を確認してください。
- **リタイア後の挙動**: Claude API の Messages API は **404 `not_found_error`** を返します（§15 の説明と同じ）。

### 直近の廃止予定（2026-12-03 時点、公式ステータステーブルより）

| API モデル名 | 状態 | 廃止通知日 | リタイア（予定）日 |
|:---|:---|:---|:---|
| `claude-sonnet-4-5-20250929` | **Retired** | 2026-09-30 | **2026-11-30（実施済み）** |
| `claude-opus-4-8` の fast mode | **削除済み** | 2026-10-30 | **2026-11-30（実施済み）** |
| `claude-opus-4-5-20251101` | Deprecated | 2026-11-23 | **2027-01-22**（移行先 `claude-opus-5-5`） |
| `claude-haiku-4-5-20251001` | Active | — | 2026-10-15 より前にはならない（暫定。廃止通知はテーブル上まだない） |
| `claude-opus-4-6` | Active | — | 2027-02-05 より前にはならない（暫定） |
| `claude-sonnet-4-6` | Active | — | 2027-02-17 より前にはならない（暫定） |

> 直近で期限が決まっているのは **Opus 4.5 の 2027-01-22** だけです。表の「Active」の行の日付は、**この日より前には廃止しない**という暫定の下限で、廃止の予告ではありません。

出典: [Claude Platform リリースノート（2026-11-30）](https://platform.claude.com/docs/en/release-notes/overview) ／ [Model deprecations（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/about-claude/model-deprecations)（2026-12-03 確認）

---


## まとめ

- **2026-04-30**: `context-1m-2025-08-07` ベータヘッダーが廃止 → **ヘッダー削除＋Sonnet 4.6（900k標準）への移行**
- **2026-06-15**（PT基準の日付・公式は時刻指定なし）: Sonnet 4 / Opus 4 が**リタイア済み**（旧モデルID指定はリクエスト失敗化） → 公式推奨は **Sonnet 4 → `claude-sonnet-4-6` ／ Opus 4 → `claude-opus-4-8`**（段階移行なら Opus 4.7 経由も可）。**未移行なら移行完了の確認を**
- 経路別影響: API直叩き・SDK・Bedrock・Vertex・Foundryで微妙に対応箇所が異なる
- extended thinking は **`budget_tokens` → `effort`** が新方式。`xhigh` がコーディング推奨スタート
- 価格面は1Mプレミアム廃止により**実質コスト減**になるケースが多い
- 移行戦略はフィーチャーフラグ・A/B・フェイルオーバーを組み合わせる
- **6/15のリタイアは完了済み**で旧モデル戻しは不可。未移行ならフォールバックを挟んで即時に移行を完了させること
- **6/15予定だった課金分離は施行当日に一時停止**: Agent SDK・`claude -p`・GitHub Actions など自動実行系を独立クレジットプール（Pro $20／Max 5x $100／Max 20x $200）へ分離する予定だったが、**2026-06-15 に一時停止**され当面はサブスク枠のまま（恒久撤回ではない・将来再導入の可能性あり。§10）
- **Opus 4.7 fast mode は 2026-07-24 削除**: `speed:"fast"` を使う場合は **Opus 4.8 へ移行**（モデルID差し替えのみ・fast 料金も安い）。削除後 4.7 はエラー化（§11）
- **API version `2026-10-21` は 2026-10-21 に公開**: `temperature`/`top_p`/`top_k` が 400、SDK は Bearer 認証・Apache 2.0 へ（§13）
- **Opus 4.8 fast mode は 2026-10-30 に非推奨化、2026-11-30 削除**: `speed:"fast"` は削除後エラー。**Opus 5.5 へ移行**（§14）
- **2026-11-30 に Sonnet 4.5 がリタイア、Opus 4.8 の fast mode が削除された**: 旧 ID・`speed: "fast"` は Claude API でエラー。Sonnet 5.5 / Opus 5.5 へ移行（§16）。次の期限は Opus 4.5 の 2027-01-22

廃止スケジュールは「ただの作業」ではなく、**モデル選定全体を見直す好機**でもあります。Sonnet/Opusを単純に1段上のバージョンへ置き換えるだけでなく、Haiku 4.5への部分シフトや`effort`レベル設計を再検討することで、コスト・品質・速度のバランスをより最適化できます。

---

## 参考資料

- [Model deprecations — Claude Platform Docs](https://platform.claude.com/docs/en/about-claude/model-deprecations)
- [Anthropic 1M context beta retirement (April 30, 2026) — Pasquale Pillitteri](https://pasqualepillitteri.it/en/news/1451/anthropic-1m-context-beta-retirement-april-30-2026)
- [Claude Sonnet 4 / Opus 4 Deprecation Migration Guide — MindStudio](https://www.mindstudio.ai/blog/claude-sonnet-4-opus-4-deprecation-migration-guide)
- [Anthropic ends subscription subsidy for agents (June 15) — TechTimes](https://www.techtimes.com/articles/317625/20260602/anthropic-ends-subscription-subsidy-agents-june-15-credit-pool-replaces-flat-rate-access.htm)
- [Anthropic splits billing: Agent SDK credit pools — The New Stack](https://thenewstack.io/anthropic-agent-sdk-credits/)
- [Claude Code pricing after June 15 — decision table（FindSkill）](https://findskill.ai/blog/claude-code-pricing-after-june-15-decision-table/)
