---
title: "Anthropic Enterprise Analytics API 完全ガイド — 組織別利用データの照会と活用"
date: 2026-05-02
updatedDate: 2026-11-28
category: "Claude技術解説"
tags: ["Anthropic", "Claude API", "Admin API", "Analytics", "エンタープライズ", "FinOps", "Slack連携", "Workload Identity Federation", "OIDC", "Spend Limits API", "RBAC", "ユーザー管理"]
excerpt: "2026年4月、Anthropic は Claude / Claude Code Remote / Claude Cowork の組織別利用データをプログラム照会できる Enterprise Analytics API を拡張した。Rate Limits API との位置付けの違い、エンドポイント構造、認証、レスポンス、Python/curl 実装例、Slackボット連携、運用ユースケース、制限事項までをまとめて解説する。さらに2026年6月の Workload Identity Federation（WIF＝OIDCトークンによるAPIキー不要認証）対応と、Admin API に追加された issuers / service accounts / federation rules エンドポイントも解説する。 さらに 2026-07-14 Beta のユーザー管理API（組織ロール5種・APIで割当可能なのは user/managed のみ・シート消費・SSO/SCIM併用時の制約）と、Enterprise 専用の Spend Limits API（上限の階層解決・ユーザー単位上書き・増額申請の承認/却下・金額は最小単位の文字列）、2026年8月のAdmin API GA化（8/19ユーザー管理ベータヘッダー不要化、8/26 `client.beta.organization`として全主要SDKから利用可能に）、2026-09-01の`anthropic-version`ヘッダーがAdmin API・Enterprise Analytics API・Compliance APIでも必須化された変更、2026-09-10のSmart Reports（Enterprise beta、利用実態の定性分析）、2026-09-24のClaude for Microsoft 365ローカルセッションのGA化・Compliance API Activity Feedがファイル名/タイトルを返さなくなった破壊的変更も収録。 2026-11-19更新: Compliance API のセキュリティポスチャ（11/05 ベータ）を追記。 2026-11-28更新: 11/20 のチャットセッションの数え方の変更と、11/23〜24 の過少計上の修正（適用日つき）を追記。"
draft: false
---

## はじめに — Enterprise Analytics API とは

2026年4月、Anthropic はエンタープライズ顧客向けに **Enterprise Analytics API** を拡張しました。これは Claude（チャット）、Claude Code Remote、Claude Cowork といった主要プロダクトの**組織別の利用データを構造化されたまま取り出せる Admin API** です。

これまで、エンタープライズ顧客が組織内の使用状況を把握する手段は次のいずれかに限られていました。

- Claude Console の「Analytics」ダッシュボードを目視で確認する
- Stripe や請求書 PDF から事後的に集計する
- 各メンバーに自己申告してもらう

いずれも、**FinOps 的な可視化・自動化には不向き**でした。Enterprise Analytics API はこの空白を埋め、組織のコスト管理・採用分析・自動アラートの基盤として位置付けられています。

報道によれば、2026年4月時点で次のような変化が起きています。

- Claude Code のアクティブユーザー数が直近で 300% 増加
- Claude 4 系モデルの登場以来、ランレートは 5.5 倍に拡大
- Claude Cowork の利用統計が Analytics API のフィールドに追加され、コラボレーション系プロダクトも同じ APIで観測できるようになった

本記事では、Enterprise Analytics API の構造と使い方を、姉妹 API である Rate Limits API との違いを意識しながら解説します。なお、API のフィールド名やパスの表記は、解説のために一般的に想定される形を例示しています。実装時は最新の Anthropic ドキュメントを必ず参照してください。

## Rate Limits API との位置付けの違い

Anthropic の Admin API には、運用観点で性格の異なる複数のサブセットがあります。Enterprise Analytics API と Rate Limits API は別エンドポイントでありながら、よく一緒に使われるため、両者の役割をまず整理しておきます。

| 観点 | Rate Limits API | Enterprise Analytics API |
| --- | --- | --- |
| 用途 | 設定済みのレート制限値を取得 | 実際の利用実績を取得 |
| データの性質 | 静的（管理画面で変更しない限り変わらない） | 動的（時系列で変動） |
| 主なフィールド | requests_per_minute / tokens_per_minute | tokens_consumed / spend / accept_rate / sessions |
| 適切な集計単位 | 組織 / ワークスペース | 組織 / ワークスペース / ユーザー / モデル / 期間 |
| 主な利用者 | プラットフォームエンジニア・ゲートウェイ管理者 | FinOps、エンジニアリング・マネージャ、人事・採用分析 |
| 想定呼び出し頻度 | 日次 〜 週次 | 数分 〜 数時間ごと |

シンプルに言えば、**Rate Limits API は「上限値」を、Enterprise Analytics API は「実績値」を返す API**です。両者を組み合わせると、「現在の利用が制限の何 % に達しているか」をリアルタイムに可視化できます。

## エンドポイント構造

Enterprise Analytics API は複数のリソースに分かれて提供されます。代表的なエンドポイントは次の通りです。

| エンドポイント | 用途 |
| --- | --- |
| `GET /v1/organizations/usage` | 組織レベルの利用サマリー |
| `GET /v1/organizations/workspaces/{workspace_id}/usage` | ワークスペース固有の利用データ |
| `GET /v1/organizations/users/{user_id}/usage` | ユーザー単位の利用データ |
| `GET /v1/organizations/cowork/usage` | Claude Cowork の利用統計 |
| `GET /v1/organizations/code/usage` | Claude Code Remote の利用統計（lines accepted, suggestion accept rate など） |

各エンドポイントは概ね次のクエリパラメータを受け付けます。

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| `start_date` | string (ISO 8601) | 集計開始日 |
| `end_date` | string (ISO 8601) | 集計終了日 |
| `granularity` | string | `day` / `hour` / `month` などの集計粒度 |
| `model` | string | 特定モデルだけにフィルタ |
| `group_by` | string | `user` / `workspace` / `model` などの集計軸 |
| `page` | string | ページネーショントークン |

エンドポイント階層を図で示すと次のようになります。

```
/v1/organizations
  ├── /usage                    # 組織全体の利用
  ├── /workspaces/{id}/usage    # ワークスペース別
  ├── /users/{id}/usage         # ユーザー別
  ├── /cowork/usage             # Cowork 個別
  ├── /code/usage               # Claude Code Remote 個別
  └── /rate_limits              # Rate Limits API（参考: 静的設定値）
```

このように、Analytics API は **「全体 → 軸別 → 個別プロダクト」** の3層構造で設計されており、必要な粒度だけを取り出す形になっています。

## 認証 — Admin API キーと anthropic-version

Enterprise Analytics API も、Rate Limits API と同様に **Admin API キー** を使用します。標準の API キー（`sk-ant-api...`）では呼び出せません。

### Admin API キーの取得

1. [Claude Console](https://platform.claude.com) にログインする
2. **admin ロール**を持つメンバーであることを確認する
3. **Settings → Admin Keys** から Admin API キーを発行する
4. 環境変数として安全に保管する（例: `ANTHROPIC_ADMIN_KEY`）

### 必要なヘッダー

すべてのリクエストに次の2つのヘッダーが必要です。

```http
x-api-key: sk-ant-admin-...
anthropic-version: 2023-06-01
```

`anthropic-version` は Messages API・Rate Limits API と共通の API バージョンヘッダーで、`2023-06-01` を指定します。

### 権限スコープ

Admin API キーは組織オーナーまたは Admin ロールが発行する必要があります。Read-only Admin キーで十分なケースが多いため、原則として読み取り専用キーを使い、書き込み権限のあるキーをエージェントや CI に渡さないようにしてください。

## レスポンスフィールド

代表的なエンドポイント `GET /v1/organizations/usage` のレスポンス例を示します。

```json
{
  "object": "list",
  "data": [
    {
      "object": "usage_record",
      "date": "2026-04-25",
      "model_group": "claude-opus-4-7",
      "input_tokens": 12_345_678,
      "output_tokens": 4_567_890,
      "cache_read_tokens": 2_345_000,
      "cache_creation_tokens": 678_900,
      "spend_usd": 412.78,
      "active_users": 128,
      "sessions": 543
    },
    {
      "object": "usage_record",
      "date": "2026-04-25",
      "model_group": "claude-sonnet-4-7",
      "input_tokens": 23_456_789,
      "output_tokens": 9_876_543,
      "cache_read_tokens": 5_000_000,
      "cache_creation_tokens": 1_234_500,
      "spend_usd": 178.55,
      "active_users": 256,
      "sessions": 1_142
    }
  ],
  "has_more": false
}
```

主要フィールドの意味は次のとおりです。

| フィールド | 説明 |
| --- | --- |
| `date` | 集計日（granularity に応じて日付・時刻） |
| `model_group` | 集計対象のモデルグループ |
| `input_tokens` | 入力トークン総量 |
| `output_tokens` | 出力トークン総量 |
| `cache_read_tokens` | プロンプトキャッシュからの読み出し量 |
| `cache_creation_tokens` | プロンプトキャッシュ生成量 |
| `spend_usd` | 当該集計単位での米ドル換算支出 |
| `active_users` | アクティブユーザー数 |
| `sessions` | セッション数（Claude Code Remote の場合は実行回数） |

Claude Code Remote 専用エンドポイントでは、これに加えて次のフィールドが返ります。

| フィールド | 説明 |
| --- | --- |
| `lines_accepted` | 受け入れられたコード行数 |
| `lines_suggested` | 提案された総行数 |
| `accept_rate` | 受け入れ率 (0.0–1.0) |
| `avg_daily_spend_per_user` | ユーザーごとの平均日次支出 |

Claude Cowork のエンドポイントでは次のような協業系メトリクスが追加されます。

| フィールド | 説明 |
| --- | --- |
| `cowork_sessions` | Cowork セッション数 |
| `participants_avg` | 1セッションあたり平均参加者数 |
| `messages_total` | セッション内総メッセージ数 |

## ユースケース実装例

ここからは、実際にどのように呼び出すかを Python と curl で示します。

### curl による単発呼び出し

```bash
curl -G https://api.anthropic.com/v1/organizations/usage \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
  -H "anthropic-version: 2023-06-01" \
  --data-urlencode "start_date=2026-04-01" \
  --data-urlencode "end_date=2026-04-30" \
  --data-urlencode "granularity=day" \
  --data-urlencode "group_by=model"
```

### Python (httpx + pandas) で日次レポートを生成

```python
import os
import httpx
import pandas as pd

ADMIN_KEY = os.environ["ANTHROPIC_ADMIN_KEY"]
BASE_URL = "https://api.anthropic.com/v1/organizations/usage"

def fetch_usage(start: str, end: str, granularity: str = "day") -> pd.DataFrame:
    headers = {
        "x-api-key": ADMIN_KEY,
        "anthropic-version": "2023-06-01",
    }
    params = {
        "start_date": start,
        "end_date": end,
        "granularity": granularity,
        "group_by": "model",
    }
    records = []
    page = None
    while True:
        if page:
            params["page"] = page
        r = httpx.get(BASE_URL, headers=headers, params=params, timeout=30.0)
        r.raise_for_status()
        body = r.json()
        records.extend(body["data"])
        if not body.get("has_more"):
            break
        page = body.get("next_page")
    return pd.DataFrame(records)

if __name__ == "__main__":
    df = fetch_usage("2026-04-01", "2026-04-30")
    summary = (
        df.groupby("model_group")[["input_tokens", "output_tokens", "spend_usd"]]
        .sum()
        .sort_values("spend_usd", ascending=False)
    )
    print(summary.to_string())
```

このスクリプトは、月初から月末までの利用実績をモデルグループ単位で集計し、支出の多い順に並べます。Cron や GitHub Actions で日次実行し、社内 BI に流すのが定番の活用パターンです。

### ユーザー単位の支出ランキング

```python
def top_users(start: str, end: str, top_n: int = 10) -> pd.DataFrame:
    headers = {
        "x-api-key": ADMIN_KEY,
        "anthropic-version": "2023-06-01",
    }
    url = "https://api.anthropic.com/v1/organizations/usage"
    params = {
        "start_date": start,
        "end_date": end,
        "granularity": "day",
        "group_by": "user",
    }
    r = httpx.get(url, headers=headers, params=params, timeout=30.0)
    r.raise_for_status()
    df = pd.DataFrame(r.json()["data"])
    return (
        df.groupby("user_id")["spend_usd"]
        .sum()
        .sort_values(ascending=False)
        .head(top_n)
    )
```

Top-N の取得を毎週レポートとして出すと、突出した利用パターンや**暴走したエージェント**を早期に発見できます。

## Slackボット連携サンプル

Enterprise Analytics API で取得したデータを Slack に流すと、エンジニア組織の認知に乗りやすくなります。簡易的な Slack ボットの例を示します。

```python
import os
import datetime as dt
import httpx
from slack_sdk import WebClient

ADMIN_KEY = os.environ["ANTHROPIC_ADMIN_KEY"]
SLACK_TOKEN = os.environ["SLACK_BOT_TOKEN"]
SLACK_CHANNEL = "#claude-cost-watch"

def daily_summary() -> str:
    yesterday = (dt.date.today() - dt.timedelta(days=1)).isoformat()
    headers = {
        "x-api-key": ADMIN_KEY,
        "anthropic-version": "2023-06-01",
    }
    params = {
        "start_date": yesterday,
        "end_date": yesterday,
        "granularity": "day",
        "group_by": "model",
    }
    r = httpx.get(
        "https://api.anthropic.com/v1/organizations/usage",
        headers=headers,
        params=params,
        timeout=30.0,
    )
    r.raise_for_status()
    rows = r.json()["data"]
    total = sum(row["spend_usd"] for row in rows)
    lines = [f"Claude 利用サマリー ({yesterday})", "----------------------------------"]
    for row in sorted(rows, key=lambda x: -x["spend_usd"]):
        lines.append(
            f"  {row['model_group']:<22} ${row['spend_usd']:>8.2f}  "
            f"input={row['input_tokens']:>12,d}  output={row['output_tokens']:>12,d}"
        )
    lines.append("----------------------------------")
    lines.append(f"  合計支出: ${total:.2f}")
    return "\n".join(lines)

def post_to_slack():
    client = WebClient(token=SLACK_TOKEN)
    text = daily_summary()
    client.chat_postMessage(channel=SLACK_CHANNEL, text=f"```\n{text}\n```")

if __name__ == "__main__":
    post_to_slack()
```

Cron で毎朝定刻に走らせれば、前日の Claude 関連支出が Slack に届きます。閾値超過時のみメンションを飛ばすロジックを足せば、簡易な FinOps アラートとしても機能します。

## 既存 Rate Limits API との比較表

実際の運用では、Rate Limits API と Enterprise Analytics API を**組み合わせて使う**のが効果的です。両者の役割を改めて整理します。

| 項目 | Rate Limits API | Enterprise Analytics API |
| --- | --- | --- |
| 取得対象 | 設定値（上限） | 実績値（消費） |
| データ更新 | 設定変更時のみ | 継続的に更新 |
| 推奨呼び出し頻度 | 日次〜週次 | 数分〜数時間ごと |
| 主なフィールド | requests_per_minute / tokens_per_minute | tokens_consumed / spend / accept_rate |
| 主な用途 | スロットラー値同期、ガードレール設定 | コスト管理、採用分析、社内アラート |
| ペアでの活用 | 上限値を取得 | 実績を取得し、上限に対する充足率を算出 |

組み合わせ例として、次のような「使用率」モニタリングが定番です。

```
使用率 = (Analytics API の実績 tokens_per_minute) / (Rate Limits API の上限 tokens_per_minute)
```

これを 80% / 90% / 95% などの閾値で監視し、Slack や PagerDuty に通知すれば、**429 エラーが出る前に異常を検知**できます。

## 運用ユースケース

Enterprise Analytics API の活用パターンは、概ね以下の4類型に整理できます。

### 1. コスト管理（FinOps）

- 組織・ワークスペース・ユーザー単位の月次支出を BI 基盤に取り込む
- モデル別（Opus / Sonnet / Haiku）の支出比率を可視化し、モデル選択を最適化
- プロンプトキャッシュの利用率を監視し、キャッシュ設計を改善

### 2. 採用・人事分析

- 部門ごとの「アクティブユーザー数」「セッション数」を追跡し、AI 活用度を比較
- Claude Code Remote の `accept_rate`（受け入れ率）をエンジニア生産性指標として扱う
- 採用したエンジニアのオンボーディング進捗を、利用パターンの変化から推定

### 3. 異常検知

- 平均から大きく外れたユーザー支出を早期に検出
- 暴走したエージェント（短時間で大量のセッションを生成）の検知
- 不自然な深夜帯の利用増加（漏洩・誤操作の兆候）を監視

### 4. プロダクト運営

- Claude Cowork のセッション数・参加者数の推移から、コラボレーション系機能の浸透度を測る
- ワークスペース新設後 30 日の利用立ち上がりを追跡し、ロールアウト戦略に活用
- 経営報告用ダッシュボードに「AI 利用 KPI」として組み込む

## 制限事項と注意点

Enterprise Analytics API を本番運用で使う際の注意点を整理します。

- **エンタープライズ顧客限定**: API 自体が Claude Enterprise 契約を前提としており、個人 / Pro / Team プランでは利用できない
- **遅延がある**: ほぼリアルタイムだが、当日の最新数分のデータは確定していない場合がある
- **時系列の粒度に上限**: 細かい粒度（1分単位など）では取得期間が制限されることがある
- **Admin API キーの厳格な管理が必要**: 漏洩した場合、組織内の利用情報がすべて閲覧可能になる
- **個人特定可能な情報の扱い**: ユーザー単位データは社内規程・各国法令（GDPR等）に従って慎重に扱う必要がある
- **集計値とコンソールの差異**: ダッシュボードと完全一致しない場合は、タイムゾーンや課金確定タイミングの違いを確認する

特に Admin API キーは、**組織全体の利用状況を読み取れる強力な資格情報**です。CI/CD 環境では、Read-only Admin キーを使い、Secrets Manager で管理し、定期的にローテーションする運用を推奨します。

## 【2026-06追記】Compliance API と per-user attribution の拡張

2026年6月、Anthropic は可観測性・監査・ガバナンス系の機能を拡張しました。Analytics API（**集計済み**の使用量・コスト）に加え、**イベント単位の生レコード**を扱う **Compliance API** が新設され、ユーザー単位の取得指標も大きく増えています。

### Compliance API（新規）

**集計値を返す Analytics API とは別系統**で、セキュリティ・法務・コンプライアンスチーム向けに **per-event（イベント単位）の生データ**を返します（公式: [Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-api)）。

| 項目 | 内容 |
|:---|:---|
| エンドポイント | `https://api.anthropic.com/v1/compliance/*`（例: Activity Feed は `GET /v1/compliance/activities`） |
| 取得できるもの | **Activity Feed**（actor の email / user_id / IP / user_agent、`claude_chat_created` 等のイベント）、**ディレクトリ**（organizations / users / roles / groups）、**claude.ai コンテンツ本体**（chats / files / projects / attachments の取得・**オンデマンド削除**） |
| 対象プラン | **Enterprise はフルAPIにアクセス可（要申請）**。Console 組織は **Activity Feed のみ** |
| 認証 | Compliance Access Key（claude.ai 発行・全エンドポイント）/ Admin API key（Console 発行・Activity Feed のみ）。`read:compliance_activities` 等のスコープ |
| 用途 | 監査・SIEM 連携・コンテンツの取得/削除（GDPR 等の削除要求対応含む） |

> **Analytics API（集計）と Compliance API（生イベント）の棲み分け**: 「何にどれだけ使ったか」を集計で見るのが Analytics、「誰がいつ何をしたか」をイベント単位で追うのが Compliance。キーも別、プロビジョニングも別です。

### 【2026-09-24追記】Claude for Microsoft 365 のGA化とActivity Feedの破壊的変更

**Compliance API のローカルセッション用エンドポイント**が、**Claude for Microsoft 365**（Excel・PowerPoint・Word・Outlook。`product_surface` が `office_agents` で始まる値）について**ベータを卒業**しました。第19章までで扱ってきた「Claude Science・Claude for Microsoft 365 はベータ」という状況のうち、Microsoft 365 側は**GA**になった形です。

同日、**Activity Feed** の仕様に**破壊的変更**が入りました。

> The filename and title fields on file, project document, and artifact activities are now always empty or omitted, including on activities recorded before this change.
> （ファイル、プロジェクトドキュメント、アーティファクトの各アクティビティの `filename` と `title` フィールドは、この変更より前に記録された分も含め、常に空か省略される）

- **影響**: ファイル名・プロジェクトドキュメント名・アーティファクトのタイトルを、Activity Feed の応答から**画面やレポートに直接表示している**実装は、**過去分を含めて空欄になる**
- **対処**: アクティビティに含まれる**IDから名称・タイトルを引く**。そのために、**`read:compliance_user_data` スコープを持つ Compliance Access Key** を使う

出典: [Anthropic Platform リリースノート（2026-09-24）](https://platform.claude.com/docs/en/release-notes/overview) / [Sessions on users' machines（Compliance API）](https://platform.claude.com/docs/en/manage-claude/compliance-sessions)

### per-user attribution（named users 単位）の拡張

Enterprise Analytics API が **named user（メールアドレス付き）単位**で返せる指標が拡張されました。

- **使用量・コスト**: ユーザー別トークン消費（product / model / context window / inference region / speed で内訳）、ユーザー別 USD 支出（product / model / cost type で内訳）
- **チャット／エンゲージメント**: 会話数、送信メッセージ数、作成プロジェクト数、アップロードファイル数、作成 artifact 数、**使用スキル**、**使用コネクタ**
- **Claude Code**: コミット数、PR 数、行数（追加 / 削除）、**セッション数**
- **Cowork**: 開始セッション数、ツールアクション数、dispatch ターン数、スキル / コネクタ呼び出し数

> データ更新の目安: コスト/使用量は約4時間ごと（最大24時間）、エンゲージメント系は約3日遅延。コストは30日間改訂され得るため、請求精度を求める照会は30日以上前の日付を対象にするのが安全です。

これにより、「どのチーム / 個人が、どのプロダクト（Claude Code / Cowork / チャット）で、どれだけ使い・どんな成果（コミット・PR）を出したか」を**named user 粒度**で把握できるようになりました（人事・採用分析や FinOps の精度が向上）。なお個人特定データの取り扱いは社内規程・各国法令（GDPR 等）に従ってください。

## 【2026-06追記】Workload Identity Federation（WIF）— APIキー不要のOIDC認証

**2026年6月17日に GA（一般提供）**となった **Workload Identity Federation（WIF）** により、Admin API（本記事の Analytics/Admin 系 API を含む）を含む全 Claude API エンドポイント（第一者 SDK・**Claude Code** 経由を含む）の認証手段として、長寿命の `sk-ant-...` API キーの代わりに、**自社の ID プロバイダー（IdP）が発行する短命の OIDC（JWT）トークン**でワークロードを認証できます。「CI やコンテナに API キーを置かない」運用が可能になります。

- **対応 IdP**: AWS IAM、Google Cloud、GitHub Actions、Kubernetes、SPIFFE、Microsoft Entra ID、Okta など標準準拠の OIDC 発行体。
- **狙い**: 静的シークレットの発行・保管・ローテーション・漏洩リスクを排除し、**数分で失効するトークン**へ置き換える（IdP 側の条件付きアクセス・監査と組み合わせて多層防御）。

### 3つの構成リソース（Console／Admin API で作成）

| リソース | ID 接頭辞 | 役割 |
|---|---|---|
| **Service account** | `svac_...` | フェデレーショントークンが「成り代わる」非人間アイデンティティ。ワークスペースのレート制限・使用量按分は API キーと同様に適用 |
| **Federation issuer** | `fdis_...` | OIDC IdP を登録（`iss` クレーム値＝Issuer URL＋JWKS 取得方法: `discovery`(既定)/`explicit_url`/`inline`） |
| **Federation rule** | `fdrl_...` | 「issuer X の JWT が条件 Y を満たせば service account Z のトークンを発行」。match（`subject_prefix`/`audience`/`claims`/CEL `condition`）＋ scope（既定 `workspace:developer`）＋ `token_lifetime_seconds`（60〜86400・既定3600） |

### 認証フロー
1. IdP がワークロードに JWT を発行（K8s の projected token、GCP メタデータ、Azure IMDS、GitHub Actions OIDC 等、多くは自動取得）。
2. SDK が JWT を **`POST /v1/oauth/token`**（RFC 7523 `jwt-bearer` グラント）で交換 → Anthropic が JWKS とルールの match を検証し、**短命の `sk-ant-oat01-...` アクセストークン**を返す。
3. SDK が以後のリクエストに付与し、失効前に自動リフレッシュ（API キー未設定でクライアント生成）。

### Admin API での管理（IaC 化）
WIF リソースはコンソールの「Connect workload」ウィザードに加え、**Admin API の新エンドポイント**で管理できます: **Service accounts API / Federation issuers API / Federation rules API**。Infrastructure as Code でフェデレーション設定をコード管理可能です。

> **重要（認証の要件）**: これら WIF 管理エンドポイントは、本記事の Analytics 系で使う **Admin API キー（`x-api-key`）を受け付けません**。**`org:admin` スコープを持つ OAuth ベアラートークン**（admin / owner / primary owner ロール）が必須です。さらに `org:admin` などの特権スコープを持つルールの作成は **Claude Console からの操作に限られ**、OAuth 経由では `workspace:developer` / `workspace:inference` スコープのルールのみ作成・変更できます。各リソースはハードデリートではなく**アーカイブ（ソフト削除・冪等）**で無効化します。

### 注意点
- 取得対象となる Issuer/JWKS URL は **https・443・公開DNSホスト名**が必須（`explicit_url`/`inline` では `issuer_url` は文字列比較で内部ホスト名も可）。
- **`ANTHROPIC_API_KEY` はフェデレーションより優先**されるため、移行時は当該ワークロードの全実行環境（コンテナ env・CI シークレット・シェル）で**確実に unset**する（`ant auth status` でどの資格情報が選ばれたか確認可）。
- 発行トークンの寿命は「ルールの `token_lifetime_seconds`」と「提示した IdP JWT の残存寿命×2」の**短い方**（最低60秒）。

> 出典: [Workload Identity Federation — Anthropic 公式ドキュメント](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation)。Admin API 詳細は Service accounts / Federation issuers / Federation rules の各 API リファレンス参照。

## 【2026-07-02】管理者向け大型アップデート — コスト可視化・モデル制限・支出アラート

2026年7月2日、Anthropic は Claude Enterprise の**管理者向けコントロールを大幅に強化**しました。本記事が扱う Analytics API の周辺（管理ダッシュボード・エンタイトルメント・アラート）が一気に拡充されています（[公式ブログ](https://claude.com/blog/giving-admins-more-visibility-and-control-over-claude-usage-and-spend)）。

| 新機能 | 内容 |
|---|---|
| **グループ/ユーザー別のコスト×生産性表示** | 管理ダッシュボードで「利用とコストをグループ別・ユーザー別」に表示。**Artifacts 作成数・ファイル編集数・使用スキル/コネクタ**などのアウトプットが**コストと並べて**見える。SCIM グループでフィルタ可。Claude Code 専用タブでは開発者数・セッション指標に加え「**生産性向上の推計・コミット単価・年間価値**」も表示 |
| **モデルレベル・エンタイトルメント** | 管理者が**新規会話の開始モデル（デフォルト）とアクセス可能モデル**を、chat / Cowork / Claude Code 横断でロール別・組織全体に設定可能。不要な最上位モデル利用の抑制に |
| **支出アラート** | 組織レベル: 支出上限の **75% / 90%** でメール通知。ユーザーレベル: **75% / 95%** でアプリ内通知＋**Claude 内から管理者へ増額申請**できる導線 |
| **FinOps ツール連携** | Analytics API 経由で **Datadog Cloud Cost Management・CloudZero** にエクスポートし、他のクラウド/AI支出と並べて管理。日付・チーム・プロダクト・モデルでフィルタ可 |
| **Skills / Plugin のコスト計上** | 「**スキルが自身の利用とコストを報告**」し、**プラグイン採用状況・Artifact 作成数を追跡する新エンドポイント**を追加 |
| **Analytics Chat（自然言語）** | 管理者が自然言語で質問（例:「今月 Claude 利用が2倍に増えたチームは？」）→ **エクスポート・共有可能なグラフで回答** |

> **本記事の API 群との関係**: 従来の Analytics API（利用実績の取得）を土台に、「**見る（ダッシュボード/Chat）→ 制御する（エンタイトルメント）→ 守る（支出アラート）→ つなぐ（FinOps 連携）**」が一体化した形です。対象は Claude **Enterprise**（GA として提供）。新エンドポイント（Skills/Plugin/Artifact 系）の仕様は公式ドキュメントの更新を確認してください。

## 【2026-07-14】Admin API に「ユーザー管理」機能が追加（Beta）

2026年7月14日、**Claude Enterprise 組織のメンバーを Admin API から管理**できるようになりました（Beta）。従来の「利用実績を読む」Analytics/Admin API に対し、こちらは**組織メンバーの構成そのものを操作**するプロビジョニング系 API です。SCIM や社内 IdP と組み合わせた**オンボーディング/オフボーディングの自動化（IaC 化）**に使えます。

| 操作領域 | できること | エンドポイント |
|:---|:---|:---|
| **メンバー** | 一覧取得・**メールアドレスで検索**・**ロール変更**・**削除** | `/v1/organizations/users` |
| **招待** | 招待の送付・状態確認・取り消し | `/v1/organizations/invites` |
| **グループ** | 作成・改名・削除・メンバーシップ管理 | `/v1/organizations/rbac_groups` |
| **カスタムロール** | **参照のみ**（権限一覧の取得を含む） | `/v1/organizations/rbac_roles` |

- **beta ヘッダー**: **グループ・カスタムロール**操作には **`anthropic-beta: ce-user-management-2026-07-13`** が必要（**無いと 404**）。メンバー/招待の基本操作には不要ですが、逆に**メンバー/招待は `anthropic-version: 2023-06-01` が必要**で、グループ/カスタムロールには不要という**非対称**があります。
- **スコープ**: `read:members` / `write:members`（メンバー・招待、およびカスタムロール参照）、`read:rbac_groups` / `write:rbac_groups`（グループ）。**`read:org_audit`** を持つキーは**本ページ全 GET と Compliance API の読み取り**を呼べます。

#### 組織ロールは「5種」— API で割り当てられるのは2つだけ

Claude Enterprise の組織ロールは**1メンバーにつき1つ**で、次の**5種**です。**Claude Console（Claude Platform）組織とはロール体系が異なる**点に注意してください。

| ロール | 意味 | API で割当可否 |
|:---|:---|:---:|
| `user` | 標準メンバー | **可** |
| `managed` | **所属グループに紐づくカスタムロール経由**で権限が付与されるメンバー | **可** |
| `owner` | 組織オーナー | 不可 |
| `membership_admin` | メンバー管理権限を持つメンバー | 不可 |
| `primary_owner` | 組織のプライマリオーナー（**組織内に1名のみ**） | 不可 |

**API が割り当てられるのは `user` と `managed` の2つだけ**です。管理系3ロール（`owner` / `membership_admin` / `primary_owner`）の付与は claude.ai の組織設定でのみ可能で、**これらを持つメンバーは API から変更も削除もできません**（400 が返る）。RBAC を効かせたい場合は「メンバーを `managed` にし、権限はグループに紐づくカスタムロールで与える」のが基本設計になります。

#### 運用で刺さる制約（見落としやすい点）

| 項目 | 挙動 |
|:---|:---|
| **シート消費** | 有限シートのプランでは、**pending の招待がシートを1つ占有**します。**空きが無いと 400 で失敗し、シートは自動購入されません**。招待の取り消し・期限切れ・メンバー削除でシートはプールへ戻ります |
| **SSO / SCIM 併用時** | IdP が**ユーザーをプロビジョニング（JIT/SCIM）していると招待作成が 400**、**ロールを管理していればロール更新が 400**、**メンバーシップを管理していれば削除が 400**。**読み取りは常に可能** |
| **SCIM グループ** | `source_type: "scim"` のグループは**参照のみ**。改名・削除・メンバー変更は 400（IdP 側で操作する） |
| **グループの所有単位** | グループは**エンタープライズ全体**（親組織＋配下の全組織）が所有する一方、**カスタムロールのカタログは組織ごと**。別組織のロールIDを引くと 404 になります |
| **`roles` フィールドが `null`** | 空配列 `[]` ではなく `null` の場合は「**ロール情報が一時的に取得不能**」の意味。**リトライして区別**します |
| **レート上限** | Admin API 全体で**組織あたり 100 req/分**。ただし**招待作成のみ 1,200 req/時**の別枠 |
| **⚠️ Admin API キーは作成者の退職後も生き続ける** | キーは**個人ではなく組織にスコープ**されるため、作成者を組織から削除しても**キーは有効なまま**です。オフボーディング時は claude.ai の組織設定 > API からキーを**明示的に削除**して再発行してください |

- 出典: [User management — Anthropic 公式ドキュメント](https://platform.claude.com/docs/en/manage-claude/user-management) ／ [Claude Platform リリースノート（2026-07-14）](https://platform.claude.com/docs/en/release-notes/overview)。

## 【2026-08】Admin API 全体がGA — ユーザー管理ベータ終了・全主要SDKで利用可能に

上記のユーザー管理機能を含む Admin API 全体が、2026年8月に立て続けにGA（一般提供）化されました。

### ユーザー管理エンドポイントがベータ卒業（2026-08-19）

前項で必須としていた **`anthropic-beta: ce-user-management-2026-07-13`** ヘッダーが**不要**になりました。グループ・カスタムロール操作を含む Admin API のユーザー管理エンドポイントが正式GAです。既存コードからベータヘッダーを外しても動作しますが、当面は残しておいても後方互換で問題ありません。

### Admin API全体が`client.beta.organization`として全主要SDKから利用可能に（2026-08-26）

Admin API（本記事のユーザー管理・グループ・カスタムロールに加え、ワークスペース・APIキー・レート制限レポート・Workload Identity Federation・CMEK等の全機能）が、**`ant` CLI** および **Python・TypeScript・C#・Go・Java・PHP・Ruby** の各公式SDKで **`client.beta.organization`** 名前空間から直接呼び出せるようになりました。従来は本記事のcurl例のように**生のHTTPリクエスト**を組む必要がありましたが、主要言語のSDKで型付きのクライアントコードが書けます。

```python
# 例: Python SDK での組織メンバー一覧取得（イメージ）
import anthropic

client = anthropic.Anthropic()
members = client.beta.organization.users.list()
```

> 上記はSDKの命名規則から推測した記述例です。実際のメソッド名・引数は各言語SDKの最新リファレンスで確認してください。

出典: [Anthropic Platform リリースノート（2026-08-19, 2026-08-26）](https://platform.claude.com/docs/en/release-notes/overview)

### 【2026-09-01追記】`anthropic-version`ヘッダーがAdmin API・Enterprise Analytics API・Compliance APIでも必須化

従来Messages APIでは必須だった **`anthropic-version`ヘッダー**が、**Admin API・Enterprise Analytics API・Compliance API**でも明示的に要求されるようになりました。これまで本記事のcurl例のようにMessages API以外の呼び出しではこのヘッダーを省略していた場合、**今後は失敗する可能性がある**ため、既存の管理系API呼び出しコードを見直してください。

```bash
curl https://api.anthropic.com/v1/organizations/usage_report/messages \
  -H "x-api-key: $ANTHROPIC_ADMIN_KEY" \
  -H "anthropic-version: 2023-06-01"  # ← Enterprise Analytics APIでも必須に
```

出典: [Anthropic Platform リリースノート（2026-09-01）](https://platform.claude.com/docs/en/release-notes/overview)

### 【2026-09-10追記】Smart Reports（Enterprise beta）— Analytics APIとは異なる「定性分析」の位置づけ

Cowork（claude.aiアプリ）に **Smart Reports**（Enterprise向けベータ）という新機能が追加されました。本記事のAnalytics API・Spend Limits APIが「**数値をAPIで照会・制御する**」仕組みであるのに対し、Smart Reportsは**チームのClaude利用実態を自動分析してレポート化するUIベースの機能**で、両者は補完関係にあります。

| 項目 | 内容 |
|---|---|
| 分析対象 | チームが実施した業務の種類・コスト・セッションの摩擦ポイント・スキル化すべき反復パターン |
| 有効化 | Enterprise Owner が有効化 |
| 無料枠 | **月10件まで無料**（beta期間中） |
| Analytics APIとの違い | Analytics API＝**トークン数・費用の定量ダッシュボード**、Smart Reports＝**利用内容の定性分析** |

Smart Reportsの詳細な機能解説は [Claude Cowork アップデートまとめ](/mdTechKnowledge/blog/claude-cowork-updates/) を参照してください。

出典: [Claude Enterprise Smart Reports beta（2026-09-10）](https://claypier.com/en/claude-enterprise-smart-reports-beta/)

## Spend Limits API — 支出「上限」をAPIで制御する（Enterprise 専用）

前節の**支出アラート**が「**通知**」だとすれば、こちらは「**上限そのものの設定と、増額申請の裁可**」を担う API です。**Claude Enterprise 組織のみ**が利用でき、**Claude Console（Claude Platform）組織では利用できません**。前提として、組織で **usage credits が有効化**されている必要があります。

### 2リソース・8エンドポイント

| リソース | 主なエンドポイント | 用途 |
|:---|:---|:---|
| **支出上限** | `GET /v1/organizations/spend_limits/effective`<br>`POST /v1/organizations/spend_limits`<br>`DELETE /v1/organizations/spend_limits/{id}` | 各メンバーの**実効上限・継承元・期間内消費**を取得／**ユーザー単位の上書き**を設定・解除 |
| **増額申請** | `GET /v1/organizations/spend_limit_increase_requests`<br>`POST .../{id}/approve`<br>`POST .../{id}/deny` | メンバーからの増額申請を一覧・**承認/却下** |

スコープは **`read:spend_limits`（GET）／`write:spend_limits`（POST・DELETE）**。全8エンドポイント共通で**組織あたり 60 req/分**です。

### 上限は「階層」で決まる

実効上限（effective spend limit）は次の優先順で解決されます。レスポンスの `source` フィールドが**どの階層から来たか**を示します。

```
user（ユーザー個別の上書き）  ← APIで設定できるのはココだけ
  ↓ なければ
rbac_group（グループ既定）      ┐
seat_tier（シートティア既定）    ├ claude.ai の組織設定で構成
organization（組織全体の既定）   ┘
  ↓ どれも無ければ
無制限
```

> **重要な誤解ポイント**: **グループの支出上限は「メンバー1人あたりの既定値」**であって、**グループで共有するプール予算ではありません**。各メンバーが自分の消費に対して個別に判定されます。
>
> また **API で書けるのは `scope.type: "user"` の上書きのみ**です。シートティア・グループ・組織全体の既定値は claude.ai の組織設定で構成します。

### 金額表現の落とし穴

- 金額は**すべて文字列**で、**課金通貨の最小単位**（USD ならセント）です。`"50000"` = **500.00 USD**。**10進として解析し100で割る**（大きな値で二進浮動小数点を使わない）。
- `amount` は **nullable**。実効行での `null` は「**無制限**」、`"0"` は「**プラン同梱分を超えて使えない**」を意味します。設定行の `null` は「数値上限が未設定」の意味しかないため、**無制限かどうかは実効行で判断**します。
- `period_to_date_spend` は小数を含むことがあり（例 `"41280.125"`）、**取得不能時は `"0"` と読める**ため、**参考値として扱い、課金処理の根拠にはしない**こと。

### 増額申請のライフサイクル

申請は**メンバーが claude.ai で「Request more usage」を押したときにのみ生成**され、**API からは作成できません**。

| ステータス | 意味 |
|:---|:---|
| `pending` | 裁可待ち。**判断に必要な `spend_summary`（現在の実効上限と期間内消費）が同梱**されるため、別途参照する必要がない |
| `approved` | 承認済み（終端）。管理者の明示的承認のほか、他の管理操作や Anthropic サポートによる引き上げでもこの状態になる |
| `denied` | 却下（終端）。**claude.ai 側で当該メンバーの申請ボタンが 30日間非表示**になる（管理者は直接引き上げ可能） |

- **承認時に金額を指定する**のがポイントです。申請自体は希望額を持たず、管理者が `amount` を与えて承認します。
- **上限を直接設定しても pending の申請は解決されません**。申請を閉じるには `approve` / `deny` を明示的に呼ぶ必要があります。
- `suppress_notification: true` で承認・却下メールを抑止できます（自社システムから通知する場合に使用）。

### Analytics API との連携パターン

「**Analytics で見つけて、Spend Limits で確認・調整する**」が基本の組み合わせです。

1. Analytics の `user_cost_report` で**期間内消費の多い順**にメンバーを抽出
2. その `user_id` を `GET /spend_limits/effective?user_ids[]=...` に渡して**実効上限を取得**
3. `period_to_date_spend / amount` を計算し、**閾値（例: 80%）超のメンバーを検出**（**サーバー側にこの比率のフィルタは無い**ので自前計算）
4. 上限引き上げ・pending 申請の承認・本人への連絡などのアクション

> **カーソルの注意**: 両APIとも不透明カーソルでページングしますが、**カーソルは発行時のクエリ条件に紐づいています**。`user_ids[]` や `status[]` を途中で変えて古いカーソルを渡すと 400（*cursor does not match current query parameters*）になります。条件を変えるときは**先頭ページから取り直し**てください。

出典: [Spend Limits API — Anthropic 公式ドキュメント](https://platform.claude.com/docs/en/manage-claude/spend-limits-api)

## 【2026-11-01追記】Usage and Cost Analytics API（ベータ）— 使用量とコストの新しい照会 API

2026-10-29（PT）、Claude Developer Platform に **Usage and Cost Analytics API** がベータで登場しました（公式リリースノート）。本記事で扱ってきた Enterprise Analytics API の使用量・コストの照会と、Console 組織向けの Admin API の使用量・コストレポートを、**同じエンドポイント・パラメータ・応答で扱える**ようにするものです。

| 項目 | 内容（公式ドキュメント） |
|---|---|
| エンドポイント | `GET /v1/organizations/analytics/usage`（トークン数・リクエスト数）、`GET /v1/organizations/analytics/cost`（USD のコスト） |
| ベータヘッダー | `anthropic-beta: analytics-usage-cost-2026-08-24` と `anthropic-version` を毎回送る（SDK・`ant` CLI は自動送信） |
| 対象 | **Claude Console 組織と Claude Enterprise 組織の両方**。同じ API で扱える |
| 認証 | Console は Admin API キー、または `org:admin` スコープの OAuth トークンなど。Enterprise は claude.ai で主オーナーが作成する **`read:analytics` スコープのキー** |
| 切り口 | モデル、ワークスペース、API キー、サービス階層、リクエストの背後にある**ユーザー／サービスアカウント（`actor`）**など。`group_by[]` は最大5次元 |
| 時間バケット | `time_bucket_width` に `1m`・`1h`・`1d`（任意）。1リクエストは最大31日、`1m` は最大24時間。`starting_at` は 2026-01-01 以降かつ直近365日以内 |
| データの鮮度 | 通常は**4時間以内**に反映、最大24時間。月次の確定は月末から約7日後まで改訂されうる |

**既存の API との位置づけ（公式の整理）**

- 旧 **Usage and Cost API**（`usage_report`／`cost_report`）は**レガシー**になりましたが、引き続きサポートされます。新規の連携は新 API が推奨です。
- Claude Enterprise Analytics API のうち、**`usage_report`・`cost_report`・`user_usage_report`・`user_cost_report`** の4つもレガシー扱いになり、引き続きサポートされます。本記事の他のエンドポイント（アクティビティ、Compliance 系など）の位置づけは、今回のリリースノートでは変わっていません。
- 新 API は、旧 Enterprise のレポートで「各バケットの上位100グループまで」だった制約をなくし、**データのある全組み合わせを返し**、指標で順位付けできます。`actor` と他の次元の組み合わせでの集計もできます。
- **鮮度が下がる点に注意**: 旧 Usage and Cost API は「通常5分以内」でしたが、新 API は「通常4時間以内、最大24時間」です。リアルタイムの支出監視には旧 API のほうが向く場面があります。
- 移行時の主な差: ベータヘッダーが必要、`bucket_width` → `time_bucket_width`（既定値なし）、`limit` はバケット数ではなく**行数**（1〜1,000、既定20）、Enterprise の `user_ids[]` → `actor_ids[]`、`exclude_deleted_users` は `group_by[]=actor` が必須。

Claude Code のユーザー別コストは、`products[]=claude_code` と `group_by[]=actor` を指定して取得できます（公式の FAQ）。

出典: [Usage and Cost Analytics API（Claude Platform ドキュメント）](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api) ／ [Usage and Cost API（レガシー）](https://platform.claude.com/docs/en/manage-claude/usage-cost-api) ／ [Claude Platform リリースノート（2026-10-29）](https://platform.claude.com/docs/en/release-notes/overview)

---

## 【2026-11-07追記】Admin API にメンバー強制サインアウト（Enterprise・ベータ）と、Console の IP 許可リスト（ベータ）— いずれも 2026-11-05

2026年11月5日（PT）の公式リリースノートに、組織管理に関わる2つのベータ機能が載りました。

### メンバーを「すべての場所から」サインアウトさせる Admin API（Claude Enterprise）

| 項目 | 内容 |
|---|---|
| エンドポイント | `POST /v1/organizations/users/{user_id}/sign_out`（本文なし。`user_id` は List members で取得） |
| ベータヘッダー | `anthropic-beta: admin-user-sign-out-2026-10-08`（ないと 400。SDK・CLI は自動で付与） |
| 必要なキー | Admin API キーに **`write:members`** スコープ（メールからの検索用に `read:members` の併用を推奨）。キーは作成した組織でのみ有効 |
| 対象 | Claude Enterprise（claude.ai）組織のメンバー。**メンバーは組織に残り、すぐに再サインインできる** |

**終了するもの**: そのメンバーのサインイン済みセッション（全ブラウザ・全デバイス）、信頼済みデバイスの登録、**この組織向けに発行された OAuth トークン**（Claude Code などのアプリは再サインインが必要）。2段階認証を省略したブラウザの記録と、プッシュ通知の登録も消えます（プッシュ通知の削除は非同期で、200 が返っても完了は保証されません）。

**終了しないもの**（ここが運用上の落とし穴です）:
- **API キー**（本人が作成した Admin API キーを含む）。claude.ai の Organization settings > API で削除します。
- **他の組織向けの OAuth トークン**（組織ごとにリクエストが必要）。
- **Claude Code のクラウドセッションとルーティン**（セルフホスト環境を含む。ルーティンは新しいセッションを起動し続けます）。
- **Cowork に連携済みのコンピュータ**（連携は残る）。
- 進行中のサインイン（リクエスト中、または最大5分後に完了しうる）と、端末に保存済みのデータ。

**エラー**: 主オーナーはサインアウトできず `400 cannot_sign_out_primary_owner`。組織がベータ対象外なら `400 organization_not_enrolled_in_beta`。キーに `write:members` がなければ 403、該当メンバーがいなければ 404、レート制限は 429、一時的な障害は 503（再試行で残りのセッションを終了）。200 は再試行しても安全です。

**監査**: 完了したサインアウトは、監査ログのエクスポートに `org_user_trusted_devices_revoked` として記録され、Compliance API の Activity Feed にも出ます。

### Claude Console / Claude Enterprise の IP 許可リスト（ベータ）

組織単位で「許可する IP 範囲」を設定し、**範囲外からのリクエストを拒否**する機能です。API キーが漏れても、攻撃者が使える場所を絞れます。

- **形式**: IPv4 / IPv6 の単一アドレスまたは CIDR（IPv4 は `/8`、IPv6 は `/32` より広い範囲は不可）、**最大1,000件**。パブリックアドレスのみ（`10.0.0.0/8` などのプライベート範囲は不可）。
- **Claude Platform 組織で対象になるもの**: Console の UI、Messages・Message Batches・Token Counting・Models・Files・Skills、Managed Agents の Agents・Sessions・Environments・Vaults・Memory stores（API キーまたは Workload Identity Federation トークン）、Admin API と Compliance API（その組織だけを対象にするキー）。拒否時は `403 permission_error`（"Your IP address isn't in this organization's allowed range."）。
- **Claude Enterprise 組織**: 独自の許可リストがあり、ブラウザ・デスクトップ・モバイルの Claude、Claude アカウントでサインインした Claude Code、Claude in Chrome、Office アドイン、Cowork、Remote Tools が対象です。設定できるのはオーナーと主オーナー。
- **対象外**: Amazon Bedrock 上の Claude、Claude Platform on AWS、Claude Models on Google Cloud、Claude in Microsoft Foundry には適用されません。Enterprise では Claude Design・Claude in Slack・Claude Academy も対象外です。
- **反映と運用**: 変更の反映に最大15分。サーバー・CI・オフィス・VPN・プロキシの公開 IP を**先にすべて**登録し、日次・週次ジョブの 403 を監視します。管理者が設定画面に任意の IP から入れるチェックボックスは、ロックアウト回避のため選択が推奨されています（ただし管理者セッションが乗っ取られた場合のリスクとのトレードオフ）。
- **補完策**: 許可リストは「どこから使えるか」を絞るだけで、期間は絞りません。公式は、短いキー有効期限の設定や Workload Identity Federation への移行も併せて推奨しています。

出典: [Claude Platform リリースノート（2026-11-05）](https://platform.claude.com/docs/en/release-notes/overview) ／ [Sign a member out everywhere（公式ドキュメント）](https://platform.claude.com/docs/en/manage-claude/user-management#sign-a-member-out-everywhere) ／ [IP allowlisting（公式ドキュメント）](https://platform.claude.com/docs/en/manage-claude/ip-allowlist)

---

## 【2026-11-19追記】Compliance API に「セキュリティポスチャ」のデータ（ベータ・2026-11-05）

2026-11-05（PT）、**Claude Enterprise** の Compliance API に、組織の**セキュリティポスチャ**のデータが加わりました（ベータ。公式リリースノート）。

| 項目 | 内容（公式リリースノート） |
|---|---|
| **Activity Feed** | claude.ai の組織設定にある **「Security posture」ページ**で、**証明（attestation）が変更**されたことを記録する |
| **新しいエンドポイント** | `GET /v1/compliance/organizations/{organization_id}/security_posture` — 組織の**現在の Security posture の結果**を返す |
| 対象 | Claude Enterprise（ベータ） |

- **位置づけ**: 前の「Compliance API（新規）」の節にあるとおり、Compliance API は集計値ではなく**イベントと状態を取り出す系統**です。今回の追加で、「誰がいつ何をしたか」に加えて、「組織が今どのセキュリティ設定の状態にあるか」を、SIEM や監査の仕組みから取れるようになります。
- **同日発表のセキュリティセンターとの関係**: 同じ 11/05 に、Claude Enterprise の管理者向けセキュリティ機能（セキュリティセンター〔ベータ〕など）が発表されています（[Claude Security Beta](/mdTechKnowledge/blog/claude-security-beta/) の2026-11-10追記を参照）。ただし、Security posture ページとセキュリティセンターが同じものかどうかは、公式の記述で明示されていないため、本稿では同一とは扱いません。
- **本稿の範囲外**: 返ってくる項目の一覧やレスポンスの形は、リリースノートに載っていません。実装前に公式の Compliance API のドキュメントで確認してください。

> **Usage and Cost Analytics API について**: 新しい `/v1/organizations/analytics/usage`・`/analytics/cost` と、従来の Usage and Cost API が「legacy」扱いになった点は、上の【2026-11-01追記】にまとめています（2026-10-29 のリリース）。

出典: [Claude Platform リリースノート（2026-11-05）](https://platform.claude.com/docs/en/release-notes/overview)

---

## 【2026-11-28追記】集計ルールの変更（11/20）と、過少計上の修正（11/23〜24）

2026年11月20日と23日（PT）の公式リリースノートに、**Claude Enterprise Analytics API の数え方が変わる**項目が載りました。**数字の連続性に影響する**ので、ダッシュボードや月次レポートで前月比・前週比を見ている場合は、境目を確認してください。

### 11/20 — チャットセッションの数え方（Chat と Cowork の統合）

| 項目 | 内容（公式リリースノート） |
|---|---|
| **新しいルール** | セッションは、**その UTC 日に初めて、チャットで Claude が Bash コマンドを実行する・ファイルを作る・ファイルを編集するのに成功した時点で始まり、その日の終わりに終わる** |
| **従来のルール** | チャットが Cowork のクラウドセッションに移った後は、翌日以降もそのチャットをセッションとして数えていた |
| **適用の仕方** | **チャットごとに順次**適用。**過去の活動は数え直されず**、API からはどのルールで数えたチャットか分からない |

**影響を受ける項目（List User Activity ほか）**

- `sessions.distinct_session_count` は、ユーザーによって**増えることも減ることも**あります。
- `chat.distinct_conversation_count` は**増える**ことがあります。
- `action_count`・`file_edit_count` は**増減**します。スキルとプラグインの使用数も、セッションがない日に出ることがあります。
- **名前の見え方**: 変更後のチャットでは、Anthropic 製でない一部のスキルとプラグインの名前が返らないことがあります。`distinct_skills_used_count` は**低くなる**ことがあり、Get Skill Usage の `attributed_list_price` は**低くなるか `null`**、Get Plugin Usage では該当のプラグインが `plugin_name` が `third-party` で出ることがあります。
- Get Connector Usage の `individual_auth_distinct_user_count`・`managed_auth_distinct_user_count` は、変更後のチャットでは**低くなる**ことがあります。

### 11/23 — 過少計上の修正（適用日の違いに注意）

| エンドポイント | 修正の内容 | 適用するデータ |
|---|---|---|
| **List User Activity** | 最上位の `web_search_count` が、チャットで Claude が使う検索ツールをすべて数えていなかった。**すべて含めるようになり、値が高くなりうる** | **2026-11-17（UTC）以降** |
| **Get Connector Usage** | `individual_auth_distinct_user_count`・`managed_auth_distinct_user_count` が、コネクタを使ったユーザーの一部を除外していた。**値が高くなりうる。以前は `null` だった箇所に数字が出ることもある** | **2026-11-19（UTC）以降** |
| **Get Chat Project Usage** | `message_count`・`distinct_conversation_count`・`distinct_user_count` が高くなりうる。結果に出るプロジェクトも増えうる。Cowork のクラウドセッションに移った後のメッセージなど、**ほとんどを数える**ように（**11/24 に反映**） | **2026-11-20（UTC）以降** |
| **List User Activity（`project_id` 指定）** | 同じ修正。`message_count`・`distinct_conversation_count` が高くなり、`last_activity_date` が遅くなり、出てくるユーザーも増えうる | 同上 |

**使うときの注意（本稿の整理）**

- **修正は過去日を数え直さない**ので、上の「適用するデータ」の日付の前後では、**同じ指標でも数え方が違います**。時系列グラフに、日付の境目を注記しておくと誤読を防げます。
- 11/20 のセッションのルール変更と、11/23 の修正が重なる期間（11/20 以降）は、`distinct_session_count` や `message_count` の変化を、**利用の増減と区別して**読む必要があります。

出典: [Claude Platform リリースノート](https://platform.claude.com/docs/en/release-notes/overview)（2026-11-20・2026-11-23。2026-11-28 確認）

---

## まとめ — Rate Limits API との両輪で運用する

Enterprise Analytics API は、Claude / Claude Code Remote / Claude Cowork の利用実態をプログラム的に把握できる、エンタープライズ運用の基盤 API です。Rate Limits API との両輪で使うことで、次のような循環を作れます。

```
┌──────────────────────┐    ┌──────────────────────┐
│  Rate Limits API     │    │  Analytics API       │
│  上限値（設定）       │ ←─┤  実績値（消費）       │
└──────────────────────┘    └──────────────────────┘
            │                          │
            └─────── 充足率を計算 ──────┘
                       │
                       ▼
            ┌──────────────────────┐
            │  Slack / Datadog /    │
            │  社内 BI / アラート     │
            └──────────────────────┘
```

特に、2026年4月の料金体系変更（バンドルトークン廃止）により、トークン消費がそのまま請求に直結する構造になったため、**Analytics API による日次コストモニタリングは、もはや「あったら便利」ではなく「ないと困る」**運用要件になりました。

Rate Limits API ガイド（姉妹記事）と組み合わせ、自社のエンタープライズ運用に最適な観測パイプラインを設計してください。

## 参考資料

- [Claude Code user base grows 300% as Anthropic launches enterprise analytics dashboard (The New Stack)](https://thenewstack.io/claude-code-user-base-grows-300-as-anthropic-launches-enterprise-analytics-dashboard/)
- [AWS Weekly Roundup — Anthropic / Meta partnership, AWS Lambda, S3 Files, Bedrock AgentCore CLI (April 27, 2026)](https://aws.amazon.com/blogs/aws/aws-weekly-roundup-anthropic-meta-partnership-aws-lambda-s3-files-amazon-bedrock-agentcore-cli-and-more-april-27-2026/)
- [Compliance API — Claude Docs（公式）](https://platform.claude.com/docs/en/manage-claude/compliance-api)
- [User management — Claude Docs（公式）](https://platform.claude.com/docs/en/manage-claude/user-management)（組織ロール5種・グループ/カスタムロール・シート消費・SSO/SCIM制約）
- [Spend Limits API — Claude Docs（公式）](https://platform.claude.com/docs/en/manage-claude/spend-limits-api)（上限階層・増額申請の裁可・金額表現）
- [Get started with the Claude Enterprise Analytics API — Anthropic Support（公式）](https://support.claude.com/en/articles/13694757)
