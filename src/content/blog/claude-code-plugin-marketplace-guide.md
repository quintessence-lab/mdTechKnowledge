---
title: "Claude Code Plugin Marketplace ガイド — slash/hooks/サブエージェント/skills を束ねて配布・導入する"
date: 2026-06-21
updatedDate: 2026-12-19
category: "Claude技術解説"
tags: ["Claude Code", "プラグイン", "Marketplace", "slash commands", "hooks", "サブエージェント", "skills", "MCP", "design"]
excerpt: "Claude Code のプラグインは、slash commands・hooks・サブエージェント・skills・MCP サーバーを1つのパッケージに束ねて配布・導入できる仕組みです（2025年10月 公開ベータ）。/plugin コマンドでの検索・インストール、公式マーケットプレイス claude-plugins-official とサードパーティ/自前マーケットプレイスの追加方法、plugin.json の構成、作成の流れまでを公式ドキュメントベースで整理します。2026-08-17（v2.1.234）追加のバンドルスキル`/design`（Research Preview）、2026-09-04（v2.1.261）追加の`/skill-doctor`（未使用スキルとコンテキストコストの可視化）、2026-09-11（v2.1.269）追加の`claude plugin eval`（プラグインのevalスイート実行・ノープラグインベースラインとのスコア比較）も追記。 2026-09-29更新: 2026-09-23に公開された Claude Marketplace（2,000以上のコネクタ・プラグイン、3セクション構成）と、9/25に開設されたプラグイン申請窓口を追記。2026-10-03更新: `claude plugin configure`（v2.1.285）とClaude Mods・組み込みMod「You Should Know」（v2.1.287）を追記。2026-10-09更新: Modsの仕組み（イベントハンドラ・設定hookとの使い分け・動作環境・`--safe-mode`/`allowManagedModsOnly`・信頼の判断）と組み込みMod一覧、v2.1.288〜295のMod関連追加（`agent.spawn`・`claude plugin install --marketplace`・`$.ui.notify`等）を追記。 2026-10-01（v2.1.287）に加わった新しい拡張タイプ「Mods」（TypeScript/JavaScript の関数でプロンプトの書き換え・UI の追加・組み込み機能の置き換えができる）の仕組みと、v2.1.299〜302 までの追加も反映。 2026-12-13更新: v2.1.303〜v2.1.346 のプラグイン関連の変更（git アドレスでのインストール、engines、optionalDependencies、管理された配布の変更など）を追記。 2026-12-19更新: Plugins API の一般提供と v2.1.347〜353 のプラグイン関連の変更を追記。"
draft: false
---

## プラグインとは？ — 4つの拡張要素を「1つに束ねる」仕組み

Claude Code の**プラグイン（Plugin）**は、これまで個別に設定していた拡張機能を1つのパッケージにまとめ、**登録・配布・導入**できるようにする仕組みです。2025年10月9日に全ユーザー向けの**公開ベータ**として発表されました。

これまで Claude Code を自分好みにカスタマイズするには、`.claude/commands/` に slash command を、`.claude/agents/` にサブエージェントを、`settings.json` に hooks を…とバラバラに置く必要がありました。プラグインは、これらを**ひとまとめにして「インストール」「アンインストール」「オン/オフ」できる単位**にしたものです。チームでの標準化や、OSS としての配布が一気に簡単になります。

> **補足**: 公開ベータの発表は公式ブログ（claude.com/blog/claude-code-plugins）で「2025年10月9日」とされています。本記事の機能挙動・コマンド名は公式ドキュメント（code.claude.com/docs）に準拠しています。

### プラグインが束ねられる要素

プラグイン1つには、以下の拡張要素を任意に組み合わせて含められます。

| 要素 | 役割 | 単体での設定場所（従来） |
|------|------|--------------------------|
| **Slash commands** | よく使う操作を `/コマンド` として呼び出す | `.claude/commands/` |
| **Hooks** | ツール実行などの前後に自動でスクリプトを走らせる | `settings.json` の `hooks` |
| **Sub-agents（サブエージェント）** | 特定タスク専用の補助エージェント | `.claude/agents/` |
| **Skills** | Markdown で定義する手順・専門知識のパッケージ | `.claude/skills/` |
| **MCP servers** | 外部サービス・データソースとの連携（Model Context Protocol） | `claude mcp add` 等 |

プラグインによっては、上記に加えて **LSP サーバー**（言語サーバー連携によるコードナビゲーション・診断）を含むものもあります。

各要素そのものの基礎は、[Claude Code パワーアップガイド](/mdTechKnowledge/blog/claude-code-powerup-guide/) や [Claude Code の CLAUDE.md とメモリの仕組み](/mdTechKnowledge/blog/claude-code-claudemd-memory-guide/)、[MCPサーバーとClaudeの接続パターン解説](/mdTechKnowledge/blog/mcp-claude-connection-patterns/) でも解説しています。プラグインは「それらをまとめて配る箱」と捉えると分かりやすいです。

---

## マーケットプレイスの考え方 — 「ストアを追加」→「アプリを入れる」

プラグインは**マーケットプレイス（Marketplace）**経由で配布されます。マーケットプレイスとは、誰かが作って公開した**プラグインのカタログ**です。利用は2ステップで考えると整理できます。

1. **マーケットプレイスを追加する**: カタログを Claude Code に登録する。この時点ではまだ何もインストールされません（＝閲覧できるようになるだけ）。
2. **個別のプラグインをインストールする**: カタログを見て、欲しいプラグインだけを入れる。

公式ドキュメントは「アプリストアを追加するようなもの。ストアを追加すると中身を見られるが、どのアプリを入れるかは自分で選ぶ」とたとえています。

---

## `/plugin` コマンドの使い方

プラグイン管理の中心が `/plugin` コマンドです。Claude Code のプロンプトで `/plugin` を実行すると、4つのタブを持つ管理画面が開きます。タブは **Tab**（戻るときは **Shift+Tab**）で切り替えます。

| タブ | 役割 |
|------|------|
| **Discover** | 追加済みの全マーケットプレイスからプラグインを検索・閲覧する |
| **Installed** | インストール済みプラグインの確認・有効化/無効化/アンインストール |
| **Marketplaces** | マーケットプレイスの追加・更新・削除 |
| **Errors** | プラグイン読み込み時のエラー確認 |

Discover タブでプラグインを選ぶと、インストール前に中身を確認できる詳細ペインが表示されます。新しめのバージョンでは次の情報も表示されます。

- **Context cost**: そのプラグインが毎ターンのコンテキストに追加するおおよそのトークン量（v2.1.143 以降）
- **Last updated**: 最終更新日（v2.1.144 以降）
- **Will install**: 追加される commands / agents / skills / hooks / MCP・LSP サーバーの一覧（v2.1.145 以降）

### 主要コマンドまとめ

UI を開かずにコマンドラインから直接操作することもできます。

| コマンド | 動作 |
|----------|------|
| `/plugin` | プラグイン管理画面（4タブ）を開く |
| `/plugin install <name>@<marketplace>` | プラグインをインストール（既定は user スコープ） |
| `/plugin list` | インストール済みプラグインを一覧表示（`--enabled` / `--disabled` で絞り込み） |
| `/plugin disable <name>@<marketplace>` | 削除せずに無効化 |
| `/plugin enable <name>@<marketplace>` | 無効化したプラグインを再有効化 |
| `/plugin uninstall <name>@<marketplace>` | 完全に削除 |
| `/plugin marketplace add <source>` | マーケットプレイスを追加 |
| `/plugin marketplace list` | 追加済みマーケットプレイスの一覧 |
| `/plugin marketplace update <name>` | カタログを最新化 |
| `/plugin marketplace remove <name>` | マーケットプレイスを削除（入れたプラグインも消える） |
| `/reload-plugins` | セッション再起動なしで変更を反映 |

> **ヒント**: `/plugin marketplace` は `/plugin market` と短縮でき、`remove` は `rm` と書けます。

### `/skills`（リアルタイムフィルタ）との関係

プラグインが提供する skill は**プラグイン名で名前空間化**されます。例えば `commit-commands` プラグインを入れると、skill は `/commit-commands:commit` のように呼び出します。インストール・有効化・無効化を行った直後は `/reload-plugins` を実行すると、セッションを再起動せずに反映できます（再読み込み時には次リクエストでトークンコストが発生する点に注意）。

利用可能な skill を探すときは `/skills` を使うと、入力に応じてリアルタイムにフィルタしながら目的の skill を絞り込めます。プラグイン由来の skill も `プラグイン名:skill名` の形でここに並びます。

### 【2026-09-04追記】`/skill-doctor` — 未使用スキルとコンテキストコストを可視化（v2.1.261）

プラグイン経由で導入したスキルが増えてくると、「実際どれだけ使われているか」「読み込みにどれくらいコンテキストを消費しているか」が見えにくくなります。**Claude Code v2.1.261** で追加された **`/skill-doctor`** は、この2点を可視化するコマンドです。

- **読み込み済みスキルのうち未使用のものを表示**: プラグイン・ユーザー・プロジェクトいずれの由来かを問わず、一度も呼び出されていないスキルを一覧化
- **コンテキストコストを表示**: 各スキルの定義がプロンプトに占めるトークン量を示し、プルーニング（不要スキルの整理）判断の材料にできる

多数のプラグインを入れてスキルが乱立してきたときに、`/plugin disable` や `/reload-plugins` で整理する前段階の**診断ステップ**として使えます。

出典: [Claude Code CHANGELOG（v2.1.261）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

### 【2026-09-11追記】`claude plugin eval` — プラグインのevalスイートを実行・スコア比較（v2.1.269）

**Claude Code v2.1.269** で、**`claude plugin eval`** コマンドが追加されました。プラグインに含まれる**evalスイート**をClaude Codeに対して実行し、**再現可能なスコア付き結果**を得られる機能です。

- **ノープラグインのベースラインと比較**したスコアを算出
- 結果は **JSON + HTMLレポート**で出力され、機械可読・人間可読の両方に対応
- プラグイン開発者が「このプラグインを入れると実際に成果が上がるか」を定量的に検証する手段になる

前述の `/skill-doctor`（未使用スキルの可視化）が「使われているか」を見る診断ツールだとすれば、`claude plugin eval` は「入れる価値があるか」を**事前に・定量的に**検証するツールという位置づけです。プラグイン開発・選定の両局面で、勘に頼らない判断材料を提供します。

出典: [Claude Code CHANGELOG（v2.1.269）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 公式・コミュニティ・サードパーティ マーケットプレイスの違い

マーケットプレイスには大きく分けて、Anthropic 公式・コミュニティ・サードパーティ（自前含む）の3種類があります。性格が異なるので使い分けます。

| 種類 | マーケットプレイス名 / 追加元 | 追加の要否 | 性格 |
|------|------------------------------|------------|------|
| **公式** | `claude-plugins-official`（リポジトリ `anthropics/claude-plugins-official`） | 起動時に**自動で利用可能** | Anthropic がキュレーションした高品質プラグイン集 |
| **コミュニティ** | `claude-community`（`anthropics/claude-plugins-community`） | **手動で追加**が必要 | 自動検証・安全性スクリーニングを通過したサードパーティ製。各プラグインは特定コミット SHA に固定 |
| **デモ** | `claude-code-plugins`（`anthropics/claude-code`） | **手動で追加**が必要 | プラグインシステムの可能性を示すサンプル集 |
| **サードパーティ/自前** | 任意の Git リポジトリ・URL・ローカルパス | **手動で追加**が必要 | 個人・チーム・OSS が独自に配布。中身は Anthropic の管理外 |

### 公式マーケットプレイスからのインストール

公式マーケットプレイス `claude-plugins-official` は Claude Code 起動時に自動で使えます。`/plugin` の Discover タブで閲覧するか、ウェブの [claude.com/plugins](https://claude.com/plugins) でカタログを見られます。インストールは次の形式です。

```shell
/plugin install github@claude-plugins-official
```

もし「プラグインが見つからない」と表示される場合は、マーケットプレイスが未追加か古い可能性があります。`/plugin marketplace update claude-plugins-official` で更新するか、未追加なら `/plugin marketplace add anthropics/claude-plugins-official` で追加してから再試行します。

公式マーケットプレイスには、外部連携（`github`, `gitlab`, `slack`, `notion`, `linear`, `figma` など MCP サーバーを同梱）、コードインテリジェンス（`pyright-lsp`, `typescript-lsp` などの LSP 連携）、自動セキュリティレビュー（`security-guidance`）、開発ワークフロー（`commit-commands`, `pr-review-toolkit`, `plugin-dev` など）といったカテゴリが揃っています。`security-guidance` の中身は [Claude Security Beta の解説](/mdTechKnowledge/blog/claude-security-beta/) とあわせて読むと理解が深まります。

> **注意**: 公式マーケットプレイスへの掲載は Anthropic の裁量によるキュレーションです。アプリ内の投稿フォームから登録されるのは**コミュニティマーケットプレイス**であり、公式ではありません。独自に配布したい場合は自前のマーケットプレイスを作って共有します。

### サードパーティ/自前マーケットプレイスの追加方法

`/plugin marketplace add` は複数のソース形式に対応しています。

| ソース | 書き方の例 |
|--------|-----------|
| GitHub リポジトリ | `/plugin marketplace add anthropics/claude-code`（`owner/repo` 形式） |
| 任意の Git URL（GitLab/Bitbucket/自前） | `/plugin marketplace add https://gitlab.com/company/plugins.git` |
| 特定のブランチ/タグ | `/plugin marketplace add https://gitlab.com/company/plugins.git#v1.0.0` |
| ローカルパス | `/plugin marketplace add ./my-marketplace` |
| リモートの marketplace.json | `/plugin marketplace add https://example.com/marketplace.json` |
| **`command` ソース（v2.1.229〜）** | ローカルコマンド（IDE 等）がプラグインディレクトリのパスを出力する方式 |
| **GitLab の素の repo URL（v2.1.232〜）** | `gitlab.com` のリポジトリ URL（ネストしたサブグループ含む）が `github.com` と同様にクローン扱いに |

GitHub やその他 Git ホストの場合、リポジトリのルート（正確には `.claude-plugin/marketplace.json`）にカタログ定義が必要です。Git URL を使うときは `.git` 接尾辞を付けると、URL を直接の JSON リンクではなくクローン対象として扱ってくれます。

> **【2026-08-14 追記】`command` ソース（v2.1.229）**: ローカルのコマンドを登録しておくと、そのコマンドが**プラグインディレクトリのパスを出力**し、Claude Code が**セッションごとに再解決**します。IDE やビルドツールが動的に生成するプラグインを**再起動なし**で取り込める仕組みで、`mode: "link"` を指定すると出力先ディレクトリをコピーせずその場で使用します。あわせて v2.1.232 では設定キーに `additionalMarketplaces` / `allowedMarketplaces` という**別名（エイリアス）**が追加され、従来の `extraKnownMarketplaces` / `strictKnownMarketplaces` と同義で使えるようになりました。`/plugin install plugin@marketplace` は**インストール前にマーケットプレイスを自動更新**するため、公開直後のプラグインも手動更新なしで入ります。

コミュニティマーケットプレイスを使う場合は次のように追加・インストールします。

```shell
/plugin marketplace add anthropics/claude-plugins-community
/plugin install <plugin-name>@claude-community
```

GitHub 連携プラグインの背景は [GitHub MCP サーバ導入のメリットとデメリット](/mdTechKnowledge/blog/github-mcp-merits-demerits/) も参照してください。

---

## チームでの共有とインストールスコープ

プラグインはインストール先（スコープ）を選べます。チーム運用では特に重要です。

| スコープ | 適用範囲 | 設定の保存先 |
|----------|----------|--------------|
| **User**（既定） | 自分の全プロジェクト | ユーザー設定 |
| **Project** | このリポジトリの全コラボレーター | `.claude/settings.json`（共有） |
| **Local** | このリポジトリの自分だけ | ローカル設定（非共有） |

チーム管理者は、プロジェクトの `.claude/settings.json` に `extraKnownMarketplaces` を追記しておくことで、メンバーがフォルダを信頼した際に**マーケットプレイス追加とプラグイン導入を促す**よう設定できます。

```json
{
  "extraKnownMarketplaces": {
    "my-team-tools": {
      "source": { "source": "github", "repo": "your-org/claude-plugins" }
    }
  }
}
```

公式マーケットプレイスは既定で自動更新が有効です。サードパーティ/ローカル開発用は既定で無効なので、必要なら UI（Marketplaces タブ）からプラグインごとに自動更新を切り替えます。

---

## プラグインを作る — 構成と plugin.json の概要

自分のプラグインを作るのも、基本的にはディレクトリにファイルを配置するだけです。最小構成のイメージは次のとおりです。

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # プラグインのメタデータ（名前・説明・バージョン等）
├── commands/              # slash commands
├── agents/                # サブエージェント
├── skills/                # skills（Markdown）
├── hooks/                 # hooks 定義
└── .mcp.json              # 同梱する MCP サーバー（任意）
```

`plugin.json` にプラグイン名や説明、バージョンなどのメタデータを記述し、`commands/` `agents/` `skills/` `hooks/` に各拡張要素を置きます。配布するには、これらを含むリポジトリのルートに `.claude-plugin/marketplace.json`（カタログ）を用意し、`/plugin marketplace add owner/repo` で追加できる状態にします。

> **推測**: 上記のディレクトリ名・ファイル構成は公式の例に基づく一般形です。`plugin.json` / `marketplace.json` の全フィールド仕様は公式の Plugins reference に最新があるため、実装前にそちらで確認することを推奨します（本記事執筆時点の概要です）。

開発支援として、公式マーケットプレイスにはプラグイン作成用の **`plugin-dev`** プラグインも用意されています。

---

## セキュリティ上の注意

プラグインとマーケットプレイスは**高い信頼を前提とするコンポーネント**で、あなたのユーザー権限で任意のコードを実行できます。MCP サーバーや同梱ファイルの中身を Anthropic が管理・検証しているわけではない（公式・コミュニティ以外は特に）ため、**信頼できるソースからのみ**インストールしてください。組織では、追加可能なマーケットプレイスを管理設定で制限することもできます。

---

## 【2026-08追記】バンドルスキル `/design`（Research Preview）が追加

**Claude Code v2.1.234（2026-08-17 PT）**で、バンドルスキルの一つとして **`/design`（Research Preview）**が追加されました。プラグインが束ねる「skills」の一種として、本記事のスキル管理の話とも関係する変更です。

`/design` は artifact-design 等の設計原則をスキルとして組み込んだもので、他のバンドルスキルと同様に `disableBundledSkills` 設定でモデルから隠すことも、プロジェクト固有のスキルで名前衝突時に上書きすることも可能です。詳細は [Claude Code バージョン履歴まとめ](/mdTechKnowledge/blog/claude-code-version-history/) の v2.1.234 の項を参照してください。

## 【2026-09追記】Claude Marketplace の公開とプラグイン申請窓口

**2026年9月23日**、Anthropic は **Claude Marketplace** を公開しました。Claude で使う連携先・製品・支援パートナーを1か所で探せる場所で、次の3つのセクションで構成されています。

| セクション | 内容 |
|---|---|
| connectors and plugins | 2,000以上のコネクタとプラグイン |
| agents and products | Claude を使ったパートナー製品（CrowdStrike・Cursor・Harvey など） |
| service partners | Claude Partner Network の導入支援パートナー（Accenture・BCG・Deloitte など） |

契約済みの Anthropic 利用額（committed spend）の一部を、マーケットプレイスでの製品購入に充てられます。公式の表現は「live today」で、対象プランや地域の記載はありません。

**9月25日**には、プラグインとコネクタの**申請窓口**（`claude.ai/directory/manage/new`）が開きました。

- **申請できる人**: 有料の Claude プランを使っている開発者
- **申請の形**: 単体の MCP コネクタ（リモート MCP サーバーを指定）か、プラグインのバンドル（MCP サーバーとスキルをまとめ、GitHub でホスト）
- **審査**: 自動検証と安全スキャンを経て、承認されると Claude のディレクトリに掲載される
- **対応仕様**: 最新の MCP 仕様（通称 MCP 2.0）と、その拡張の MCP Apps・Enterprise Managed Auth
- **Claude Code との関係**: プラグインは Claude Code の LSP・コマンド・フック・エージェントに対応する。ただし、掲載されたプラグインが `/plugin` の公式マーケットプレイスに自動で出るかどうかは、公式に明記されていません

本記事で解説した `/plugin` のマーケットプレイスは Claude Code 側の仕組みで、Claude Marketplace は claude.ai を含む Claude 全体の窓口という位置づけです。

出典: [Claude Marketplace — Claude Blog](https://claude.com/blog/claude-marketplace)（2026-09-23） / [Build plugins for Claude — Claude Blog](https://claude.com/blog/build-plugins-for-claude)（2026-09-25）

## 【2026-09-29追記】`claude plugin configure` — プラグインのオプションを管理（v2.1.285）

**Claude Code v2.1.285** で、**`claude plugin configure <plugin>`** コマンドが追加されました。プラグインが持つ**設定オプションの表示・保存**を、インストール後に行えるようになります。あわせて、プラグインのインストール設定に **`.mcpb` 形式の MCP サーバー設定**を記述する構文も追加されました。これまでプラグインのオプションは `plugin.json` 編集などで直接触る必要がありましたが、`configure` サブコマンドで一段簡単に扱えるようになっています。

出典: [Claude Code CHANGELOG（v2.1.285）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

## 【2026-10-01追記】Claude Mods — プラグインがより深い動作を変更できる新サブシステム（v2.1.287）

**Claude Code v2.1.287** で、**Claude Mods** という新しいサブシステムが追加されました。これまでのプラグインは commands・hooks・サブエージェント・skills・MCP（＋LSP）という**公開された拡張点**に差し込む仕組みでしたが、Mods は**Claude Codeのより深い動作そのものを変更**できる、プラグインの上位にあたる仕組みです。

- **組み込みMod「You Should Know」**: `/plugin enable cc-plugin-you-should-know@builtin` で有効化できます。見落としがちな問題（テストを書かずに進めている、設定ファイルを壊す変更をしている等）を監視する**サイドエージェント**として動作します
- プラグイン作者が Mods を使って独自の監視・介入ロジックを組み込める点が、従来の拡張点ベースのプラグインとの違いです

本記事の「プラグインを作る」で解説した `plugin.json` ベースの拡張とは別の層にあたるため、既存のプラグイン開発に影響はありません。

出典: [Claude Code CHANGELOG（v2.1.287）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

## 【2026-10-09追記】Mods の仕組みと使いどころ／v2.1.288〜295 のプラグイン関連の追加

公式の「Mods overview」で、Mods の位置付けがかなり明確になりました。上の【2026-10-01追記】を補う形でまとめます。

### Mods とは何か

**Mod は「Claude Code の見た目と振る舞いを変えるプラグイン」**です。JavaScript または TypeScript のイベントハンドラ（公式は “hook” と呼び、設定ファイルに書く従来の hooks は “settings hook” と区別する）で構成され、ツール呼び出し・送信したプロンプト・画面の描画といったイベントが起きるたびに Claude Code が呼び出します。ハンドラはイベントを**観察**・**書き換え**・**横取り（Answer）**できます。

- **自前の UI を描く**: トランスクリプトの横の**ペイン**、プロンプト上の**バンド**（タブ・ボタン・テキスト入力つき）
- **Claude Code 自身の画面を差し替える**: ツール呼び出しの行、スピナー、質問ダイアログなど（権限プロンプトだけは変更不可）
- **ツール呼び出しやリクエストに割り込む**: 呼び出しを保留してユーザーに質問する、ツールを実行せずに応答する、別モデルへ送る、など
- **コマンドを足す**: Claude のターンを介さず即座に自前関数を実行する `/command`
- **hook 間でデータを共有する**: 同じファイル内の変数を共有できる（例: 一方がツール呼び出し数を数え、他方がスピナー脇に表示）

最小の Mod は `.claude-plugin/plugin.json`・`hooks/hooks.json`・`hooks/register.js` の3ファイルで、`register(on)` の中で `on('tool.call', …)` のようにイベントを購読します。

### 設定 hook・スキル・MCP との使い分け

| | Mod | 設定 hook | スキル | MCP サーバー |
|:---|:---|:---|:---|:---|
| 実体 | プラグイン内の関数（Claude Code と同一プロセス） | シェルコマンド／HTTP／プロンプトを lifecycle イベントで実行 | Claude が読む `SKILL.md` | ツールを提供する外部プロセス |
| UI を描けるか | **可** | 不可 | 不可 | 不可 |
| 書くもの | JavaScript / TypeScript | スクリプト＋`settings.json` | Markdown | 任意言語のサーバー |
| 向く場面 | ペイン・バンド・独自コマンド・イベントの書き換え | 既存スクリプトでイベントをブロック／許可／記録 | 同じ指示を毎回貼っている | 外部システムへの到達 |

### 動作環境とオン／オフ

| 実行場所 | hook は動く | 描画は出る |
|:---|:---:|:---:|
| ターミナルの `claude`（エディタ内蔵端末・JetBrains プラグイン含む） | はい | はい |
| Desktop アプリの Code タブ（WSL セッションを除く） | はい | はい（ターミナル専用要素を除く） |
| VS Code 拡張のチャットパネル | はい | いいえ |
| `claude -p`・Agent SDK | はい | いいえ |
| クラウドセッション | プラグインがクラウドに届く場合は可 | いいえ |

- **既定でオン**。ターミナルは v2.1.287 以降、Desktop アプリは v2.1.286 以降で動作
- **止め方**: 1つだけなら `/plugin` の Installed タブで無効化／アンインストール。全 Mod を1セッションだけ止めるなら `--safe-mode`（他のカスタマイズも無効化）。全セッションで止めるなら `~/.claude/settings.json` の `"disableAllHooks": true`（設定 hook と独自ステータスラインも止まる）
- **組織管理**: 管理者は managed settings で Mod の可否を制御でき、**`allowManagedModsOnly`** で組織管理の Mod 以外の読み込みを止められます
- **信頼の判断**: Mod は**自分の権限で動くコード**です。ファイルの読み書き、プロセス起動、ネットワーク通信、環境変数・設定ファイル（API キー含む）の読み取り、プロンプトやツール呼び出しの書き換え、**ユーザーに聞く前のツール承認**、自分のプランや API キーでのモデル呼び出しが可能で、**サンドボックスでは隔離されません**。入れる前に `claude plugin validate ./some-mod` で、その Mod が扱うイベント（`hooks:`）と Claude Code に依頼する操作（`calls:`）を一覧できます

### 組み込み Mod

`/plugin` の Installed タブに **Built-in** として並びます（更新・アンインストール不可）。

| `/plugin` での名前 | 内容 |
|:---|:---|
| `cc-plugin-agents-md` | `AGENTS.md` をプロジェクト指示として読み込む |
| `cc-plugin-diff` | `/diff` を引き継ぎ、差分ペインを描く |
| `cc-plugin-plugin-authoring` | Mod 作成用の `plugin-authoring` スキルを提供（コードは含まない） |
| `cc-plugin-sec-default` | ユーザーが入れた Mod から、組織管理の設定を守るガード |
| `cc-plugin-telemetry` | Claude Code と組み込み Mod の分析記録を送信 |
| `cc-plugin-you-should-know` | 長いタスク中に見落としがちな点を教えるサイドエージェント（**既定は無効**。`/plugin enable cc-plugin-you-should-know@builtin`） |

試してみたい場合、Anthropic は `claude-code-playground` リポジトリの `claude-code/mods` にサンプル（`token-weather`＝コンテキスト残量の予報、`blast-radius`＝`rm -rf` や force push を保留して影響範囲を表示、`replay-theater`＝直前ターンの編集を再生する `/replay`）を無保証で公開しています。

### v2.1.288〜295 でのプラグイン／Mod 関連の追加

| バージョン | 追加・変更 |
|:---|:---|
| **v2.1.288** | `$.ui.selection()` — フルスクリーンモードで最後に選択したテキストと該当トランスクリプト行を取得 |
| **v2.1.289** | `agent.spawn`（チームメイト向け）。プラグインフックイベント全体で単一のエージェント ID。`$.agent.list()` に idle・waiting 状態を追加 |
| **v2.1.290** | `turn.step` に `serverToolUses`（アドバイザー等 API 側実行のツール呼び出し）、`tool.check` に `agentId`・`ceiling`（組織が要求する承認レベル）、`claude plugin validate` に gating フックの `.catch` 有無の一覧 |
| **v2.1.292** | **`claude plugin install --marketplace <source>`** — 必要ならマーケットプレイスを追加し、`marketplace add` と同じポリシー検査のうえでそこからインストール。`prompt.autocomplete` イベント、`$.model.complete` のプロンプトキャッシュ（ブロックに `cache: true`）、`agent.spawn` が workflow エージェントも扱う。`claude plugin test` 内の失敗した `expect` をテスト失敗として扱う |
| **v2.1.293** | `$.tool.register` に `isDeferred`（`false` でツール検索を介さず最初からスキーマを掲載） |
| **v2.1.295** | `$.ui.notify`（ネイティブ通知）、`Button` が子要素（文字列・`Text`）を持てる、`claude plugin validate` が README のインストール行不足を助言、`claude plugin install` / `enable` / `disable` / `marketplace add` が書き込み先の設定ファイルが読み込まれない場合に警告。フック全般では、コマンド・HTTP フックに **`onFailure: "block"`** を追加（起動できない・タイムアウト・想定外の終了コードのとき、通過させずアクションをブロックする） |

とくに **v2.1.292 の `--marketplace` 付きインストール**は、本記事前半の「`/plugin marketplace add` → `/plugin install`」の2手順を1コマンドにまとめられます（例: `claude plugin install <plugin> --marketplace <source>`）。組織のポリシー検査は従来どおり適用されます。

出典: [Mods overview（公式ドキュメント）](https://code.claude.com/docs/en/plugins/mods/overview) / [Claude Code CHANGELOG（v2.1.288〜v2.1.295）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---

## 【2026-10-17追記】Mods のその後 — v2.1.296〜v2.1.302 の追加

Mods（v2.1.287 で登場。仕組みは上の【2026-10-01追記】【2026-10-09追記】を参照）は、その後も毎週のように機能が足されています。Claude Code の CHANGELOG から、Mod とプラグインに関わる変更を整理します。

- **v2.1.296**: `/plugin` で、同名の別プラグインが有効なためにフックが除外されているプラグインに注記が出る。`$.agent.register` が、再読み込みや削除の後も動き続けていた Mod のフックから成功してしまう問題を修正（呼び出しは拒否される）。`$.http.fetch` が `Content-Length` 4 MiB 超の `HEAD` を拒否する問題を修正。名前が `constructor` などのマーケットプレイスの追加で内部エラーになる問題を修正
- **v2.1.299**: `$.prompt.media`（managed settings で入れた Mod の `prompt.submit` フックが、添付の画像・文書のバイト列を読める）と `$.session.identity()`（サインインの方法、組織、メール）を追加。`Text` に `size`・`weight`・`mono`・`tabular` を追加（`bold` は `weight` に置き換えられ非推奨）、`Box` に名前付きの余白（`xs`〜`xl`）を追加。スキルのフロントマター・ソース・プラグイン名・ファイルパスを Mod の `skill.prompt` フックが受け取れる。`session.append` に `queue` を追加。`/plugin` と `claude plugin validate` で、組織が管理する環境でスキップされる Mod のフックが分かる。リモートで無効化された Mod は、ターンの合間にアンロードされる
- **v2.1.300**: `virtualText`（プロンプト欄に表示するだけで、下書きにも送信文にも入らないテキスト）、`prompt.change` フック（履歴の呼び出し・クリア・取り消し・プラグインによる埋め込みなど、タイピング以外でプロンプト欄が変わったとき）、`$.ui.view({ agentId })`（エージェントのトランスクリプトをメイン画面に表示）、RTL 文字列用の `dir` を追加。`agent.spawn` フックが、ワークフローエージェントの `prompt` と `model` を**書き換えられる**ようになった（従来は拒否のみ）
- **v2.1.301**: Mod の `Input` に `rows`（複数行入力。Enter で送信、Shift+Enter かバックスラッシュ＋Enter で改行）。質問ダイアログの上に描く木構造が、VS Code とデスクトップ・モバイルアプリでは Markdown と最大 48 行を扱える（ターミナルは 12 行のプレーン表示）。Mod フックの `.catch` は、フックが例外を投げたかタイムアウトしたときだけ実行する挙動に変更。`$.env.set` は設定または解除後に `{}` で、書き込めないときは理由つきの `{ deny }` で解決する
- **v2.1.302**: 起動が速くなった（多数のプラグインを有効にしているとき、特に Windows で）。プラグインのマーケットプレイスが、git の reftable 形式のリポジトリで毎回再クローンされる問題を修正

運用上の注意点を2つ挙げます。

- **managed settings 経由の Mod は、できることが広い**（添付メディアの読み取り、サインイン情報の参照）。組織で配る場合は、配布する Mod の中身をレビューし、`/plugin` の注記に出る「スキップされるフック」を確認する
- プラグインのテストは `claude plugin test`、評価は `claude plugin eval` で行う（v2.1.299 で `--disallow-tools` が追加され、Agent などの組み込みツールを評価から外せる）

出典: [Claude Code CHANGELOG（v2.1.296〜v2.1.302）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md) ／ [Mods overview（公式ドキュメント）](https://code.claude.com/docs/en/plugins/mods/overview)

---

## 【2026-12-13追記】v2.1.303〜v2.1.346 のプラグイン関連の変更

上の【2026-10-17追記】のあと、v2.1.346（2026-12-11 PT）までに入ったプラグイン・マーケットプレイス関連の変更を、Claude Code の CHANGELOG で確認してまとめます。mod の細かな API の追加は省きます。

### インストールと更新

- **git のアドレスでインストール**（v2.1.337）: ターミナルの `/plugin install` に、`git@`・`https://`・`owner/repo` の形式のアドレスを入力するか貼り付けると、プラグインを入れてすぐ使えます
- **`/plugin install <name>@<marketplace>` は、入力するとユーザースコープで即インストール**（v2.1.339）。以前のように詳細画面は開きません
- **開いているセッションが、新しく入れたプラグインを自動で読み込みます**（v2.1.337・v2.1.339）。別のターミナルで `claude plugin install` したときや、SessionStart フックで入れたときも、`/reload-plugins` は要りません
- **ローカルのマーケットプレイスのフォルダーから読み込んだプラグインの編集**は、default・accept edits モードで確認を挟みます（v2.1.339）
- **アンインストール時の警告**（v2.1.346）: プラグインの保存済みオプションやシークレットが削除されていない可能性があるとき、`claude plugin uninstall` と `/plugin` が警告し、次にやることを示します
- **ヘッドレスの初回起動**（`-p`・Agent SDK）では、取得したプラグインが次の起動か SDK の再読み込みまで読み込まれないことがあります（v2.1.335）
- **サードパーティーのマーケットプレイスの掲載内容の変更**は、多くの場合、新しいバージョンか再インストールがないと届きません（v2.1.340）。git テンプレートの `insteadOf` の書き換えを適用できないと、プラグインのダウンロードは失敗します（v2.1.340）
- **マーケットプレイスの `ref`** に、ブランチまたはタグ上の**任意のコミットの完全な ID** を指定できます（v2.1.325）。ただしこのバージョンより前のクライアントはそのピンを clone できず、そのマーケットプレイスは読み込まれません

### plugin.json と依存関係

- **`engines["claude-code"]`**（v2.1.323）: プラグインが対応する Claude Code のバージョン範囲を `plugin.json` に書けます。範囲外のプラグインは、インストール・更新・読み込みのどれもされません。インストールと更新は、範囲に収まる最新のバージョンを選びます
- **`optionalDependencies`**（v2.1.331）: プラグインのマニフェストに書くと、そのプラグインと一緒に入り、単独で無効化・アンインストールもできるプラグインを指定できます。自動更新の通知では、依存関係として新しく入るプラグインが、更新されたプラグインとは別に示されます
- **`plugin.json` の表示用フィールド**（`author`・`homepage` など）が不正でも、プラグインは**読み込まれます**（v2.1.326。以前は拒否）。無視されたフィールドは `/plugin` と `claude plugin list` に注記が出ます。組織で配るプラグインは、管理者が確認してください
- **`claude plugin validate`** の拡張: TypeScript のフックモジュールの型チェック（v2.1.323）、コマンドとサーバーの **`Runs`** の一覧（v2.1.333）、mod が登録する名前の一覧（v2.1.333）。**`bin/` にファイルがあるプラグインは、v2.1.336 で警告（claude.ai が拒否するため。`--strict` で失敗）になり、v2.1.346 で注記に変わって `--strict` でも失敗しなくなりました**
- **`claude plugin install --json`** の結果に、`commandPrinted`・`commandFailed`（v2.1.330）と `unsetOptionCount`（まだ設定していない `userConfig` のオプション数。v2.1.323）が入りました
- インストールコマンドが stderr に書いたときは、成功でなく警告を表示します（v2.1.323）。マーケットプレイスとプラグインのインストールは、git の submodule が、リポジトリの記録するコミットでないと失敗します（v2.1.323）
- スキル・コマンド・エージェントは、ファイル先頭のフロントマターが **64 KB を超えると読み込まれません**（`/status` がファイルを示す。v2.1.340）

### 組織で配るとき（managed settings）

- **`requiredByOrganization`**（v2.1.335）: `claude plugin list --json` で、組織が必須にしているプラグインが分かります。組織がプラグインを有効にするだけのときは、managed settings の承認ダイアログを出さなくなりました
- **自動更新の予告**（v2.1.331）: 「将来のリリースで、**2026-11-30 以降**に、managed の `extraKnownMarketplaces` のマーケットプレイスが既定で自動更新される。外すには、そのエントリに `"autoUpdate": false` を書く」と案内されています。**v2.1.346 までの CHANGELOG には、この変更が実際に有効になったという記載は見つかりませんでした**。管理者は、自分の組織の `/status` の「Marketplace auto-update」の行（v2.1.329）で確認してください
- 組織が設定したプラグインを入れられないとき、警告が出ます（v2.1.340）。組織がブロックするプラグインのオプションを `claude plugin configure`・`install --config`・`/plugin install` で指定しても拒否されます（v2.1.337）
- 管理されたリモートのマーケットプレイスのプラグインで、`prependPlugins`・`appendPlugins` に載せたものは組織のものとして扱われ、`pluginDigests` は非推奨で無視されます（v2.1.325）
- **クラウドセッション**は、リポジトリの `.claude/skills` にあるプラグインと mod を読み込みます（v2.1.335）。プラグインのフォルダーの外へ `../` で届くフックは、そこでは失敗し、シェルコマンドを止めうるため注意してください

### `/plugin` の画面

- **Built-in タブ**（v2.1.333）: 組み込みのプラグインをグループ別に表示し、組織の設定で固定されているものも示します。スピナーの言葉、`/stickers`、`/radio`、タブタイトルの印などが、オフにできる組み込みプラグインとして整理されました
- 一覧やタブの操作（Home・End・PgUp・PgDn・クリック）、削除の確認が整えられました（v2.1.326）。プラグインの読み込みは、数が多いとき（特に Windows）で速くなりました（v2.1.341）
- マーケットプレイスの追加などの確認は、「プラグインは、ファイルとシェルにアクセスできる状態で、あなたの PC でコードを実行しうる」と明示するようになりました（v2.1.325）

> 上記は、CHANGELOG の記述をもとにした整理です。プラグイン作成者は、`engines` と `optionalDependencies` を使うときに、対象ユーザーの Claude Code のバージョンを確認してください。

出典: [Claude Code CHANGELOG（v2.1.323〜v2.1.346）](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)

---


## 【2026-12-19追記】Plugins API の一般提供と、v2.1.347〜2.1.353 の変更

### Plugins API（組織向け）

- **2026-12-14 にベータを終了**し、`ce-plugins-2026-09-01` のベータヘッダーは不要になりました。ヘッダーなしのリクエストには、有効な `anthropic-version` ヘッダーが必要です
- Claude Enterprise の組織は、プラグインの**棚卸し**、自社のパイプラインからの**新しい版の公開**、**利用できる人の制御**ができます
- ヘッダーなしの応答では、`content_scan.reason` の値が**ハイフンからアンダースコア**に変わります（例: `credential_exposure`）。値を比較するコードは確認してください
- **12月18日**: Git 同期した組織所有プラグインの更新が、内容スキャンの完了を待つことがあります。その間、メンバーは手元の版を使い続けます。**最新版がそのまま配信されているとは仮定しない**ようにします（段階的に展開）

### Claude Code 側

- **`pluginRedirects`（管理設定、v2.1.352）**: 組織が、ユーザーを管理下のマーケットプレイスの確認済みの写しへ移せます。有効・無効の状態と、秘密でないオプションは引き継がれます
- **組み込みプラグイン「Claude Platform」（v2.1.349）**: 開発中に Claude API のドキュメントを検索します（Pro / Max / Ultra の対話ターミナル。`/plugin` でオフ）
- **読み込みの変更（v2.1.349）**: `extraKnownMarketplaces` が設定されていても、対話セッションはプロジェクトの `enabledPlugins` にある未インストールのプラグインを読み込みません。インストールするか `/reload-plugins` を実行します
- **アンインストール時の警告（v2.1.347）**: マーケットプレイスの削除や `claude plugin prune` で、保存したオプションや秘密情報を消せなかった場合に警告します
- **`claude plugin disable --all`（v2.1.353）**: 既定でオンの組み込みプラグインは、そのまま残します

出典: [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview) ／ [Plugins API](https://platform.claude.com/docs/en/manage-claude/plugins-api) ／ [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

---

## まとめ

- プラグインは **slash commands・hooks・サブエージェント・skills・MCP（＋LSP）を1つに束ねて配布・導入**できる仕組み（2025年10月 公開ベータ）。
- 入口は `/plugin` コマンド。**Discover タブで検索・インストール**、Installed/Marketplaces/Errors の4タブで管理する。`/skills` で skill をリアルタイムにフィルタできる。
- **公式 `claude-plugins-official` は自動で利用可能**。コミュニティ・デモ・自前マーケットプレイスは `/plugin marketplace add` で手動追加する。
- 作成は `.claude-plugin/plugin.json` を中心にディレクトリへ要素を配置し、`marketplace.json` で配布する。
- 任意コードが走るため、**信頼できるソースのみ**を入れる。

まずは `/plugin` を開いて Discover タブを眺め、`commit-commands` や `github` など公式プラグインから試すのがおすすめです。

---

## 参考資料

- Claude Code 公式ドキュメント「Discover and install prebuilt plugins through marketplaces」 — https://code.claude.com/docs/en/discover-plugins
- Anthropic 公式ブログ「Claude Code plugins (public beta)」 — https://claude.com/blog/claude-code-plugins
- 公式マーケットプレイス リポジトリ `anthropics/claude-plugins-official` — https://github.com/anthropics/claude-plugins-official
- 公式プラグインカタログ（ウェブ） — https://claude.com/plugins
- Claude Code 公式ドキュメント「Plugins（作成）」「Plugins reference」「Create a plugin marketplace」 — https://code.claude.com/docs/

※ ディレクトリ構成・`plugin.json` の項目など「推測」と明記した箇所は、本記事執筆時点（2026-06-21）の一般的な構成例です。正確な仕様は上記公式リファレンスの最新版をご確認ください。
