---
title: "Claude Code バージョン履歴まとめ"
date: 2026-04-01
updatedDate: 2026-12-19
category: "Claude技術解説"
tags: ["Claude Code", "バージョン履歴", "リリースノート", "アップデート", "Opus 5.5", "Sonnet 5.5", "Haiku 5.5", "Claude Mods"]
excerpt: "Claude Code v2.0.59〜v2.1.353 のバージョン履歴。冒頭で2025年12月〜2026年11月の主要マイルストーン（Agent Teams・Agent View・Dynamic Workflows・Self-Hosted Runner・Claude Mods・Opus 5.5/Sonnet 5.5/Haiku 5.5 などのモデル世代交代）を年表で整理し、v2.1.332（MCP サーバーのスキル配信 beta・`PreSkillShellCommand` フック）、v2.1.331（Code Mode のクラウド対応）、v2.1.330（`/loop` と定期実行を最長30日に・easel）、v2.1.329（`/tasks` の拡張）、v2.1.328（auto mode の対象拡大・`/code-review` の絞り込み）、v2.1.327（`/install-github-app` の確認・`claude mcp add-json`・`/status` の診断一覧）、v2.1.326（Code Mode と agent teams の併用）、v2.1.325（zstd のセキュリティ修正・サンドボックス Bash の既定を通常の権限フローへ）、v2.1.323（Code Mode の実験的導入・`plugin.json` の `engines` 指定）、v2.1.322（Vertex の fast mode 対応）、v2.1.321（Claude Fable 5.2 が Fable の既定モデルに）、v2.1.319（auto mode のサーバー側チェックの変更・MCP タスクのターミナル対応・`permissions.denyInsteadOfPrompting`）、v2.1.318（mod の fork に effort 指定・サインイン期限の表示・`deniedMcpServers` のコネクタ適用）、v2.1.317（メールアドレス送信前の確認・gateway のコストレポート API・Read の「変更なし」スタブ廃止）、v2.1.316（Opus 4.8 の fast mode 非推奨化）を含む全バージョンを一覧で解説。 2026-12-03更新: v2.1.333（11月30日）・v2.1.334（12月1日）を追記。 2026-12-13更新: v2.1.335〜v2.1.346（12月2日〜11日）を追記。 2026-12-19更新: v2.1.347〜v2.1.353（12月14日〜18日）を追記。"
draft: false
---

**最終更新**: 2026-12-19
**現在の最新バージョン**: 2.1.353（CHANGELOG 掲載分。2.1.324 は npm に公開されていますが CHANGELOG に項目がありません。2.1.338 と 2.1.342〜2.1.344 は欠番で、npm にも CHANGELOG にもありません）

---

## 主要マイルストーン（年表）

約11か月で 2.0.60 から 2.1.322 まで進みました。全バージョンを読む前に、流れを変えた節目だけを時系列で示します。日付は npm 公開日（UTC）です。

| 時期 | バージョン | 節目 | 意味 |
|------|-----------|------|------|
| 2025-12 | 2.0.60 / 2.0.64 | **バックグラウンドエージェント**・名前付きセッション（`/rename`） | 「1つの会話で1つの作業」から複数作業の並行へ |
| 2025-12 | 2.0.74 | **LSP ツール** | 言語サーバー経由で定義ジャンプ・型情報を取得 |
| 2026-01 | 2.1.0 | **スキル統合**・Plan モード・Agent Teams 基盤 | 2.1 系の始まり。拡張の単位がスキルに統一 |
| 2026-02 | 2.1.32 | **Claude Opus 4.6**・**自動メモリ**・**Agent Teams** | 複数エージェントの協調と、セッションをまたぐ記憶 |
| 2026-03 | 2.1.71 / 2.1.75 | **`/loop`・Cron スケジューリング**、Opus 4.6 の **1M コンテキスト** | 定期実行と長大コンテキストが標準機能に |
| 2026-04 | 2.1.94 / 2.1.111 | 既定 effort を high に、**Opus 4.7 の xhigh**・`/effort`・**`/ultrareview`** | 思考量（effort）を利用者が細かく選ぶ時代に |
| 2026-05 | 2.1.139 | **Agent View**（Research Preview） | 複数の実行中セッションを1画面で監視 |
| 2026-05 | 2.1.140 系 / 2.1.157 | **Plugin Marketplace**・`.claude/skills` の plugin 自動ロード | プラグイン配布の仕組みが整う |
| 2026-05 | 2.1.154 | **Opus 4.8 既定化**・**Dynamic Workflows**（最大1000サブエージェント） | 1つの指示を大量の並列サブエージェントに展開 |
| 2026-06 | 2.1.170 | **Claude Fable 5** へのアクセス | Mythos クラスのモデルが一般利用可能に |
| 2026-06 | 2.1.197 | **Claude Sonnet 5 を既定モデルに** | 1M コンテキストの Sonnet が標準 |
| 2026-07 | 2.1.219 | **Claude Opus 5** 追加・既定 Opus に | Opus 5 世代へ移行 |
| 2026-08 | 2.1.224 | **Self-Hosted Runner**・**クロスセッション `SendMessage`**・サブエージェント200体上限の撤廃 | 自社インフラでのクラウドセッション実行と、セッション間の連携 |
| 2026-08 | 2.1.232 | **サブエージェント fork の既定化** | 会話とキャッシュを引き継ぐ分岐が標準に |
| 2026-09 | 2.1.257 | **Claude Fable 5.1** 追加・Fable の既定に | Fable 世代の更新 |
| 2026-09 | 2.1.278 | **auto mode のサーバーサイド分類器を既定化** | 権限判断を Anthropic 側の分類器で行う方式へ |
| 2026-09 | 2.1.280 | **Claude Opus 5.5** 追加・Pro/Team Standard の既定も Opus に | 全有料プランで既定が Opus に統一 |
| 2026-09 | 2.1.284 | **Claude Sonnet 5.5** 追加、権限モード未設定時は **auto mode が既定** | 承認プロンプト中心の操作から auto mode 中心へ |
| 2026-10 | 2.1.287 | **Claude Mods**（プラグインが UI・動作をより深く変更）、Opus 5.5/Sonnet 5.5 の 1M 既定化 | 拡張の範囲が UI・フックの書き換えまで広がる |
| 2026-10 | 2.1.293 | **Claude Haiku 5.5** 追加・既定 Haiku に | 5.5 世代（Opus/Sonnet/Haiku）が出そろう |
| 2026-10 | 2.1.304 | **Code Review のレビューレベル**（Quick/Standard/Deep）・`/auto-mode-setup` | 組織単位のレビュー運用と auto mode の初期設定 |
| 2026-10 | 2.1.311 / 2.1.316 | **`ultrathink` で xhigh 実行**、`CLAUDE_CODE_SUBAGENT_EFFORT`、**Opus 4.8 の fast mode 非推奨化**（11/30 廃止） | effort 制御の細分化と旧モデル機能の整理 |

> **期限切れの告知について**: 以前ここに掲載していた「週間利用上限 +50% プロモーション」は 2026-08-19 で終了しています。利用上限の現行情報は [Rate Limits API 完全ガイド](/mdTechKnowledge/blog/anthropic-rate-limits-api-guide/) を参照してください。

## 全バージョン一覧（新しい順）

| バージョン | 主な機能追加 |
|-----------|------------|
| **2.1.353（2026-12-18 PT）** | **MCP サーバーのスキル配信が一般提供**。`claude -p` の JSON 出力に `earlier_results`、全画面表示の画像サムネイルとリンクのツールチップ、**Claude Opus 4.1 の廃止予告**（Bedrock は 2027年1月8日）。**変更**: auto mode が設定の拒否ルールを Claude に提示、ユーザー設定の `disableAllHooks` などがプロジェクト設定に優先（`settings.local.json` は除く）、`mcp_tool` フックは接続が切れた場合に対象の操作をブロックすることがある（`onFailure: continue` で継続）、`ANTHROPIC_AUTH_TOKEN` と独自 `ANTHROPIC_BASE_URL` の併用時の `x-api-key` の扱い、フォルダ信頼ダイアログの簡素化。ネイティブ版は 2027年1月6日から、リリースチャネルが 2.1.353 より前に戻っても版を維持。**修正**: 管理設定の不正な `sandbox` 値が macOS で全サイトをブロックする問題、`pluginRedirects` で移す前にプラグインの設定や秘密情報が削除される問題 |
| **2.1.352（2026-12-17 PT）** | **`/code-review --stack`**（積み重ねたブランチをまとめてレビュー）、MCP ツールの引数単位の deny・ask ルール、管理設定 `pluginRedirects`、複数リポジトリ向けの `/diff` タブ、`sandbox.network.allowLocalPorts`（macOS）、Google Cloud（Anthropic 管理）の fast mode、`OTEL_LOG_TOOL_NAMES`。**変更**: auto mode が、ask ルールの対象でも安全チェックが指摘した再帰削除をブロック、Artifact の公開上限を 32 MiB に、Pro / Max / Ultra で独自の証明書や TLS 設定を使う場合は一部のモデルリクエストが `/v1/messages/` 配下に（プロキシは接頭辞で許可する）。**削除**: 実験的な `CLAUDE_CODE_ENABLE_XAA`。**修正**: `claude purge` が似たパスの別プロジェクトのセッションを消す問題 |
| **2.1.350・2.1.351（2026-12-16 PT）** | 不具合修正と信頼性の改善のみ |
| **2.1.349（2026-12-16 PT）** | **MCP サーバーのイベント購読（opt-in ベータ、Pro / Max / Ultra）**、組み込みプラグイン Claude Platform（API ドキュメント検索）、ツール実行中の MCP 認証のサインイン促し、`CLAUDE_CODE_WEB_SEARCH_MODEL`。**変更**: **同時実行サブエージェントの既定上限が 20 → 64**（メモリ 4GB 以下は 32）、許可していないサイトへのコマンドは即座に失敗してターン後に確認、長い `sleep` を含むコマンドをブロックせず実行、信頼したフォルダ以外では `git status`・`diff`・`log` の前に確認（auto mode を除く）。**削除**: `/design-login`・`/design consent`・`/design revoke`（独立版 Claude Design の終了）。`/design-sync` の公開先は Design System のアーティファクトのみ |
| **2.1.348（2026-12-15 PT）** | `UserPromptSubmit` フックの入力に `attachments`、全画面表示でのキーボード選択とリンクを開くキー、`CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`、Windows の Git Bash でホームフォルダの `rm` を直接入力した場合に拒否。**変更**: `MEMORY.md` を「厳密に従う指示」として渡さない（厳密なルールは `CLAUDE.md` へ）、Claude プランのチャットを Console の API キーで続ける前に停止（VS Code と `claude -p`）、コンテナでのサインアウトがホスト側もサインアウト。**修正**: フックが言及するだけで auto mode が一般的なファイルの最初の編集を拒否する問題（2.1.346 からの不具合）、`gh` のサインアウトを招く問題 |
| **2.1.347（2026-12-14 PT）** | **`/eval-builder`（ベータ）**、auto mode がブロックした操作を許可する確認、管理された端末向けの企業サインイン（`inferenceIdpOidc`）、macOS・Linux・WSL で**ホームやディスク全体、主要システムフォルダの `rm` を拒否**。**破壊的変更**: `CLAUDE_CONFIG_DIR` を設定すると `~/.claude` の指示を読み込まない、認証局として印のないルート・中間証明書を拒否、`Bash(rm *)` などの許可ルールが `xargs` 経由の実行を対象にしない、Agent SDK と GitHub Actions でシェル構文を含む読み取り専用コマンドに許可が必要。**変更**: `/code-review` の指摘から「Important」の表示を廃止（ラベルなしは重要） |
| **2.1.346（2026-12-11 PT）** | macOS で `sandbox.allowNewRepositories`（サンドボックス内のコマンドがプロジェクト内に git リポジトリを clone・作成できる）、`claude plugin uninstall` と `/plugin` に「プラグインの保存済みオプションやシークレットが削除されていない可能性」の警告、`OTEL_LOG_SYSTEM_PROMPTS`（カスタム・追記のシステムプロンプトを OpenTelemetry のトレース span に載せる。既定はオフ）、OpenTelemetry の span に `error.type`・リクエスト設定・ツール名（失敗したターンのステータスが error になる）、LLM ゲートウェイ経由のリクエストの `metadata.user_id` に `cc_entrypoint`（`CLAUDE_CODE_ATTRIBUTION_HEADER=0` で外せる）。**変更**: **auto mode が、`PreToolUse`・`PermissionRequest` フックが実行するスクリプトへの Claude の編集もチェックする**、`claude -p`（text・JSON 出力）でスキルやカスタムコマンドがプロンプトを作れないとき終了コード 1、**`claude mcp get` が `Authorization` トークンなどのヘッダー・環境変数の値を `[REDACTED]` にする**、バックグラウンドの MCP ツールの結果が 50,000 文字を超えるとファイルに保存（ツール側は `anthropic/maxResultSizeChars` で上げられる）、macOS・Linux のサンドボックスが Claude Code 自身のプログラムを読み取り専用にする（プロジェクトが Claude Code や Agent SDK を入れるなら `npm ci` などをサンドボックスの外で）、`claude plugin validate` が `bin/` のファイルを警告でなく注記にする（2.1.336 の警告を緩和。`--strict` で失敗しなくなった）、AWS GovCloud の Bedrock で長いファイル書き込みを逐次表示。**修正**: `/compact` や `!` コマンドで Esc を押したあと次のメッセージが無視される問題、`/rewind` の「Summarize from here」で会話の一部が失われる問題、大きな `CLAUDE.md` の変更後に「Prompt is too long」で失敗する問題、`claude agents` でバックグラウンドセッションを削除すると別のセッションが使う worktree も消える問題、10 分超の `timeout` が `claude -p`・Agent SDK・クラウドで早く止まる問題 |
| **2.1.345（2026-12-10 PT）** | **`/workflows` で `p` を押すと、失敗または停止したワークフローを再開できる**（終わったエージェントは再実行しない）、全画面で Shift-click による範囲選択、fast mode が利用クレジットを使うことの通知（起動時と `/fast`）、**暗号解読（cryptanalysis）とフラグされたメッセージでモデルを自動で切り替える（Fable 5.2→Fable 5.1、Opus 5.5→Opus 5）**、Enterprise Admin Console 管理の組織向けに `/login` で Workforce Identity（Vertex AI）と Microsoft Entra ID（Foundry）のサインイン、managed settings の `permissions.webFetchAllowRulesSkipAsk` と `sandbox.allowManagedExcludedCommandsOnly`、ツール・権限・Stop フックが受け取る情報に `model` と `context_window.context_window_size`、OpenTelemetry に `canonical_model`・リクエストごとのコストとコンテキストサイズ・読み込めなかったプラグインのイベント、Bedrock・Vertex でリージョン設定とモデルが合わないときや `[1m]` が一部だけのときの警告、プロンプトが最大 2 秒早く出る。**変更**: `/release-notes` が **`/changelog`**（検索できる。旧名も動く）に、`claude login`・`claude logout` は `claude auth login`・`claude auth logout` を案内、**plan mode で Explore・Plan エージェントを使うかを Claude が決める**、質問したあとは同じ返信にあった他の予定の操作が実行されず答えを受けて決め直す、auto memory で「コミットしたら必ず push」のような覚えさせた許可に再び従う、**auto mode がスキル・コマンド・エージェントのフックの承認を無視する**（設定とプラグインのフックは承認できる）、**サンドボックス内の Bash も通常どおりチェックし `sandbox.autoAllowBashIfSandboxed` では承認しない**、Bedrock・Vertex の `/model` が固定した版より古い版も一覧に出す、**（2.1.283 からの破壊的変更）managed の `sandbox` 設定の不正な値は無視されず、コマンドの制限や起動の失敗につながりうる**（`claude doctor` で確認）、Workforce Identity の管理者は更新前に `/gateway-sign-in/callback` で終わるリダイレクト先を IdP に登録する。**修正**: Node.js 18・20 の `npm install` が 6 月の 2.1.197 を入れる問題（バージョンを固定しなければ現行版になる）、MCP ツールが大きすぎて「Prompt is too long」のままになる問題、`claude plugin install` が一度も Claude Code を開いていない PC で公式プラグインに失敗する問題、`/model` が使えないモデルに留まる問題 |
| **2.1.341（2026-12-09 PT）** | `customHeadersHelper`（モデルへのリクエストに HTTP ヘッダーを足すコマンド。短命のトークンが要るゲートウェイ向け）、`/compact`・auto-compact・`/rewind` が下書きなしで要約を直接書くため速くなる、プラグインの読み込みが速くなる（特に Windows）、agents view で終わったエージェントが最大 4 時間（従来は 1 時間）待機、plan の承認で「Yes」を選んだまま入力するとその文が Claude へのフィードバックになる、Linux・WSL でサンドボックスが起動できない理由を表示、組織で auto mode をオフにすると実行中のセッションにも反映される。**変更**: **サンドボックス内のコマンドは、保存された SSH・クラウドなどのログインを既定で読めない**（許可は `sandbox.filesystem.allowRead`、全面的に戻すには `sandbox.credentials.preset` を `"none"`）、デモモードとバックグラウンドセッションがフォルダーの信頼を尋ねる、信頼していない別リポジトリ（サブモジュールなど）の worktree を使う前に確認、**`claude -p` が別のアカウント・API キーのセッションを続ける前に止まる**（段階展開。`--allow-account-switch` か `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` で続行）、組織が制限した claude.ai コネクタの個別設定のないツールは毎回確認、MCP サインインのローカルポートは `--callback-port` で指定、ダイアログのキー表示を小文字に。**修正**: トップレベルの `"defaultMode": "default"` なのに auto mode で始まる問題（手動モードで始まる）、プラグインとスキルが `DISABLE_TELEMETRY`・`DO_NOT_TRACK` で同期されない問題、画像が会話から落ちる問題、Sonnet 5.5・Haiku 5.5 で auto mode が一部の操作を拒否する問題 |
| **2.1.340（2026-12-08 PT）** | managed settings の **`lockedEffortLevel`**（管理者が組織の effort を固定）、Enterprise Admin Console 管理で Vertex AI を使う組織向けの `/login` の Google サインイン、組織が設定したプラグインを入れられないとき・`claude -p` が transcript を保存できないときの警告。**変更**: **accept edits モードがすべての `mv` を確認する**（ヘッドレス・バックグラウンド・スケジュール実行では `Bash(mv *)` などの許可ルールが必要）、**auto mode が、安全チェックにフラグされた MCP サーバーのブラウザ・シミュレーター操作（Playwright のクリックなど）を、ルールで許可していてもブロックする**、macOS 15 以降の computer use がバックグラウンドで動く（`/config` で戻せる）、Team・Enterprise のログインが切れたとき、保存済みの Console サインインで続けず原則停止、別アカウントでサインインすると Remote Control が止まる、サードパーティーのマーケットプレイスのプラグインの掲載内容の変更は新バージョンか再インストールで届く、git の `insteadOf` の書き換えを適用できないとプラグインのダウンロードが失敗、フロントマターが 64 KB を超えるスキル・コマンド・エージェントは読み込まない（`/status` がファイルを示す）。**ゲートウェイ**: **Claude Desktop が 2026-12-17 に受け付けなくなる 4 つの設定（`chatTabEnabled` など）の起動時警告**。**修正**: Apple シリコンの Mac の Intel Linux コンテナーでのクラッシュ、git が応答しないときのハング、Code Mode が 20 秒を超えると止まる問題（最大 5 分待つ） |
| **2.1.339（2026-12-07 PT）** | **Bedrock・Vertex・Foundry の `/model` に Haiku 5.5**、会話が始まったのと別のアカウント・組織で続けるときの確認（`CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` でオフ）、**Code Mode で Remote Control・`/background`・`/fork` が使える**、Remote Control の実行中コマンドに View live output、**auto mode の組み込みの安全チェックが終了することの警告**（サーバー側のチェックに置き換わらないセッション向け。フックが tool input を書き換える場合の影響も警告）、サブエージェントが頼んでいないのに高価なモデルを選びにくくなる、メモリ使用量の改善（ファイルの多いフォルダーなど）、多肢選択の質問で選択肢に自分の言葉で答えられる。**変更**: **全プラットフォームのバイナリが事前コンパイルになる**（`BUN_INSPECT` などを無視。Linux・macOS はスタック上限 540 KB 以上が必要）、未送信のメッセージがあるとき権限プロンプトや質問は待つ（送信・クリア・Ctrl+S で退避）、Remote Control を既定でオンにする前にターミナルで確認（管理者は `remoteControlAtStartup`）、`disableRemoteControl` の読み方の変更、**auto mode が、安全チェックを実行できないとき拒否でなく確認する**、ローカルのマーケットプレイスのフォルダーから読み込んだプラグインの編集は default・accept edits モードで確認、**`/plugin install <name>@<marketplace>` は入力するとすぐユーザースコープでインストール**、開いているセッションが新しく入れたプラグインを自動で読み込む（`/reload-plugins` 不要）、HTTP フックを会社のプロキシ越しに送るとき `sandbox.network.allowedDomains` に各ホストを列挙、auto mode の最初の作業ディレクトリ外の読み取りの確認を削除。**修正**: 保存した直後の作業がある worktree が消える問題、CRLF と LF が混在するファイルで Edit が全行の改行を書き換える問題、一時停止後や再開後の最初のメッセージが 2 回送られ使用量に 2 回数えられる問題 |
| **2.1.337（2026-12-04 PT）** | **`/plugin install <git address>`**（ターミナルで `git@`・`https://`・`owner/repo` の形式を入力すると、プラグインを入れてすぐ使える）、**実行中のスキルを「Run in background」にできる**（Desktop・クラウド・Remote Control。サードパーティープロバイダーを除く。フロントマターの `background: false` で会話に残す）、フックが受け取る MCP サーバーの詳細に `built_in`（Claude Desktop 自身のサーバー）、別のターミナルや SessionStart フックで入れたプラグインを `/reload-plugins` なしで読み込む、auto mode が「yes」のような短い返事を Claude の質問と合わせて読む範囲の拡大、ゲートウェイ・クラウドプロバイダー・セルフホストランナーで auto mode の安全チェックが拒否・ブロックされたとき、誰が直せるかを表示、壊れたストリーム応答の検出の改善、mod 向けの追加（pane の縦スクロール、クリックできるファイルパスなど）。**変更**: 会話内の警告・エラーを `∷` で始める、**`claude -p` と SDK の実行で、auto mode が操作をチェックできなかったとき `is_error: true` と終了コード 1**（`CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` でオプトアウト）、`claude plugin configure`・`install --config`・`/plugin install` は組織がブロックするプラグインのオプションを拒否、`allowedMcpServers` が Claude Code 自身の Artifacts サーバーをブロックしなくなる（`deniedMcpServers` と組織の Artifacts 設定は有効）、セルフホストランナーが、ホストが別のモデルプロバイダーを求めるときなどを Anthropic のサービスへ通知 |
| **2.1.336（2026-12-03 PT）** | **Enterprise Admin Console 管理の組織で、フックとステータスラインを設定に適用**（コンソールに保存済みのフックを含む）、同組織の Bedrock・Mantle・Google Cloud の Agent Platform・Microsoft Foundry 接続でベース URL、Bedrock プロキシの IdP サインイン（管理者が `/gateway-sign-in/callback` を登録した後）、`/status` に AWS プロファイルなどの行、インプロセスのエージェントチームメイトの権限プロンプトに Remote Control から答える、`/help` のコマンド一覧に検索、Claude Code Desktop のターミナルでクリックできるファイル名（macOS・Linux）、mod 向けの `$.process.open` と `view.isScrolledBack`、**`claude plugin validate` が `bin/` にファイルのあるプラグインを警告（claude.ai が拒否する。`--strict` で失敗。のち 2.1.346 で注記に緩和）**、自動 compact をあきらめたときの表示、`CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS`、`BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`、managed の `allowedAdminConsoleOrgUUIDs`（API キーとトークンは許可したまま組織の設定を適用）。**修正**: 数千行の編集・上書きで固まる問題、worktree のセッションの終了が最長 10 分ハングする問題、HTTP MCP サーバーのツール表示が最長 25 秒遅れる問題、WebFetch がプロキシのページを見てドメインをブロック扱いにする問題、GitHub プラグインの `claude plugin update` が SSH 未設定で失敗する問題（HTTPS にフォールバック）、ステータスラインの `used_percentage` が auto-compact window を基準にするよう修正 |
| **2.1.335（2026-12-02 PT）** | **`claude mcp add --web`**（リモート MCP サーバーを claude.ai のコネクタとしてターミナルから追加。有料プラン）、`/model`・`/effort`・`/mcp`・`/advisor`・`/tui`・`/color` の引数の Tab 補完、全画面でファイルパスをクリックして横にファイルを表示、クラウドセッションがリポジトリの `.claude/skills` のプラグインと mod を読み込む、SSH 越しや表示のない Linux でも `/login` から組織のゲートウェイのサインインを IdP で完了、Linux デスクトップで `/desktop` と `claude --desktop`、**`/claude-api harness-audit`**（古いモデル向けに書かれたエージェントハーネスのコードを探し、修正案を diff で出す）、**`Interrupt` フックイベント**（ターンが中断されたとき。人・別セッション・システムのどれかも分かる）、**`/access`**（claude.ai アカウントが入っている Cyber Verification Program などの検証プログラムを表示）、mod の `session.start` フック内で `on()` を呼べる、`claude plugin list --json` に `requiredByOrganization`、Windows の managed 設定 `disableWindowsBashCommandSplit`（Pro・Max）。**変更**: **Enterprise Admin Console 管理の組織で「Allow local MCP servers」がオフのとき、管理者の許可リストにないローカル MCP サーバーを止める**、computer use の承認が 2 時間（クリップボードとシステムショートカットは 30 分）使わないと終わり、承認から最長 24 時間、macOS で computer use をオンにするとき警告つきの確認ダイアログ、`ssh.bitbucket.org` を Bitbucket Cloud として扱う、`/mcp enable`・`/mcp disable` を名前なしで実行すると MCP 画面が開く。**修正**: `/rewind`・`/diff`・`~/.claude.json` の既定値での置き換え・5 分の OAuth トークンの MCP サーバーで毎回更新する問題・Windows の長い Bash コマンドの切り詰めなど多数 |
| **2.1.334（2026-12-01 PT）** | **`/model` に検索ボックス**（モデルが 25 を超えるとき。名前とモデル ID で絞り込み）、**`/code-review` がフォルダ階層の REVIEW.md にも従う**（コミットした変更の上位フォルダにある REVIEW.md。2.1.333 のルート REVIEW.md の対応を拡張）、`/config` に **Auto-compact window** の行（`/autocompact` が決めるサイズを確認・変更）、**auto-compact のモデル別の自動設定が、現行の 1M モデルの大半で約 400K 付近になる**（段階展開。サードパーティープロバイダーかテレメトリーオフでは既に有効。`-p` と SDK も対象。1M に戻すときは `/autocompact` を使う）、Windows の Arm 機で `/desktop` と `claude --desktop`、`modelPricing` に `cacheWrite5m`・`cacheWrite1h`（Haiku 5.5 には `longPrompt`）と、gateway の `pricing.overrides` に `cache_write_5m`・`cache_write_1h`・`long_prompt`（旧キーも有効）、`claude gateway --config <file> --check config`（起動せずに設定を検査。不正な管理ポリシーは Postgres に接続する前に報告）、セルフホストランナーの `--health-host 127.0.0.1`、mod の pane が全画面で端末いっぱいに広がる `placement: "full"` と `Client` の `autoFocus`。**修正**: thinking をオフにできないモデルでの要求失敗（thinking の設定を外して再送するため、モデルが考える場合がある）、2.1.333 で Code Mode のサブエージェントが 10 分を超えるスクリプトで「Agent stalled」になる問題、Code Mode がスクリプトのツール呼び出しをコンテキストの大きさに数えて早期に compact する問題、応答が文章を書く前に出力トークン上限に達した後の不要な compact と誤った「Prompt is too long」、別リポジトリへ移った後や bare リポジトリで worktree が誤ったブランチから始まる問題、mTLS クライアント証明書のセッションが一時的な HTTP 400 のあとに期限切れの証明書へ切り替わる問題 |
| **2.1.333（2026-11-30 PT）** | **`/code-review` がリポジトリの既定ブランチにあるルートの REVIEW.md に従う**、**ワークフローの実行中のエージェントを 1 つだけ止める**（ほかは続行）、gateway の 429 に `error.details.error_code: spend_limit_reached`（ユーザーの利用上限に達したとき）、`/plugin` に **Built-in タブ**（組み込みプラグインをグループ別に表示し、組織の設定で固定されたものも示す）、`claude plugin validate` に **`Runs`** の一覧、`CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP=1`。**mod 向け API が大幅に拡充**（`$.session.messages`・`$.session.load`・`$.http.stream`・`$.fs.*` のファイル操作と compare-and-set・`$.model.stream`・`$.ui.render`・`claude_code.plugin_event` の OpenTelemetry 送信・`session.state` イベントなど）。**修正**: `git status` が非常に遅いとき最初のプロンプトやサブエージェントが最長 10 分待つ問題（30 秒後に続行）、大きなファイルや MCP の結果でトークン数の応答がなく 10 分以上止まる問題、GET ストリームのない HTTP MCP サーバーで最長 5 分止まる問題、Linux で大量のファイルが生成・削除されるとメモリが数 GB 増え CPU が 100% になる問題、`asyncRewake` フックが終了コード 2 を繰り返して Claude を無限に起こす問題（連続 8 回で停止）、`claude -p` の出力の末尾が失われる問題 |
| **2.1.332（2026-11-24 PT）** | **MCP サーバーのスキルを使えるように（beta）**（`/` メニューには `サーバー名:スキル名` の形で表示）、**`PreSkillShellCommand` フック**（スキルやコマンドの読み込み時に、その中のインラインシェルコマンドを拒否できる。2.1.331 以前では、この名前を含む設定ファイルを置くと起動時にダイアログが出る）、claude.ai アカウントで該当モデルなら起動ヘッダーに **Cyber Verification Program の区分**を表示、Bedrock Mantle・Agent Platform・Foundry で Sonnet 5 / 5.5 に移行したターミナルと VS Code のセッションは、モード未設定なら auto mode で開始（止めるには `disableAutoMode` を `"disable"` に）、OpenTelemetry に `assistant_response` イベント、音声入力のタップモードが無入力 60 秒または 10 分まで継続（従来は 15 秒・2 分）。**モデルの別名の変更**: Agent Platform と Foundry の `sonnet` は Sonnet 5.5、Foundry の `opus` は Opus 5.5、Bedrock Mantle の `sonnet` は Sonnet 5（Sonnet 5 を使えないアカウントはエラー）、Bedrock の `sonnet` は Sonnet 4.5 のまま、Foundry の既定モデルは Sonnet 5.5。`--model default` は、現在のモデルが使えないとき古いモデルへ下がる（auto mode では auto mode が受け付けるモデルまで）。`/schedule`・権限プロンプト・`/loop` の表記は「routine」から「cloud scheduled task」に変更（`/routines` は引き続き使える）。macOS の computer use は Esc でアクション間に停止でき、新しい macOS 安全規則で一部の操作が拒否される。**破壊的変更**: `computer-use` は computer use をオンにした Mac で予約済みのスキル名になり、同名のユーザースキル・コマンドは読み込まれなくなる、デスクトップの Code タブの OpenTelemetry の既定 `service.name` は `claude-code-desktop`、SendMessage 系の `tool_input` は `OTEL_LOG_ASSISTANT_RESPONSES=1` でなければ文字数のみ、セルフホストランナーの `CLAUDE_CODE_OAUTH_TOKEN` は `oat01-` に加えて `oat02-` で始まることがある（プロキシの規則とログのマスキングを要確認）、`awsCredentialExport` は 10 分でタイムアウト |
| **2.1.331（2026-11-23 PT）** | **Code Mode が Bedrock・Agent Platform・Foundry・Claude Platform on AWS のターミナルセッションで使える**、プラグインの manifest に **`optionalDependencies`**（依存プラグインは本体と一緒にインストールされ、個別に無効化・削除できる）、`claude doctor` に API 接続の項目（到達性と HTTP ステータス）、Claude apps gateway の `oidc.groups_jsonpath`、`claude_code.llm_request` のトレースに `gen_ai.*` 属性、`CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION`（圧縮した応答を途中で切るプロキシ向け）、`CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME=1`。**予告**: 2026-11-30 以降のリリースで、マネージドの `extraKnownMarketplaces` に入れたマーケットプレイスは既定で自動更新される（止めるには該当エントリに `"autoUpdate": false`）。Windows では `HKLM` のレジストリポリシーが `managed-settings.json` より優先される。`PermissionDenied` フックの `retry: true` は、ユーザーが求めた場合に限り Claude が拒否された呼び出しを繰り返せる意味に。**セキュリティ関連の修正**: 復元に失敗した後の rewind がファイルを削除しうる問題 |
| **2.1.330（2026-11-20 PT）** | **`/loop` と定期実行タスクが、セッションが続く限り最長 30 日（従来は 7 日）動く**（終了時期も表示。このバージョンより前に作ったタスクは 7 日で終了）、Anthropic の Enterprise 管理コンソールで管理する組織へのサインイン（`claude auth login` の後、組織の設定とクラウドプロバイダ・gateway を適用）、**easel**（依頼に応じて、また MCP のメトリクス結果の下にチャートを描く内蔵 mod。Pro・Max と、提供されている Team・Enterprise の macOS・Linux 向け。自動のチャートは `/config` で止められる）、`CLAUDE_CODE_FULL_SIGN_IN_LINK=1`、VS Code に `/fork`・`/workflows`、セルフホストランナーに `--start-dir` / `SELF_HOSTED_RUNNER_START_DIR`・`--hook-concurrency`（既定 4）。**`rm` の承認を拡大**: ルート・ホーム・最上位フォルダ・作業フォルダを指す `rm` の多くで承認が必要（誰も答えられない環境では拒否）。`deniedMcpServers` の名前指定は、その名前の claude.ai コネクタだけを隠す（URL 単位で止めるには正確な URL を deny）。`claude --teleport` は一部の環境で、ブランチ切り替えの git コマンドを実行せず表示する。`CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` で未知のモデル名にも完全なシステムプロンプト。2.1.329 で外した `max_tokens` 上限エラー時の自動リトライを元に戻した |
| **2.1.329（2026-11-19 PT）** | **`/tasks` が、そのセッションの定期実行タスク・`/loop` の wakeup・ゴール・会話の fork を一覧**（`x` で確認のうえ停止）、`/status` に「Marketplace auto-update」の行、`/mcp` にリモート HTTP MCP サーバーの JSON-RPC エラーを示す「Server message」、信頼ダイアログがフックの宣言場所を警告、**Code Mode が OpenTelemetry のイベントとメトリクスに対応**。**定期実行タスク**: 新しくサインインしたセッションでは、以前のバージョンで保存した定期実行タスクの多くを再度スケジュールし直す必要がある（そのセッション自身の `--resume` では動く）。Code Mode では、PreToolUse フックがエラーになってもスクリプトのツール呼び出しは拒否されない（拒否したいフックには `"onFailure": "block"`）、起動時にテレメトリ・非必須通信・機能フラグがオフでも起動する（管理者はマネージド設定で無効化できる）、256 MiB を超える読み取りは拒否。`/code-review` は対象を指定しないと、既定ブランチと比べてブランチ全体をレビューする。auto mode は `git status` の実行が減り、変更を破棄する git コマンドは作業ツリーの確認まで止まることがある。**セキュリティ関連の修正**: Linux の `/sandbox` が `allowUnixSockets` の項目を許可済みと表示していた問題（実際にはそのソケットは開かない）、削除したプラグインの MCP サーバーがヘッドレスセッションで接続されたままになる問題、macOS で Keychain の読み取りはできても書き込めない場合に繰り返しサインアウトされる問題 |
| **2.1.328（2026-11-18 PT）** | **auto mode が Bedrock・Agent Platform・Foundry・Claude apps gateway の Opus 4.6・Sonnet 4.6 でも使える**（権限モードを指定しない対話セッションは auto mode で開始。`disableAutoMode` で、開始とプラン mode・Bash プロンプトでの提示の両方を止められる）、`mcp_tool` フックでも `"onFailure": "block"`、`CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME`、`allowManagedModsOnly`、セルフホストランナーの `--repository-folder`、`sandbox.failIfUnavailable`。**`/code-review` は多くのモデルで、バグと CLAUDE.md 違反だけを報告**（再利用や整理には `/simplify`。指摘は Important・Pre-existing・Nit に分類され、各要約の末尾に修正案が付く）。Code Mode は UserPromptSubmit フックをスクリプトの出力に対して実行しなくなった（出力を伏せるには `updatedToolOutput` を使う PostToolUse フック）。サンドボックスが使えない場合は、`sandbox.failIfUnavailable` を設定していない限り、次のサンドボックス Bash コマンドを拒否し、そのセッションではサンドボックスをオフと表示する。`/bug` は送信前に確認。**セキュリティ関連の修正**: PermissionRequest フックがコマンドをサンドボックス除外のものに書き換えると、サンドボックス外で実行される問題 |
| **2.1.327（2026-11-17 PT）** | **`/install-github-app` がリポジトリを変更する前に確認**、**`claude mcp add-json <name> -`**（サーバーの JSON を標準入力から読み、トークンをコマンドラインに残さない。セッション内では使えない）、**`/status` に診断の一覧**（壊れたエージェント・スキル・コマンド・出力スタイルのファイル、キーバインドの誤り、使えないサンドボックス、無視された権限設定、一致しないフックの matcher）、`/config` に「他の設定で上書きされている」旨の注記、`attributionProject` 設定（gateway の `admin.billing_group_tag` 向けに、セッションの課金グループ名を指定）、`/tui classic`（全画面でないレンダラーの名前。`/tui default` も従来どおり）、gateway のヒントヘッダーに `x-claude-code-managed-settings-checksum`。**`ExitWorktree` は未保存の作業がありうる worktree を削除する前に確認**。修正は、Remote Control の worktree モードで停止すると実行中セッションの git 管理外ファイル（`.env` など）が消える問題、`claude mcp add` / `remove`（project スコープ）が `.mcp.json` の他のキーを消す問題、`/export` が確認なしで既存ファイルを上書きする問題、auto mode が `.\` で始まるスクリプト名の PowerShell 許可ルールを無視する問題、auto mode で Code Mode の2本目のスクリプトを実行すると確認・拒否が繰り返される問題、`--agents` で渡したエージェントがプラグインの読み込み後に失われる問題など。WebFetch は 2,000 文字を超える URL を権限確認の前に拒否 |
| **2.1.326（2026-11-16 PT）** | **agent teams が有効でも Code Mode を使えるように**（すでに Code Mode を有効にしていれば、チーム有効のセッションも Code Mode で開始）、`--allowedTools`・`--disallowedTools`・`--tools` に完全なルールに見えない項目があると起動時に警告、管理者が `managed-mcp.json` を追加して MCP サーバーの読み込みが止まった理由の表示、`/status` に「プロバイダや `DISABLE_TELEMETRY` などが機能を止めている」行、`OTEL_RESOURCE_INCLUDE_HOST`（OpenTelemetry のリソース属性に `host.name`・`host.id` を含める。既定はオフ）、Ctrl+O で隠れた起動時通知を表示。macOS・Linux・WSL の **Bash サンドボックスの保護を改善**し、**auto mode は、以前は実行されていた一部のシェルコマンドを止める**ように変更。Code Mode では、auto mode でインラインの `!` コマンドが承認を要するときにスキルやスラッシュコマンドが読み込めない問題などを修正 |
| **2.1.325（2026-11-13 PT）** | **zstd 圧縮されたレスポンスのデコードに関するセキュリティ問題を修正**。**サンドボックス化した Bash コマンドは既定で通常の権限フローに従う**ように変更（確認なしで動かし続けるには `sandbox.autoAllowBashIfSandboxed: true`。マネージド設定でサンドボックスを有効にしている組織は、最上位のマネージド設定に同じキーを置く）、**自分のプロジェクトでも信頼済みでもないリポジトリでは、読み取り専用の git コマンドも先に確認**（確認なしにするには `additionalDirectories` 設定ではなく `--add-dir` で指定）、**スケジュールタスクと `/loop` は、`allowed-tools` やフックを宣言したスキルの実行前に確認**（無人で動かすには `permissions.allow` に `Skill(name)`）、Desktop・IDE・SDK の「Always allow」は、保存すると同じコマンドが再び許可されるときだけルール単独を提示、追加ディレクトリの `.claude` 設定・スキル・エージェント・コマンド・フックへのサンドボックス書き込みを起動フォルダと同様に拒否、worktree 分離のセッションでは `git bisect run` などを拒否。Code Mode のスクリプトが `EnterWorktree` の worktree を無視する問題などを修正。なお **2.1.324 は npm に公開されましたが、CHANGELOG に項目がありません** |
| **2.1.323（2026-11-12 PT）** | **Code Mode（実験的・オプトイン）を追加**（Claude が JavaScript を書いてツールを呼ぶ。有効化は環境変数 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`。詳細は [Claude Code Auto Mode 完全ガイド](/mdTechKnowledge/blog/claude-code-auto-mode-guide/) の第5.14章）、`plugin.json` に **`engines["claude-code"]`**（対応する Claude Code のバージョン範囲の外ではプラグインのインストール・更新・読み込みをしない）、`claude plugin validate` が、プラグインの TypeScript フックモジュールの型検査と、mod の `engine.create` フックが加える・隠す・置き換える `$` の名前を検査、サードパーティ基盤の Claude Desktop 向けにマネージド設定の `CLAUDE_CODE_AUTO_MODE_MODEL`、モデルが利用クレジットを要するのにオフまたは使い切りのとき（停止・利用クレジットへ切り替え・アップグレード）のメニュー、`claude -p` と SDK でフックが長引くときの30秒ごとの進捗ハートビート、Artifact ツールの `.docx` アップロード、`CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES`・`CLAUDE_CODE_RESUME_HINT_COMMAND`、変数の値に `*` を含む Bash の許可ルール（例 `Bash(PORT=* npm run dev)`）の起動時警告。修正は、サンドボックス化したコマンドが Claude Code のファイルチェックポイントのコピーを読める問題、`--settings` や SDK の設定でサンドボックスをオンにしたのに検証に失敗すると `claude -p` や SDK が**サンドボックスなしで Bash を実行する問題**（起動時に停止して問題の設定名を示すように変更）、**auto mode が使えないとき、より緩いモードで始まる問題**（Manual モードで始まるように変更） |
| **2.1.322（2026-11-09 PT）** | Vertex の global・us・eu リージョンで **fast mode に対応**（Vertex が拒否した場合は標準速度にフォールバック）。なお **2.1.320 は npm に公開されていない**（2.1.319 の次は 2.1.321） |
| **2.1.321（2026-11-09 PT）** | **Claude Fable 5.2（`claude-fable-5-2`）を追加し、Fable の既定モデルに**（1M コンテキスト、入力 $8 / 出力 $40 per MTok、キャッシュ読み取り $0.20）。保存済みの Fable 5.1 の選択は `fable` へ移行（Pro・Max は即時、Team・Enterprise は組織が許可した時点。戻すには `/model claude-fable-5-1`）、`claude remote-control` に `--settings <file>` を追加（起動する全セッションに設定ファイルを適用）、**セキュリティ関連の修正**（MCP の OAuth 要求がリダイレクト先の別ホストへリフレッシュトークンなどの秘密を送る問題、読み取り専用の Bash コマンドがサンドボックス外で確認なしに実行される問題、Bash の権限チェックが誤ったフォルダで書き込みを判定して確認しない問題、ディレクトリへの `cp`・`mv` が書き込むファイルに deny ルールや保護ファイルの確認が効かない問題）、fast mode の高速側が混雑・失敗した場合に、**まず同じモデルの標準速度を試す**よう修正、mod の `$.tool.call`・`$.mcp.call` は権限プロンプトを出さない（deny ルールと組織ポリシーは有効）、Claude が書く mod は auto・bypass モードで確認なしに有効化、アカウントのメール確認は「メールを含み User-Agent を指定するシェルコマンド」のみ拒否に絞った、Claude apps gateway の `policy_mode: layered` で管理 MCP サーバーが全ポリシー分加算、ネットワークパス（UNC・WSL・`/net`）での `NotebookEdit`・Edit の誤動作を修正、「Upgrade to Max」を「Upgrade to Max or Ultra」に変更（Ultra を Pro・Max と並記）、`claude install` を2〜4秒高速化 |
| **2.1.319（2026-11-05 PT）** | **auto mode の変更**: テレメトリや機能フラグを切っている場合（LLM gateway 経由を含む）、サーバーが確認できない呼び出しは確認または拒否され、内蔵分類器へのフォールバックはなくなった（従来動作は `CLAUDE_CODE_AUTO_MODE_SERVER=0`。Bedrock・Vertex・Foundry は変更なし）。gateway 経由で `CLAUDE_CODE_AUTO_MODE_SERVER=1` を使えば `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` 設定下でもサーバー側チェックが有効。プロジェクトの設定ファイルやプラグインが、外部で切った auto mode のサーバー側チェックを再び有効にすることはできなくなった、**MCP タスクのターミナル対応**（MCP サーバーがツール呼び出しをタスクとして実行すると、すぐバックグラウンドへ移し、完了時に結果を Claude に伝える。待ちたい場合は `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`、機能ごと止めるなら `CLAUDE_CODE_DISABLE_MCP_TASKS=1`）、**`permissions.denyInsteadOfPrompting`**（許可プロンプト待ちになる呼び出しを拒否してターンを続行。ターミナル・サブエージェント・チームメイトが対象）、`/claude-api latency-optimize`（API コードの待ち時間の原因を探し、eval で高速な設定を試す）、`CLAUDE_CODE_DISABLE_FEATURE_FLAGS`（テレメトリを止めずに機能フラグの取得だけ止める）、gateway 経由で支出上限がない開発者向けに `/usage` へ今日・今週・今月の支出、Claude apps gateway に `admin.pooled_conflict_rule`・`admin.pooled_priority_order`（複数グループ所属時に先に払うグループ予算を指定）・`login_notice`・`CLAUDE_GATEWAY_LOG_FORMAT=json`、11月10日の Claude Desktop 変更に先立つ起動時警告（`desktopHome` 未設定で `coworkTabEnabled: false` などに頼るポリシー）、claude.ai のログインが切れて `ant auth login` のサインインで続行し、Claude Console 組織に課金される場合の警告と起動時表示、`/tasks` に完了済みサブエージェントの「Earlier in this session」行、自走型 `/loop` は再スケジュールなしでターンが終わると終了（従来動作は `CLAUDE_CODE_LOOP_KEEPALIVE=1`）、**セキュリティ関連の修正**（細工した環境変数プレフィックスによる Bash 権限チェックの回避、worktree 作成時のサンドボックス脱出、accept-edits・auto mode で `sed` が権限チェックを飛ばす問題、`/rewind` がディレクトリのシンボリックリンク経由でファイルを復元・削除しうる問題、引用符付きの語を含む Bash の deny・ask ルールの見落とし）、`claude -p` が auto mode で安全確認なしに拒否された場合に終了コード 1 を返すよう修正、`--trust-workspace false` のセルフホストランナーがリポジトリの設定ファイルのフックも止めるよう修正、Claude in Chrome の built-in ツールから `shortcuts_list`・`shortcuts_execute` を削除 |
| **2.1.318（2026-11-03 PT）** | mod の `$.model.fork` に **`effort` オプション**（短い副作業だけ `low` で実行。結果に送信した effort を表示）、**サインイン期限の表示**（`claude auth status` に `loginExpiresAt`、`claude -p` の JSON に `credential_expires_at`、期限10日前から `claude -p` のテキスト出力に stderr で警告）、Claude apps gateway の `mantle` upstream に `assume_role`（別 AWS アカウントのロール、開発者別の AWS コスト配賦）、**`deniedMcpServers` の URL 指定が Anthropic 提供サーバーや、クラウドセッション・Self-Hosted Runner のコネクタにも効くように変更**、IDE のターミナルから起動しても IDE 拡張を自動でインストール・更新しなくなった（`/ide` か拡張ビューで導入）、バックグラウンドのサブエージェントが実行するシェルコマンドを3分で自動的にバックグラウンドへ移し、プロンプトキャッシュ切れを防止、クラウドセッションを「リポジトリなし」で開始可能に、`--continue` が以前の会話を失う問題（2.1.314 の回帰）を修正、共有ネットワークのホームディレクトリで `~/.claude.json`・設定・ログイン情報が消えたり空になったりしにくく改善、アイドルコンパクションが要約でない応答で会話を置き換える問題を修正、Dynamic Workflows が利用上限後の再開で完了済みエージェントを再実行する問題を修正、`NODE_EXTRA_CA_CERTS` が空・不正だと全接続が失敗する問題を修正、2.1.288 で入れた「2.1.286 以前に始めた会話の再開時に思考を保持する」修正を削除 |
| **2.1.317（2026-11-02 PT）** | **Web・シェルのツール呼び出しがアカウントのメールアドレスをネットワークへ送る前に確認**、`/schedule` で頼んでいないコネクタが新しいクラウドのスケジュールタスクに付いたときに警告、OTel のメトリクス・イベント・スパンに `anthropic.plan`・`anthropic.seat_type`・`anthropic.provider`・`anthropic.custom_base_url`、Claude apps gateway の管理 API に **コストレポート `GET /v1/organizations/analytics/cost`**（期間内の支出を合計・開発者別・日別・IdP グループ別に取得）、Agent SDK のフックコールバックに `onFailure: "block"`、Self-Hosted Runner 用の `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID`、**メイン会話と別モデルのサブエージェント・チームメイトは、そのモデルの保存済み effort か既定値を使う**（セッションの effort を継承しない）、実行中のバックグラウンドエージェントへの `SendMessage` が早く届く（実行中のコマンドを止めずにバックグラウンドへ移す）、**Read ツールの「前回の Read から変更なし」スタブを廃止**（再読み込みで内容を返す）、Grep/Glob が時間切れの部分結果を完全な結果として扱う問題を修正、デスクトップアプリでプロジェクト/ローカルの MCP サーバーが初回ターン後に切断される問題を修正、プロンプトの入力を消すための Ctrl+C で実行中のバックグラウンドエージェントがすべて止まる問題を修正、自分の Artifact が200件以上あると `/artifacts` の共有一覧が空になる問題を修正、Windows で一部ボリュームの全ツール呼び出しが拒否される問題と、scratchpad などの一時パスがプロジェクトのパス長に応じて伸びて260文字制限に当たる問題を修正 |
| **2.1.316（2026-10-30 PT）** | **`CLAUDE_CODE_SUBAGENT_EFFORT`**（他に指定がないときサブエージェントが使う effort。従来はセッションの値を継承）、**`CLAUDE_CODE_DISABLE_ULTRATHINK`**（`ultrathink` キーワードを無効化）、**Opus 4.8 の fast mode を 2026-10-30 付で非推奨化**（2026-11-30 に廃止。廃止後は通常の Opus 4.8 に切り替わらずエラーになるため Opus 5.5 へ移行）、Claude apps gateway にグループ共有の月次予算 **`pooled_budget`**・複数ポリシーを重ねて適用する **`managed.policy_mode: layered`**・Bedrock guardrail 用の `guardrail.input_tagging`、Team/Enterprise のサーバー管理設定を承認プロンプトなしで適用（検証できない保存コピーは拒否）、`--restricted` セッションが Read 許可ルールの範囲で作業ディレクトリ外のファイルをアップロードした問題の修正、gateway が要求内の全モデルを `availableModels`/`deniedModels` で検査しなかった問題の修正、VS Code で `ultrathink` が xhigh 実行に、クラウドセッションに MCP のフォーム入力カード、Code Review 分析ページに重大度別の指摘カード |
| **2.1.315** | 公式 CHANGELOG に記載なし（npm では 2026-10-30 に公開） |
| **2.1.314（2026-10-29 PT）** | **`permissions.blockWritesOutsideWorkingDirectories`**（どの権限モードでも Write/Edit/NotebookEdit が作業ディレクトリ外を拒否）、**VS Code と Desktop の Code タブにアイドルコンパクション**（200K トークン超で放置した会話を要約し、キャッシュ切れ後の次のメッセージで使う）、Claude apps gateway の upstream に IdP グループで振り分ける `groups` と `guardrail_trace`、管理者が effort に上限を設けた組織で「Invalid effort level」が続く問題を修正（effort を下げて再試行）、`claude -p` が起動失敗時に終了コード0・出力なしで終わる問題を修正（エラー表示して1で終了）、Foundry で既定モデルのデプロイがない場合に同系統の旧モデルへフォールバック、PreCompact フックの出力を1件1万文字で打ち切り、「上限で自動継続」が3回を超えて続く問題の修正、Monitor ツールが起動するシェルコマンドにも Bash 向けフックが適用、クラウドのスケジュールタスクが claude.ai で有効化したプラグインを読み込む、セットアップスクリプトが失敗してもクラウドセッションを開始 |
| **2.1.313** | 欠番（npm・CHANGELOG とも記載なし） |
| **2.1.312** | Claude apps gateway に **`oidc.user_id_claim`**（`sub` 以外の id_token クレーム、たとえば Microsoft Entra ID の `oid` で利用者を識別）、フルスクリーンで「to send now」ヒントのクリック送信、**`claude_code.safety_event` の OpenTelemetry イベント送信を停止**（v2.1.307 で追加したものを取りやめ）、prompt/agent フックは**セッションあたり同時最大24件**（待機が長いものは別に最大12件）、サブエージェントの `autoCompactWindow` が `CLAUDE_CODE_AUTO_COMPACT_WINDOW` の窓を**下げる**ように変更（上げはしない）、Bedrock/Vertex/Foundry/Mantle で未知のモデル名（カスタムデプロイ名・推論プロファイル ARN）に短い system prompt を使う変更（`CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` で従来どおり）、フラグされたメッセージ後の自動モデル切り替えが未知のモデル名にも適用（`CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` で無効化）、利用上限の表記を「session limit」から「**5-hour limit**」へ、Code Review が遅れて届いた push イベントでも最新コミットをレビューするよう修正 |
| **2.1.311** | **`ultrathink` が Opus 5.5・Sonnet 5.5・Haiku 5.5・Fable 5.1（Anthropic API 経由）で xhigh effort で実行**（Claude の作業中に入力するとそのターンの残りが引き上げられる。キーワードが effort を上げられる場所だけで虹色表示）、標準コンテキストのセッションが 200K 超で「Usage credits required for 1M context」と止まる問題を修正（コンパクションして続行）、`--hold-idle-file` と `--max-hold-min`（self-hosted-runner）、Bedrock/Mantle/Vertex/Foundry で署名付きモデル設定を downloads.claude.ai から読み込む変更（`CLAUDE_CODE_MODEL_CATALOG=off` で無効化）、API が再試行不可とした要求を再試行して数分（無人リトライモードでは無期限）止まる問題を修正、コンパクション時に要約がない返答なら一度だけ再要求、`DISABLE_COMPACT` は設定ファイル・mod から「オフにする」方向のみ可能に、Pro/Max の起動時間短縮、Claude Tag の分析に Skills ビュー |
| **2.1.310** | **Bedrock/Vertex/Foundry、およびテレメトリや非必須通信を無効にした環境でも Monitor ツールとプラグインの monitors を利用可**（長い前景 sleep もブロック）、`effort-2025-11-24` ベータ値や会話途中の system メッセージを拒否するゲートウェイで再試行する修正、"Prompt is too long" 後のコンパクションが base64/SVG などの密なテキストで保持しすぎる問題の修正、Linux の `/sandbox` が Ubuntu の AppArmor によるユーザー名前空間の制限を案内、Windows で Git Bash が無い場合に PreToolUse/PermissionRequest フックが素通りする問題の修正、**クラウドセッションと Remote Control の権限を Enterprise のカスタムロールに追加**（Owner がロール単位でアクセスを制御） |
| **2.1.309** | **サンドボックス/権限チェックの修正を多数**（サンドボックス内のBashがシェル起動ファイルをサンドボックス外で実行していた問題、サンドボックス化されたコマンドや自動承認された編集が`--mcp-config`で渡したMCP設定ファイルを書き換えられた問題、Bashの権限チェックが一部の複合コマンド・リダイレクトで誤って信頼していた問題など）、**`claude ultrareview`がワークスペースのtrustを要求**（スクリプトでは`--trust-workspace`か`CLAUDE_CODE_DISABLE_ULTRAREVIEW_TRUST_CHECK=1`）、`/claude-api`スキルがManaged Agentsのサブエージェントチームを`coordinator`ではなく**`multiagent_20261001`（dynamic workflows既定ON）**で組むように変更、`sed -i`を標準のBash承認プロンプトに変更（`/rewind`では復元されない）、Desktop/VS Codeのbypass permissionsモードで危険な`rm`/`rmdir`を即時拒否+書き換えヒントに変更 |
| **2.1.308** | バグ修正と信頼性の改善 |
| **2.1.307** | **`/claude-api api-version`**（Claude APIコードをAPI version `2026-10-21`へ移行）、**`claude_code.safety_event`のOpenTelemetryイベント**（権限ルール・auto mode・安全チェック・フック・サンドボックスが止めた/確認した/差し戻したツール呼び出しごと）、**Code Reviewに`@claude review stop`（`off`/`pause`も可）**を追加、fork subagentsを同時に起動したとき各forkへ自分の担当を伝えるよう改善、HTTP MCPのツール呼び出しは接続が途中で切れても読み取り専用/冪等なものだけ再送、解析不能なツール呼び出しは最大2回リトライしてからターンを終了 |
| **2.1.306** | クラウドセッション内の`claude -p`が"Not logged in"になる問題の修正、MCPツールが多いセッションでAPIエラーが「prompt is too long」に置き換わり不要なコンパクションが走る問題の修正 |
| **2.1.305** | **`sandbox.allowNestedUserNamespaces`**（Linuxのサンドボックス内でuser namespaceを作れるようにする。Chromiumやrootless podman向け。サンドボックスのファイル保護を回避できる点に注意）、**`CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS`**（無人リトライモードが、リセット前に解除された利用上限を検知）、Workflow resumeが完了済みの`pipeline()`/`parallel()`エージェントを再実行せずjournalから返すよう修正、`allowedMcpServers`が`managed-mcp.json`のstdioサーバー（`env`だけに`${VAR}`を使うもの）を絞り込まなくなる変更、Code Reviewの再レビューが未解決のブロッキング指摘が残る間はLGTMで始まらないよう変更 |
| **2.1.304** | **Code Reviewにレビューレベル**（Owner が組織に対して Quick / Standard（既定）/ Deep を選び、リポジトリごとに個別設定も可能）、Code Review管理設定に**GitHub組織の全リポジトリ（後から追加したものを含む）をまとめてレビュー対象にするオプション**、**`/auto-mode-setup`**（プロジェクトと最近のセッションを読んでauto modeに環境を学習させるガイド付きセットアップ。Bedrock/Vertex/Foundry/Claude apps gateway/テレメトリ無効のセッションでも利用可）、**`/claude-api managed-agents-secure`**（Managed Agentsのエージェント設定をAnthropic公開のセキュリティガイドと照合。変更は加えない）、mod の`tool.check`に**`decider: "person"`**（許可/不許可を権限ダイアログかホストのコールバックだけに限定）と`e.isReadOnly`、Pro/Maxで非アクティブな会話を再開すると5時間利用上限を大きく消費する場合の警告、Opus 5.5の`/fast`ダイアログから「(research preview)」表記を削除 |
| **2.1.303** | バグ修正と信頼性の改善 |
| **2.1.302** | **`CLAUDE_CODE_AUTO_MODE_MODEL`追加**（クライアント側auto modeクラシファイアが使うモデルを選べる。サーバー側auto modeのモデルは変わらない）、`/config`に**`Idle compaction`の行**を追加（アイドルコンパクションのオン/オフ。通知にも止め方を表示）、**`/design-sync`と`/design-login`に「スタンドアロン版Claude Design（claude.ai/design）は2026年12月14日までに終了する」という通知**を追加、auto modeのサーバー側クラシファイアで会話が長すぎて安全確認できない場合に、ツール呼び出しを全拒否せず会話を圧縮するよう改善、MCPサーバーがプロトコル2026-07-28を交渉しつつ`resultType`・`ttlMs`・`cacheScope`を省略するとツールが出ない/全呼び出しが失敗する問題を修正、`claude -p`・Agent SDKでパーミッションモード未指定のとき、サードパーティープロバイダー・テレメトリー無効・新規インストールの場合は`default`モードで開始するよう変更、forkサブエージェント（`subagent_type: "fork"`）を`claude -p`・Agent SDK・デスクトップアプリ・VS Codeでも既定ON（`CLAUDE_CODE_FORK_SUBAGENT=0`で無効）、promptフックとagentフックは同一イベントで同時に12件までに制限、Readツールが巨大な画像をまるごとメモリに読む問題を修正（128MB超は拒否）、多数のバグ修正・改善 |
| **2.1.301** | **`CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS`追加**（無人リトライモードが、リセットまで遠い利用上限では待たずにリクエストを終了）、vimモードに**`%`モーション**（対応する括弧へジャンプ）、modの`Input`に`rows`（複数行入力）、OpenTelemetryの`tool_decision`イベントに**`classifier_verdict`・`permission_mode`・`classifier_category`**を追加（auto modeのクラシファイア判定と権限ルールの判定を区別できる）、`claude-api`スキルにOpenTelemetryトレースの案内を追加、`fable`/`best`エイリアスが最新Fableを組織で使えない場合に1つ前のFableへ再試行するよう修正、モデル切替で小さいコンテキストのモデルへ移るとき、以前のモデルが先に要約する改善、[VSCode]数式（LaTeX）レンダリングを追加、多数のバグ修正 |
| **2.1.300** | modに**`virtualText`**（プロンプト欄に表示するだけで下書き・送信文に入らないテキスト）・**`prompt.change`フック**・**`agent.spawn`でワークフローエージェントの`prompt`と`model`を書き換え可能に**（従来は拒否のみ）・`$.ui.view({ agentId })`を追加、OpenTelemetryの`api_request`イベントに`cache_creation_5m_tokens`・`cache_creation_1h_tokens`（キャッシュ書き込みを寿命別に分割）とGenAIセマンティック規約の属性を追加、Claude Platform on AWSで`/advisor`に対応、api.anthropic.comへの大きなリクエストをgzip圧縮（`CLAUDE_CODE_GZIP_REQUEST_BODIES=0`で無効化）、ローカルのセッショントランスクリプトに各APIリクエストのシステムプロンプト・ツール・パラメーターを記録するよう変更、`claude remote-control`の`--sandbox`/`--no-sandbox`フラグを削除（指定するとエラー終了）、[Claude Tag]Slack Connectチャンネル対応、[Code Review]プライベートなGitHub組織メンバーの`@claude review`を処理するよう修正、多数のバグ修正 |
| **2.1.299** | **アイドルコンパクション**（200Kトークン以上の会話が約54分アイドルだと、1時間のプロンプトキャッシュが切れる前に自動で圧縮し、次の発言での全量再処理を避ける。最低トークン数は`CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`、`"idleCompaction": false`で無効化。v2.1.290以降が必要）、**`CLAUDE_CODE_DISABLE_FILE_MENTIONS`追加**（`@`で指定したファイルの内容ではなくパスだけをClaudeに渡し、ファイルツールで読ませる）、エージェントビューで`/effort`・`/fast`が新規セッションの初期値を設定でき、素の`/model`・`/effort`・`/fast`はピッカーを開く、`/usage`に最大effort・ワークフロー・常時コンテキスト・大きなツール結果の警告を追加、`claude plugin eval`に`--disallow-tools`を追加、Claude Desktopのattributionブロックを`CLAUDE_CODE_ATTRIBUTION_HEADER=0`で無効化可能に、カスタム`ANTHROPIC_BASE_URL`経由のストリームの無通信タイムアウトを180秒から300秒へ延長、MCPサーバー名が`constructor`/`prototype`だと接続されない問題を修正、サンドボックスのコマンドが`--plugin-dir`フォルダへ書き込める問題を修正、多数のバグ修正 |
| **2.1.296** | **`CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL`追加**（Workflowの全エージェントを1つのモデルで実行し、それ以外のサブエージェントは各自のモデルのまま）、**サブエージェントのフロントマターと`--agents`定義に`autoCompactWindow`追加**（メイン会話より早くオートコンパクトさせられる）、**Readツールに`allow_large`オプション追加**（通常のサイズ上限を超えるテキストファイルを、全体が必要でコンテキストに余裕があるときに1回で読める）、`CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS`追加（529 overloadedリトライのバックオフ最大待ち時間を延長可能に）、Claude apps gatewayの`managed.policies[]`に`code`キーを追加（`cli`と同じ設定をClaude DesktopのCodeタブにも適用）、`/plugin`で同名の別プラグインがあるためフックが除外されたプラグインに注記を表示、Haiku 5.5などadaptive thinking専用モデルのトークン数カウントがゲートウェイ経由で失敗する問題を修正、管理設定の`PreToolUse`フックが`"continue": false`で拒否してもターンが終わらない問題を修正、`BASH_ARGV0`を代入して使うコマンドが自動承認されていた問題を修正（承認を求めるように）、Windows-1252・Shift-JIS・GBKなどUTF-8でないファイルをEdit/NotebookEditすると非ASCII文字がすべて置換される問題を修正（このような編集は拒否される）、`/code-review`がクラウドセッション等で生のJSON配列で終わる問題を修正（番号付きリストで表示）、多数のバグ修正・改善 |
| **2.1.295（2026-10-08 PT）** | **command/HTTPフックに`onFailure: "block"`追加**（フックが起動できない・タイムアウト・想定外の終了コードの場合に、素通しせず操作をブロック）、Program Status Protocol（OSC 7501）対応（対応ターミナルがClaude Codeの「作業中／入力待ち／完了」を表示可能に）、modに`$.ui.notify`（ネイティブ通知）を追加、`CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS`追加（無人リトライモードが429/529を待つ上限）、Claude apps gatewayの各上流に`models`リスト・`timeouts.upstream_ttfb_ms`・監査イベントの`upstream_request_id`を追加、ユーザー設定での`forceLoginMethod: "gateway"`対応、`claude plugin validate`にREADMEのインストール行が無い場合の助言を追加、`[1m]`モデルでゲートウェイ・Bedrock・Vertex・Foundryがcontext-1mベータを拒否した際に全リクエストが失敗する問題を修正（ベータ無しで再送）、`claude -p`のテキスト出力がバックグラウンド作業で始まった別ターンにより前の応答を欠く問題を修正、リモートMCPサーバーが15秒超の障害後に切断されたままになる問題を修正、多数のバグ修正・改善 |
| **2.1.294（2026-10-07 PT）** | 「〜をブロックする」のような**指示文で書かれた`prompt`・`agent`フックがブロックすべきものを許可していた問題を修正**、Stop・SubagentStopの指示文型`prompt`フック（例:「ビルドが壊れていれば続行」）の判定を改善し、Claudeが早期に止まりにくくなるよう調整 |
| **2.1.293（2026-10-07 PT）** | **Claude Haiku 5.5（`claude-haiku-5-5`）追加**（Anthropic APIの既定Haikuに。1Mコンテキスト、$0.10/$0.50 per MTok、100K超のプロンプトは$0.50/$2.50）、modの`$.tool.register`に`isDeferred`追加（`false`でツール検索の背後ではなく最初からプロンプトにスキーマを掲載）、HTTP MCP接続が送信済みリクエストを閉じるまで保持し続けるメモリリークを修正、`/ultrareview`のアップロードが一部のリポジトリ（別チェックアウト内のリポジトリ等）を誤って拒否する問題とsplit-indexファイルに関する案内を修正、2.1.281のauto mode拒否メッセージ変更と2.1.290のクラウドセッション休止復帰修正をリバート、Team/Enterpriseの起動改善、Claude Tag・Code Review関連の修正、多数のバグ修正・改善 |
| **2.1.292（2026-10-06 PT）** | **`claude plugin install --marketplace <source>`追加**（必要ならマーケットプレイスを追加し、`marketplace add`と同じポリシー検査のうえでそこからプラグインをインストール）、**Agentツールに`effort`パラメータ追加**（サブエージェントを指定のeffortで実行）、modに`prompt.autocomplete`イベント・`$.model.complete`のプロンプトキャッシュ（ブロックに`cache: true`）を追加、`agent.spawn`modフックがworkflowエージェントも扱えるように、**ローカル（stdio）MCPサーバーがプロトコル2026-07-28を既定で交渉**（`MCP_PROTOCOL_NEGOTIATION=legacy`でオプトアウト）、Artifactツールの一覧を200件まで拡張、ルーティン実行がプライベートアーティファクトを確認なしで公開するよう変更、`claude plugin test`内の失敗した`expect`をテスト失敗として扱うよう変更、エージェント名を最大256文字に制限、**セキュリティ修正**: PreToolUseフック承認とauto modeがネットワーク（UNC）パスのファイル読み取りで権限プロンプトを迂回していた問題を修正、Windowsの8.3短縮名等でホームフォルダ・ドライブへの`rm -rf`が検知されない問題を修正、`NO_PROXY`がClaude Code自身のAPIリクエストで無視される問題を修正、MCPツール名が128文字超だと全リクエストが失敗する問題を修正、256KB超の@メンションテキストが黙って除外される問題を修正（サイズを伝え分割読み取りを促す）、多数のバグ修正・改善 |
| **2.1.291（2026-10-05 PT）** | リグレッション修正2件: **2.1.290でクラウドセッションが権限プロンプトへの回答を落とすことがある問題**、**2.1.288で終了時にセッション末尾のメッセージが失われることがある問題** |
| **2.1.290（2026-10-05 PT）** | modの`turn.step`フック結果に**`serverToolUses`追加**（アドバイザー等、API側が実行したツール呼び出し）、プラグインフックの`tool.check`イベントに**`agentId`**（サブエージェントの権限確認とメインセッションの区別）と**`ceiling`**（組織が要求する承認レベル）を追加、`claude plugin validate`にゲーティングフックの`.catch`有無の一覧（`--json`では`gatingHooks`）を追加、Claude apps gatewayのサインイン承認ページに**Denyボタン**追加、**`claude attach <name>`・`claude logs <name>`がセッション名の一部指定に対応**、**`/claude-api managed-agents-onboard`追加**（`ant apply`ファイルとして説明されるManaged Agentsパターンや`deep-researcher`等のConsoleクイックスタートテンプレートを`ant` CLIで構築）、管理設定ファイルが管理フォルダ外へのリンクの場合の警告と、`/status`・doctorでサンドボックスのallowRead・許可ドメイン設定が管理設定に無視される場合の警告を追加、WebFetchが100,000文字超のテキストを黙って切り捨てていた問題を修正（未読量を表示し`offset`で続きを読める）、数百枚の画像を含む長いセッションが「Request rejected as unprocessable」で詰まる問題を修正、`/rewind`にClaudeの作業中に送ったプロンプトが載らない問題を修正、compaction後の再開でスケジュールタスク（`/loop`・リマインダー）が失われる問題を修正、プラン modeでauto modeの分類器がサーバー指定のask方針を持つ非読み取り専用コネクタツールを承認していた問題を修正、`/ultrareview`がWindowsで未コミット変更を警告なく落とす問題などを修正、多数のバグ修正・改善 |
| **2.1.289（2026-10-03 PT）** | **modに`agent.spawn`（チームメイト向け）追加**（プラグインフックイベント全体で単一のエージェントID）、**`$.agent.list()`にidle・waiting状態を追加**、ユーザーインストールmodの承認が、管理対象マシンでのcompoundシェルコマンド内のdeny/askルールを上書きしていた問題を修正、`<script>`タグが多数閉じられていない短いコードブロックや深くネストした`${`置換でターミナルがフリーズする問題を修正、シンボリックリンク経由で@メンション・変更・IDE選択されたファイルにReadのdenyルールが適用されない問題を修正、環境変数プレフィックス付きコマンド（例: `TZ="$HOME" rm -rf build`）がサンドボックスauto-allow時にBashのdeny/askルールをすり抜ける問題を修正、公開アーティファクトページが閉じられていない`<script>`タグでブラウザタブをフリーズ・クラッシュさせる問題を修正、プラグインコードペインでの大きなファイル表示の高速化、modの描画失敗まわりの多数の安定化修正 |
| **2.1.288（2026-10-02 PT）** | **`$.ui.selection()`追加**（modsがフルスクリーンモードで最後に選択したテキスト・該当トランスクリプト行を取得可能に）、**`/code-review`に`--max-findings <n>\|all`フラグ追加**（報告する発見件数の上限を任意設定）、エージェントビューに**Ctrl+Fセッション検索**・**Alt+↑/↓でのグループ間ジャンプ**を追加、GitHub CLI未導入のクラウドセッション向け組み込み`gh api`ツール追加、Ctrl+Cでクリアしたプロンプトを↑キーで復元する機能追加、**重大バグ修正**: 非対話セッション・サブエージェントの応答途中でAPIタイムアウトが起きた際、最初からやり直さず部分レスポンスから継続するよう修正、**重大バグ修正**: 長い会話のauto-compaction中に発生していた「Prompt is too long」エラーを修正（直近の会話履歴を減らしてリトライ）、`--resume`時にコンパクションのファイル・コンテキストが消える問題を修正、`CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS`環境変数追加（Mantle/ゲートウェイでのstructured outputs失敗に対処）、**危険な`rm`コマンドの安全チェックが失われていた問題を修正**、auto modeの改善（長い会話でツール呼び出し毎に確認する代わりに自動コンパクション）、多数のバグ修正・改善 |
| **2.1.287（2026-10-01 PT）** | **Claude Mods追加**（プラグインがClaude Codeのより深い動作を変更できる新サブシステム）、**組み込みMod「You Should Know」追加**（`/plugin enable cc-plugin-you-should-know@builtin`で有効化。見落としがちな問題を監視するサイドエージェント）、Bedrock/Vertex/Foundry/Claude apps gatewayでOpus 5.5・Sonnet 5.5の**1Mコンテキストをデフォルト化**、MCPサーバー（2025-11-25プロトコル）からのURLプロンプトサポート追加、エージェントビューに`n:<text>`でのセッション名フィルタ追加、OpenTelemetryの`user_prompt`イベントに`prompt_text`追加、Windows起動時にシェルツールの競合を警告、多数のバグ修正・改善（Remote Controlセッション・フック・MCP認証・モデル切替関連、権限プロンプトのスタッキング・スクリーンリーダー・プラグインマーケットプレイス関連） |
| **2.1.286（2026-09-30 PT）** | **権限プロンプトに件数表示追加**（スタックしたプロンプトに「2 of 5」等の件数を表示）、フルスクリーンモードの「N more」行へのマウスサポート追加、多数のバグ修正・改善（ログイン・資格情報処理のプロセス同期問題・クラウドセッション履歴読み込み・Remote Controlの利用可否判定・フォールバックモデルのリトライ機構・MCPツールの利用可否とツール呼び出し結果処理・メッセージ配信通知とセッショントランスクリプト・アーティファクトデータベースとプラグイン管理関連） |
| **2.1.285（2026-09-29 PT）** | **`CLAUDE_CODE_DISABLE_WEB_FETCH`環境変数追加**（WebFetchツールの無効化）、**`claude --desktop`コマンド追加**（Claude Desktopアプリをカレントディレクトリ・該当セッションで開く）、**`claude plugin configure <plugin>`追加**（プラグインオプションの表示・保存）、プラグインインストール設定に`.mcpb`形式MCPサーバー設定の構文追加、**`allowedProviders`マネージド設定追加**（利用可能なAPIプロバイダーを制限）、多数のバグ修正・改善（サブエージェントのfork・モデル切替・Remote Controlメッセージ処理関連、MCPサーバー設定・認証関連、セッション履歴・アーティファクトデータベース関連、プラグインのインストール・アンインストール関連） |
| **2.1.284（2026-09-28 PT）** | **Claude Sonnet 5.5（`claude-sonnet-5-5`）追加**（Anthropic APIの既定Sonnetに。1Mコンテキスト、$2/$10 per MTok、キャッシュ読取$0.20/MTok）、**権限モード未設定時はauto modeで開始するよう変更**（ターミナル・VS Codeの対話セッションで、全プラン・全プロバイダが対象。`permissions.defaultMode`を設定していればそちらが優先）、**Ultracodeを`/effort`内の独立したトグルに変更**（Tab、または`/effort ultracode [on\|off]`。xhigh effortを強制しなくなり、どのeffortレベルでもオンのまま維持）、auto modeの作業ディレクトリ外の読み取り確認に「Yes, but ask again next time」を追加（その1回だけ許可し、以後も確認を続ける）、Claude apps gatewayの支出上限を`/usage`とステータスラインに金額で表示（例「$271.40 / $500.00 spent this month」。`rate_limits.spend_limit`に`used_usd`・`limit_usd`・`period`を追加）、`/mcp reconnect all`追加（接続失敗・要認証のMCPサーバーを一括で再接続）、`/effort`スライダー用のキーバインド操作（`effortSlider:decreaseEffort`/`increaseEffort`/`toggleUltracode`）を追加、Sonnetのsafeguardがメッセージを検知した際の通知に理由と編集・再試行の選択肢を表示、多数のバグ修正・改善（圧縮後も「Prompt is too long」が続く問題・応答ストリーム破損時に生のエラーが出る問題・再開セッションで接続中のMCPツール呼び出しが失敗する問題・Windowsで多数のプラグイン有効時にBashツールが失敗する問題等） |
| **2.1.283（2026-09-25 PT）** | **`availableModelsMatch`マネージド設定追加**（`"exact"`にすると`availableModels`の各エントリが指名したモデルバージョンだけを許可。新リリースのモデルは明示的に列挙するまでブロックされたまま）、**`deniedModels`マネージド設定追加**（`availableModels`で許可されていても特定モデルをブロック）、**`/doctor prompt-audit`（`/checkup prompt-audit`）追加**（CLAUDE.md・スキル・エージェント・コマンドを、旧モデル向けに書かれたプロンプトパターンの観点で監査）、ゲートウェイヒントヘッダーに`x-claude-code-prompt-id`追加（1つのユーザープロンプトに対応するリクエストをLLMゲートウェイでグループ化。`CLAUDE_CODE_GATEWAY_HINT_HEADERS=1`でopt-in）、`OTEL_LOG_TOOL_CONTENT=1`時に`tool.output`スパンイベントへMCPツール・WebFetch・WebSearchの出力を追加、Claude apps gatewayに`load_test_mode`（上流へ送らず定型応答を返す負荷試験用）と`mantle`上流プロバイダ（Amazon BedrockのMantleエンドポイント）を追加、多数のバグ修正・改善（`/context`がMCPサーバー指示文を数えていなかった問題・一時的な404で状態がconnectedのままステートレスMCPサーバーが使えなくなる問題・長時間ツール呼び出しがバックグラウンド化した際のMCP進捗通知の消失等） |
| **2.1.282（2026-09-24 PT）** | `maxProseWidth`設定追加（広いターミナルでのClaude地の文の幅上限、表・コードブロックは全幅維持）、テレメトリ変数の起動通知・`/status`/`claude doctor`表示追加（設定ファイル内で無視された/テレメトリを無効化したテレメトリ変数を一覧表示）、**破壊的変更**: `anthropic-skills`・`claude-ai`名前空間のスキルフォルダ・コマンドファイル・workflowコマンドが読み込まれなくなった（claude.ai同期スキルとの名前衝突対策。同名のプラグインは引き続き読み込まれる）、auto modeがtelemetry無効時の直結Anthropic API接続でもサーバーサイド分類器をデフォルト化、多数のバグ修正・改善（vim modeの複数バグ修正等） |
| **2.1.281（2026-09-23 PT）** | MCP URL-mode elicitation追加（2026-07-28プロトコル接続で、MCPサーバーがブラウザベースのフローをClaude Codeに開かせられるように）、`/insights`にauto mode推奨表示追加（直近セッションでauto modeが処理できたであろう権限プロンプト数を推定表示）、Claude apps gatewayに`assume_role`（Bedrock upstream向けSTS経由のIAMロール引き受け）・`guardrail`（Amazon Bedrock guardrailを全リクエストに適用）追加、`"attribution": false`設定追加（コミット・PR属性表示を一括非表示）、多数のバグ修正・改善（resume時のプロンプトキャッシュ破損問題群・MCP関連バグ多数等） |
| **2.1.280（2026-09-22 PT）** | **Claude Opus 5.5（`claude-opus-5-5`）追加・新デフォルトOpusモデルに**（1Mコンテキスト、$4/$20 per MTok、キャッシュ読込$0.20/MTok。詳細は[Claude Opus 5 完全ガイド](/mdTechKnowledge/blog/claude-opus-5-guide/)を参照）、**Pro・Team Standardプランの既定モデルをSonnetからOpusへ変更**（Max・Team Premium・Enterpriseと同じ扱いに統一）、`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH`追加（MCPツール説明・サーバー指示文の既定2,048文字上限を変更可能）、**破壊的変更**: `PermissionRequest`フックでagent-typeフックが動作しなくなった（判定結果を許可/拒否に反映できない性質のため。command/httpフックへの切替を促すエラー表示に変更）、多数のバグ修正・改善（v2.1.279はスキップ番号） |
| **2.1.278（2026-09-18 PT）** | auto modeがサーバーサイド分類器へ**デフォルト変更**（Claude API・Enterprise・Bedrock・Vertex・Foundry・ゲートウェイ対象。**分類器オーバーヘッドの課金なし**、Bedrock/Vertex/Foundry/ゲートウェイのみ`CLAUDE_CODE_AUTO_MODE_SERVER=0`でopt-out可）、`/status`に「Auto mode server」行追加（このセッションの分類器がサーバー側で動いているか表示） |
| **2.1.277（2026-09-18 PT）** | **AGENTS.mdサポート追加**（プロジェクトにCLAUDE.mdが無い場合Claude CodeがAGENTS.mdを読む。`/config`の「Project instructions」で切替可能、Bedrock/Vertex/Foundryは未対応）、Claude apps gatewayのforward proxy対応（`CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1`）、バックグラウンドタスク完了通知の待機表示追加、**サブエージェント結果を「サブエージェント出力」と明示するヘッダー付きで親エージェントに渡すように変更**（サブエージェント結果内のテキストがセッション自身の指示として通らないようにするプロンプトインジェクション対策）、非推奨のTaskOutputツール削除（Readで代替）、多数のバグ修正・改善 |
| **2.1.276（2026-09-17 PT）** | **v2.1.275のリグレッション修正**（`ANTHROPIC_BASE_URL`がプロキシ/ゲートウェイを指す場合、全リクエストが`400 Input tag 'advisor_20260301'`エラーで失敗する問題） |
| **2.1.275（2026-09-17 PT）** | Claude apps gatewayサインイン時にゲートウェイが名乗るアカウントを保存前に確認する仕組み追加（`/status`にも表示）、**Ctrl+Enter（またはCtrl+X Ctrl+S）の即時送信キー追加**（実行中ターンを中断しキュー中のメッセージを即座に一括送信）、**claude.aiアカウントのスキル/プラグイン同期機能追加**（ターミナルセッションにも反映、`syncClaudeAiSkills`/`syncClaudeAiPlugins`でopt-out可）、`/plugin install <plugin> --marketplace <source>`追加、多数のバグ修正・改善 |
| **2.1.274（2026-09-16 PT）** | メモリ使用量が重大な水準に達した際の警告表示追加、`CLAUDE_CODE_MCP_STARTUP_WAIT_MS`追加（起動時のMCPサーバー接続待機時間を調整）、OpenTelemetryスパン`claude_code.llm_request`に`effort`属性追加、Claude apps gatewayに`store.connect_timeout_seconds`追加（Postgres接続タイムアウト延長）、多数のバグ修正・改善（"unexpected tool_use_id"エラーでの無限リトライを自己修復・resume時の`/goal`消失問題等） |
| **2.1.273（2026-09-15 PT）** | **LLMゲートウェイ向け`x-claude-code-*`リクエストヘッダー追加**（`x-claude-code-request-class`等5種、`CLAUDE_CODE_GATEWAY_HINT_HEADERS=1`でopt-in）、**MCPサーバーがセッション中に切断し自動再接続にも失敗した際の通知追加**（`/mcp`を案内）、**Remote ControlセッションをClaudeアプリからフォークする機能追加**（フォーク後はローカルPC上でバックグラウンドセッションとして実行継続）、多数のバグ修正・改善 |
| **2.1.272（2026-09-14 PT）** | バグ修正・安定性改善 |
| **2.1.271（2026-09-14 PT）** | **Remoteセッション（クラウド・self-hosted runner）へのfast mode対応**、**`/config`パネルのフルスクリーンモードにマウスサポート追加**（ホイールスクロール・クリックで値変更）、`claude self-hosted-runner --drain-marker-file <path>`追加、**Bash/PowerShell/Monitorへのper-command `allowed_domains`追加**（auto modeサンドボックス下でコマンドごとに許可ドメインを絞り込み）、**`omitClaudeMd`をagent frontmatter・`--agents` JSONに追加**（カスタム/プラグインサブエージェントがuser/project/local CLAUDE.mdを読まずに起動可能、managed policyファイルは引き続き読み込み）、多数のバグ修正・改善（org policyキャッシュのアカウント切替追従・動的workflow一時停止/自動再開等） |
| **2.1.270（2026-09-12 PT）** | Bashの読み取り専用gitコマンドが、セッション実行中しばらく経つと不意に権限を求め直すリグレッション修正（v2.1.269で混入） |
| **2.1.269（2026-09-11 PT）** | **`claude plugin eval`追加**（プラグインのevalスイートをClaude Codeに対して実行し、スコア付きで再現可能な結果をJSON+HTMLレポートで取得）、**`/output-style [name]`追加**（出力スタイルの一覧・切替。Remote Control・クラウド・headlessセッションでも利用可）、**`bashEditDiffEnabled`設定追加**（Bashツールがファイル編集を扱った際、変更ファイルの差分をBashツール結果に追加）、`OTEL_METRICS_INCLUDE_REPOSITORY`追加（OpenTelemetryメトリクス・イベントに`vcs.*`リポジトリ属性を付与）、`CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS`追加（Workflowツールの実行あたり同時エージェント数上限を1〜256で調整）、多数のバグ修正・改善（プロンプトキャッシュ部分無効化・kitty-protocolターミナルのF1/F2/F4問題・リモート/headlessセッションのバックグラウンドエージェント待機表示問題等） |
| **2.1.268（2026-09-10 PT）** | Claude apps gatewayに`gateway.yaml`の`pricing:`設定追加（サインイン済みクライアントが同一料金をmanaged settings経由で受信、`/cost`とテレメトリが支出メーターと一致）、`gatewayInternalNetworks`マネージド設定追加、`claude self-hosted-runner --remove-session-state`追加、`claude plugin install/uninstall/update/enable/disable`に`--json`追加、**2.1.265以降のリグレッション修正**（サードパーティAnthropic互換エンドポイントで全ターンがHTTP 400になる問題等）、多数のバグ修正・改善 |
| **2.1.267（2026-09-09 PT）** | **`maxEffortLevel`設定追加**（トップレベルまたは`modelSettings`配下でモデル別に指定可能。Bedrock/Vertex/Foundryを含む全プロバイダでeffortレベルの上限をキャップ、ユーザーはそれより低いレベルを選択可能）、**`--system-prompt-snapshot off`追加**（会話に記録されたsystem promptを再利用せず、リクエストごとに新規レンダリング。プロンプト文面の反復調整向け）、多数のバグ修正（Coworkスケジュールタスクのサンドボックス起動失敗・MCP再接続/レジューム/モデル切替に伴うプロンプトキャッシュ無効化問題群・大容量セッションレジューム時の並行ツール呼び出し欠落等） |
| **2.1.266（2026-09-08 PT）** | v2.1.265で混入したLLMゲートウェイ・プロキシ環境のリグレッション修正（`CLAUDE_CODE_USE_GATEWAY`環境変数が単独指定時にCloud gatewayサインインを強制してしまい、APIキー等との併用構成で全リクエストが失敗する問題） |
| **2.1.265（2026-09-08 PT）** | **`user.email`/`user.groups`をテレメトリに追加**（Claude Desktop・CoworkがClaude apps gateway経由で送信するテレメトリに追加、端末セッションと同等に）、**`--plugin-dir`がプラグインの入ったフォルダを指定可能に**（マニフェストを持つ各子フォルダを読み込み、実行中の追加・削除も反映）、**ツール結果のディスク保存に1GBキャップ追加**（会話内プレビューは切り詰められた旨を表示）、多数のバグ修正（フォアグラウンド起動サブエージェントのレジューム時ツールリスト変更問題・エージェントチームメイトのプロンプトキャッシュ破損問題等） |
| **2.1.263（2026-09-05 PT）** | バグ修正・安定性改善（**2.1.262はスキップ番号、2.1.264もスキップ番号**） |
| **2.1.261（2026-09-04 PT）** | **`/status`・`claude doctor`に「Organization policy」行追加**（組織ポリシーが読み込めない理由〔プロキシがエンドポイントを通していない等〕を表示）、**`bashOutputMaxChars`/`taskOutputMaxChars`設定追加**（コマンド・バックグラウンドタスク出力をファイル保存前にインラインで受け取れる量を最大128K文字まで引き上げ）、**`--append-subagent-system-prompt-file`追加**（コマンドラインに載せきれない長いサブエージェントsystem promptをファイルから読込）、**`/skill-doctor`追加**（読み込み済みスキルのうち未使用のものとコンテキストコストを表示、不要スキルの整理に利用）、多数のバグ修正・改善（高速入力時の文字順序狂い・Remote Controlの権限モード表示ずれ・Bedrockセットアップウィザードのハング等） |
| **2.1.260（2026-09-03 PT）** | **`/diff`で会話横に差分パネル表示**（フルスクリーンモードで未コミット変更をClaude編集と同時にリアルタイム表示）、**`/cost`・ステータスライン`prompt_cache`フィールドにキャッシュミスの推定原因を追加**（ツール定義/system prompt変更・TTL経過後のアイドル等）、**`/advisor`のテキスト形式追加**（`/advisor`・`/advisor <model>`・`/advisor off`、デスクトップアプリ・Remote Control・headlessセッション〔`-p`/Agent SDK〕向け）、headlessセッションへの`/reload-plugins`追加、Fable 5.1関連のバグ修正多数（`/model`ピッカーにFable 5.1が表示されない問題・ツール結果後のコンテキストがプロンプトキャッシュされない問題・`/effort`変更でキャッシュが無効化される問題等）、`/ultrareview`の待機上限を30分→45分に延長 |
| **2.1.259（2026-09-02 PT）** | **`managedMcpServers`マネージド設定追加**（組織が全ユーザーにHTTP/SSE MCPサーバーを配布可能に。`.mcp.json`と同じエントリ形式、コマンド実行を指定するエントリはスキップ）、**無人headlessホスト向け`--permission-prompts none`追加**（プロンプトが発生するアクションを、有効な権限モード（auto modeを含む）の判定を維持したまま自動拒否）、`glab mr create/merge/close/reopen/note/update`の認識追加（GitLabマージリクエストが折り畳みツールサマリーで`MR !N`表示・フッターMRバッジ更新）、`claude plugin validate`に`--json`追加（機械可読な検証レポート）、**並行セッションが互いの`~/.claude.json`変更を静かに巻き戻す問題を修正**（多数セッション同時実行時にworkspace trustリセット・MCP/プロジェクト状態消失が発生しなくなった）、多数のバグ修正・改善 |
| **2.1.258（2026-09-01 PT）** | macOS 12（Monterey）でClaude Codeが起動しない問題を修正（v2.1.255で混入したリグレッション）、リモート/スケジュール済みセッションが再送された権限承認を適用できず「user messages must have non-empty content」で失敗する問題を修正 |
| **2.1.257（2026-09-01 PT）** | **Claude Fable 5.1（`claude-fable-5-1`）追加・Fableの既定モデルに**（1Mコンテキスト、$10/$50 per MTok、キャッシュ読み取り$0.25/MTok。詳細は[Claude Fable 5.1完全ガイド](/mdTechKnowledge/blog/claude-fable-5-1-mythos-5-1-guide/)を参照）、**「Time format」(`timeFormat`)/`timeZone`設定追加**（ターン終了時刻・トランスクリプトのタイムスタンプを12時間制/24時間制/24時間制UTC/strftimeパターンで指定可能）、**auto modeにContainment Escapeルール追加**（クラウドメタデータ認証情報の取得・egress回避・テナント越境アクセスを、環境が想定済みと明示しない限り自動承認しないように）、`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`追加（`CLAUDE_CODE_SUBAGENT_MODEL`を個別起動・エージェント定義のモデル指定より優先して全サブエージェントに適用）、`/effort`に`s`追加（`/model`同様、現在セッションのみeffort変更）、auto modeで作業ディレクトリ外への初回ファイル読み取り前に確認プロンプト追加（`permissions.blockReadsOutsideWorkingDirectories`でブロック設定可）、多数のバグ修正・パフォーマンス改善（長い会話でのレンダリング性能改善、プロンプト入力のキー入力ごとの再描画削減 等）。VS Codeではセッションリストパネルのアカウント/使用量セクション折りたたみ、入力欄へのモデルピル追加、削除→アーカイブへの変更など |
| **2.1.252（2026-08-31 PT）** | Bashコマンドが一部のMacで「task output swap refused」で失敗する問題を修正、`.claude/settings.local.json`が未作成のプロジェクトで「常に許可」が保存されない問題を修正、Claude Desktop/VS CodeホストのRemote Controlセッションが接続劣化時に数分間ストールする問題を修正、非常に大きな失敗出力を含むバックグラウンドタスク通知がAPIリクエストサイズ上限を超える問題を修正 |
| **2.1.251（2026-08-28 PT）** | **`PreModelSwitch`/`PostModelSwitch` フックイベント追加**（モデル切替のブロック・確認・注釈付けが可能に。`SessionStart` resumeフックはセッションの陳腐化度と再キャッシュ推定コストも受け取るように）、**フォアグラウンド部分エージェントのツール呼び出し・結果をRemote Controlクライアントへライブ配信**（バックグラウンドサブエージェントは引き続きステータスのみ表示）、`/usage`に支出制限バー追加・ステータスライン`rate_limits.spend_limit`フィールド追加（gateway経由の支出上限利用者向け）、`/cost`にセッション単位のプロンプトキャッシュ行追加（ヒット率・ミス・再キャッシュトークン数・warm/cold）、`claude --help`に`attach`/`logs`/`stop`/`respawn`/`rm`追加、**ファイルツール（Read/Write/Edit）が権限チェック後に作業ディレクトリ内で差し替えられたシンボリックリンクを辿り、承認範囲外を読み書きできる問題を修正**、**プラグインマーケットプレイスエントリのコマンドがプラグインディレクトリ外を指せる問題を修正**（パストラバーサルエラーで拒否）、Workflowツール・Grep/Glob（シンボリックリンク経由）の権限チェック回避を修正、ほか多数のバグ修正・改善 |
| **2.1.250（2026-08-27 PT）** | バグ修正・安定性改善 |
| **2.1.248（2026-08-27 PT）** | **`--restricted`フラグ追加**（`CLAUDE_CODE_RESTRICTED=1`。コマンド実行ツール・WebFetchを除去、ファイルツールを作業ディレクトリ内に限定、`bypassPermissions`拒否、ユーザー/プロジェクト/ローカル設定ファイルを無視）、**エージェントfrontmatterに`experimental.cacheTtl`追加**（`"5m"`/`"1h"`でエージェント単位のプロンプトキャッシュTTLを設定）、`claude self-hosted-runner --client-label <label>`追加（ランナー登録ラベルのカスタマイズ）、長時間セッションで約1時間ごとに発生していたプロンプトキャッシュミス（OAuthトークン更新後のツール定義再レンダリングが原因）を修正、Claude Desktop/Coworkセッションが30日で消える問題を修正（`desktopSessionCleanupPeriodDays`設定でクリーンアップ猶予を調整可能に）、`/ultrareview`・シードされたcloudセッションが`prod.env`系・`*.tfvars`・エディタの一時/スワップ/バックアップファイル（`key.pem.tmp`等）の未コミット変更をアップロードしていた問題を修正、ほか多数のバグ修正・改善 |
| **2.1.247（2026-08-26 PT）** | **`SendFeedback` ツール追加**（セッション中に問題が起きた際、Claudeがフィードバック報告書を下書きし`/feedback`からレビュー・送信可能に。`feedbackDrafts`設定でオフ化可）、`spinnerTipsOverride`に`{id, text, cooldownSessions, priority}`エントリ・`tipsFile`・`label`を追加（組織が独自のヒントを組み込みヒントと併せてローテーション可能に）、Bash権限プロンプトにauto modeへのワンキー切替ヒントを追加、**`/claude-api cost-optimize` 追加**（既存プロジェクトのClaude API支出をプロファイルし、キャッシュ・トークン節約・バッチ・effort・モデル選択のコストレバーを1つずつ計測しながら検討）、`/claude-api`スキルをAdmin API対応に更新（組織メンバー・招待・ワークスペース・APIキー・レート制限レポート・workload identity federation・CMEK）、サブエージェントが初回モデル呼び出し404で死亡する問題を修正（セッションのフォールバックモデルチェーンを使用するよう変更）、フック/バックグラウンドエージェントの大量エラー出力が会話を溢れさせ「Prompt is too long」で行き詰まる問題を修正、ほか多数のバグ修正・改善 |
| **2.1.246（2026-08-25 PT）** | **`/permissions` に Auto mode タブ追加**（auto mode classifier rulesの閲覧・編集がGUIから可能に）、Bash allowルールにサブコマンド前ワイルドカード（例`Bash(git * main)`）の起動時警告追加、ターン完了時刻をターン所要時間表示の末尾に追加（例`✻ Sautéed for 23s · done 6:05 PM`）、長い1行diff（base64文字列等）を含む場合のトランスクリプト深刻な速度低下を修正、45秒後にバックグラウンドセッション起動が失敗する問題を修正（起動ディレクトリ削除・マシンスリープ・ホスト起動遅延時）、MCPツールコールがheadless/remoteセッションで割り込まれた際「完了（出力なし）」と誤報告される問題を修正、ほか35件超のバグ修正 |
| **2.1.245（2026-08-24 PT）** | Linux glibc 2.44 搭載ディストリビューション（Arch Linux・CachyOS・Fedora Rawhide等）での起動時クラッシュを修正 |
| **2.1.243（2026-08-24 PT）** | **`/usage` に Loops 内訳追加**（`/loop`タスクごとの実行回数・総トークン・実行あたりトークン・最終実行を表示、暴走/おしゃべりなループの特定が容易に）、**`modelPicker` 設定追加**（`/model`ピッカーに順序付き・ラベル付きモデル一覧をカスタム設定可能、Vertex/Bedrock ID含む）、**`promptCacheTtl`/`subagentPromptCacheTtl` 設定追加**（APIキー/クラウドプロバイダユーザーがメイン会話は1時間、サブエージェントは5分のプロンプトキャッシュを維持可能に）、**`modelPricing` マネージド設定追加**（組織の契約単価・割引率を`/cost`・ステータスライン・テレメトリのコスト計算に反映）、`/login`にAnthropic Consoleアカウントでのキーレスサインイン追加、`/status`に`Skipped sources`行追加（優先度の高いマネージド設定に隠れて未適用のソースを表示）、サブエージェントが実行したモデル・effortレベルを`/tasks`・エージェント詳細ダイアログに表示、ネイティブインストール/自動更新のダウンロードサイズ改善（Linux x64でzstd圧縮により約75MBに縮小、従来340MB）、多数のバグ修正・パフォーマンス改善 |
| **2.1.241（2026-08-23 PT）** | バグ修正・安定性改善 |
| **2.1.240（2026-08-22 PT）** | バグ修正・安定性改善 |
| **2.1.239（2026-08-21 PT）** | **`/claude-api upgrade` スキル追加**（Python `anthropic` SDK 0.x→1.x への自動移行を支援）、データレジデンシーワークスペースのコスト見積もりに1.1×プレミアムを反映、Bedrock/Vertex/Foundry 環境でもフルスクリーンレンダラーが利用可能に、Alpine/musl ビルドで画像ペースト・クリップボード・音声キャプチャのアドオンに対応、Bedrockストリーミング＋プロキシ環境でContent-Typeヘッダーが剥がされ二重課金が起きる問題を修正、JetBrains IDEターミナルでEdit/Writeが約5秒停止する問題を修正、ほか50件超のバグ修正・改善 |
| **2.1.238（2026-08-20 PT）** | **`keybindingFlavor` 設定追加**（`"readline"` 指定でプロンプト入力の `Ctrl+W` がBash流の「直前の空白まで削除」に。既定は `/` 等の記号で停止）、**プラグインマーケットプレイスの `headersHelper` 対応**（短命トークンをmintするローカルコマンドで認証ヘッダーを動的供給）、`claude self-hosted-runner` に `--defer-shutdown-max-min`（SIGTERM後も指定分数はアタッチ済みセッションを提供し続けるgraceful shutdown）と `--proxy-authorization-command` / `--proxy-authorization-file`（認証必須のegressプロキシへ動的に `Proxy-Authorization` ヘッダーを供給）を追加、長時間インタラクティブセッションでのメモリ増加（リーク）を修正、ほか35件超のバグ修正 |
| **2.1.237（2026-08-20 PT）** | **組み込みの「Concise」出力スタイル追加**（結論を先に示し前置き・ナレーションを省く。作業自体の徹底度は変えない。`/config`のOutput styleから選択）、LLMゲートウェイ／カスタムベースURLを使うセッションでのプロンプトキャッシュ不具合を修正 |
| **2.1.236（2026-08-19頃）** | **`ANTHROPIC_DEFAULT_MODEL` 環境変数追加**（新規セッションの開始モデルを指定。`/model`での選択は引き続き優先され再起動をまたいで永続化される点が`ANTHROPIC_MODEL`と異なる）、**cross-session `SendMessage`に`notify_when_idle`追加**（同一マシン上の別Claude Codeセッションへ「次にアイドルになったら1回通知して」と依頼可能。オプトイン・単発・ポーリングなし、macOS/Linux）、**サンドボックス改善**（macOSでワイルドカードread-denyルール〔例`**/.env`〕がallowed read領域内でも優先され、マッチしたディレクトリ配下の内容もカバー、リネームでの回避が不可に）、多数のバグ修正（セッションが切り替え先ディレクトリを削除された後クリップボードコピー/バックグラウンド処理/ローカルMCPログが壊れる問題〔2.1.229以来のリグレッション〕・フルスクリーンレンダラーが初回起動失敗後に永続的に失敗し続ける問題〔クラシックレンダラーへのフォールバックに修正〕・`/model`ピッカーがターミナル高を超えて表示される問題 等） |
| **2.1.235（2026-08-18 PT）** | **オプションのスペルチェック設定追加**（インストール済みの`aspell`/`hunspell`/`ispell`を使い、プロンプト入力中にスペルミスをリアルタイム下線表示）、修正多数（言語サーバーの切断/再接続時にプロンプトキャッシュ全体が無効化される問題・ネストされたmarkdownリストが深度3以降でインデントずれする問題・複数行プロンプトでのシンタックスハイライトが文字ずれする問題・権限プロンプトのコメント欄でShift+Tabが編集を承認しセッション全体の編集権限を付与してしまう問題・Agentツールが利用不可なセッションでも`subagent_type`省略時にgeneral-purposeを既定案内してしまう問題 等） |
| **2.1.234（2026-08-17 PT）** | **`CLAUDE_CODE_PROJECT_DIR_NAME` 環境変数追加**（プロジェクトごとに個別config directoryを持つホストで、per-projectトランスクリプトディレクトリに短い名前を指定可能）、**`selection:clear` キーバインドアクション追加**（アプリ内テキスト選択の解除をキーに割当可能、agents viewでも動作）、**GitLab MRバッジをフッター/ステータスラインに追加**（GitLabリモート＋認証済みglab CLIがあればMR `!N`をdraft/pending/green状態で表示）、claude.aiのusage limitリセット時にセッションを自動継続（`/config`の「Continue automatically at usage limit」でオフ可）、Windows NT-namespace（`\??\`）パスの拒否をリモートファイル読取・セッション復元・CLAUDE.md include・workflowスクリプト・ファイルアップロードにも拡大（NTLM資格情報漏洩ベクタ対策の強化）、多数のバグ修正（長時間セッションでのコンパクション後auto modeがサンドボックスネットワークアクセスを繰り返し拒否する問題・バックグラウンドサブエージェント権限プロンプト回答時のセッションスコープ権限が失われる問題・非ストリーミングfallbackパスでのクラッシュ・特殊Unicode列を含むメッセージのMarkdownレンダリング激重化・`SendMessage`が200文字上限/絵文字多用のセッション名を拒否する問題 等） |
| **2.1.233（2026-08-14 PT）** | **`--worktree`フラグと`claude agents`ビューにGitLab merge request URL対応追加**（MRは`!N`表示）、**`forward_user_identity` apps gatewayオプトイン設定**（Anthropicアップストリームでサインイン済みユーザーのidentityをヘッダー送信、ゲートウェイ背後のプロキシがユーザー単位で支出を帰属可能に）、**Bashツールコマンド向けmemory cgroupオプトインサポート追加**（Linux、`CLAUDE_CODE_TOOL_MEMORY_LIMIT`。暴走ビルドによるセッションストールを防止）、**`CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS`環境変数追加**（WebFetchセッションURLキャッシュTTL設定、既定は15分のまま変更なし）、`claude self-hosted-runner`セッション起動時間の改善（作業ツリー書き換えなしでセッションブランチ作成・サーバーラウンドトリップ2回省略）、apps gatewayエラー転送の改善（Vertex/Foundry/Claude Platform on AWSの400/413エラーがアップストリーム本来のメッセージを保持）、修正多数（環境シャットダウン中の権限プロンプト待機でクラウドセッションがlost扱いになる問題・サーバーレスホスト等の固定タイムアウトでMCP v2接続が購読ストリームを無限再オープンする問題・Claude Desktop/VS Code下でNotification hookが権限プロンプトに発火しない問題 等） |
| **2.1.232（2026-08-14頃）** | **サブエージェントforkがデフォルト有効化**（`subagent_type: "fork"`が会話全体とプロンプトキャッシュを継承。インタラクティブセッションの非チームメイトagent起動は既定でバックグラウンド実行に）、**`@`で他のClaudeセッションを名前メンション**（SendMessageで直接連絡。完全一致する生存セッション名へはref確認なしで配信）、同一マシンのセッション名一意化（重複時は`name-word-word`変種を自動付与）、`/config`に「Dialog expiry」「Messages from your other sessions」（cross-session受信のaccept/hold/refuse）行を追加、**GitLab対応の大幅強化**（GitLabトークン群のシークレットマスキング・`glab` CLIに`gh`同等のサンドボックス/credential保護・plugin marketplaceのgitlab.com URL対応〔ネストサブグループ含む〕）、`additionalMarketplaces`/`allowedMarketplaces`エイリアス追加、**Fable 5が`/advisor`に復帰**（Fableアクセスのある組織向け・usage credits同意は`/model fable`経由）、**セキュリティ修正多数**（PowerShellの`$PSDefaultParameterValues`上書きによる権限バイパス・Git BashのCygwin形式シンボリックリンク経由の書き込みバイパス・ネストgitリポジトリの信頼継承・共有`/tmp`上のcross-sessionソケットディレクトリ強化・Linuxサンドボックスの保護パスバイパス）、Remote Control安定化多数（ネットワーク断後約30分の自動再接続・ブリッジセッションの履歴復元・別デバイスによる取得の明示・cloudセッション内ブリッジの資格情報継承修正）、`/code-review`のhigh/xhigh/maxもバックグラウンド実行に、`/plugin install`がmarketplaceを先に更新、フルスクリーンストリーミングの応答性改善 |
| **2.1.231（2026-08-13 PT）** | 事前登録済みOAuthクライアントを使うMCPサーバー（Slack等）でOAuthサインインがredirect URI不一致で失敗する問題を修正 |
| **2.1.230** | 公開CHANGELOGに個別エントリなし（欠番） |
| **2.1.229（2026-08-12 PT）** | **`claude remote-control --continue`**（最新のRemote Controlセッションを名前指定なしで再開）、self-hosted runnerセッションへのserver-supplied hook対応（managed環境と同挙動に）、**GatewayストリーミングにSSE keepalive ping追加**（Vertex/Bedrock上流での長い思考停止中のidle-timeout切断を防止）、**plugin marketplaceの`command`ソース追加**（IDE等のローカルコマンドがプラグインディレクトリを出力→セッション毎に再解決・再起動不要。`mode: "link"`でその場利用）、`ListAgents`が切断中のRemote Controlセッションを`offline`・クラウドセッションを`cloud`と表示、**workflowファンアウトの同一プレフィックス兄弟エージェントをスタガー起動**（後続がキャッシュ済みプロンプトプレフィックスを再利用。`CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS=0`で無効化）、`/commit-push-pr`で危険フラグ（`--force`/`--amend`/`--no-verify`等）付きgit/ghコマンドの自動承認を廃止、self-hosted runnerのWindows起動に`--base-dir`必須化、[VSCode]サイドバーにセッショングループ追加（右クリックで作成/改名/削除）・`/btw`パネルのリサイズ対応、auto modeが`CLAUDE_CODE_ATTRIBUTION_HEADER`無効化ユーザーで全ツール呼び出しに失敗する問題修正、`/model`がカスタムゲートウェイ利用のclaude.aiサブスクライバーでSonnet/Opus 1Mを誤拒否する問題修正、MCP OAuthのstrict認可サーバー対応（redirect URIに`127.0.0.1`使用）、32MB超過会話の圧縮リトライ暴走修正など修正多数 |
| **2.1.228（2026-08-11頃 PT）** | **claude.ai同期スキルのセキュリティ強化**（ローカルコマンド・MCPプロンプトのシャドウイング防止、説明文のサニタイズとラベル付け、本文の`!`コマンド実行・`@`ファイル展開の無効化）、**Writeツールの挙動変更**（新しいモデルは今セッションで未読の既存ファイルも上書き可能に。Editツールと同ルール化。旧モデルは従来どおり事前Read必須）、cross-sessionメッセージのインライン表示改善（送信者と本文を折り畳まず表示）、Vertex AI資格情報の期限切れ時に数秒で失敗するよう改善、auto modeの「わずかに高コスト」注記を初回通知から削除、描画停止・WindowsのGit Bash検出・`/tui`のモデル巻き戻り・セッションクリーンアップによるメモリフォルダ削除・marketplace設定マージなど修正多数 |
| **2.1.227（2026-08-09頃 PT）** | 期限切れログイントークンでセッション開始した際にfeature flagがサブスクリプションティアを評価せず、**MaxプランユーザーにFable用usage credits有効化を誤って促すバグを修正**、GitHub-hosted runnersで`allowed_non_write_users`使用時に全Bashコマンドが失敗する問題（`claude-code-action`）を修正、`/tui`が最初のメッセージ以前に巻き戻した会話を復活させる問題修正、スラッシュコマンドメニューの視認性改善（選択行のみ青・一致文字は太字）、パフォーマンス改善 |
| **2.1.226** | バグ修正・信頼性改善（特筆すべき機能追加なし） |
| **2.1.225（2026-08-08頃）** | ゲートウェイ支出上限のusage warning対応（上限額・リセット時刻・運用者メッセージを表示）、未信頼ディレクトリでの`claude agents`にワークスペース信頼プロンプト追加（`claude`本体と同挙動に統一）、長時間OAuthトークン切れ後のheadlessセッション破損を修正、macOSのMCP OAuth間欠401エラー修正、**cross-session `SendMessage`が名前指定で会話を開始可能に**（`ListAgents`で`name [ref]`表示、従来は相手からのメッセージへの返信のみ対応）、`claude self-hosted-runner`の`--base-dir`作成失敗時に起動時エラー表示するよう修正、[VSCode] Focus viewが最新のto-doリスト・保留中の質問を折り畳んでしまう問題を修正 |
| **2.1.224（2026-08-07 PT）** | **Self-Hosted Runner追加**（`claude self-hosted-runner`コマンドで自社マシン・コンテナをClaude Code Web/モバイル/デスクトップセッションの実行先に変換。Team/Enterprise限定）、**`archive`プラグインソース追加**（git/npm不要でzip over HTTPSからプラグインをインストール、SHA-256ピン留め対応）、**サンドボックスcredential maskingオプション拡充**（構造化env値向け`extract`/`onExtractNoMatch`、JWT対応`decode: "jwt"`＋`maskClaims`、AWS SigV4再署名向け`awsPairs`/`sigv4`。`network.tlsTerminate`必須）、**cross-session `SendMessage`追加**（Claude Codeセッション同士がマシンを跨いでメッセージ送信可能に、`ListAgents`で発見。macOS/Linux対応）、`crossSessionInbound`/`dialogExpiry`設定追加（bypass権限セッションへのクロスセッションメッセージは承認待ちに）、**200体サブエージェント/セッション上限を撤廃**（同時実行数・深度の上限は引き続き適用）、`ANTHROPIC_BEDROCK_REGION_PREFIX`環境変数追加（Bedrockのクロスリージョン推論プロファイル指定）、長い（200文字超）プロジェクトパスがセッションディレクトリを混同する問題等、多数のセキュリティ・信頼性修正 |
| **2.1.223（2026-08-06 PT）** | **重要なセキュリティ修正3件**：①**Bashパーミッションバイパス修正**（細工したコマンドで権限チェックの一部を隠せた問題）、②**権限プロンプトのタブ・不可視Unicode隠蔽対策**（コマンドの一部を承認ダイアログから隠せた問題）、③**workflowスクリプトが`dynamic import()`でサンドボックス外のコードを実行できた問題を修正**、エージェント定義の`bypassPermissions`モードが組織のbypass-permissions無効化ポリシーを無視していた権限の穴も修正。新機能：**owner wildcard（`owner/*`）**が`strictKnownMarketplaces`/`blockedMarketplaces`マネージド設定に対応（GitHub org配下の全マーケットプレイスリポジトリを一括許可/ブロック）、クラウドセッションで**`/teleport <session_id>`ヒント表示**、workflow エージェント等で要求サブエージェントモデルが制限され親モデルで代替実行される場合の警告追加。**`/review`が`/code-review`のエイリアスに変更**（`/code-review <level> <pr#>`で現在の差分またはPRをレビュー、`/code-review ultra`でクラウド深掘りレビュー。effort未指定なら前回指定値を再利用）、`CLAUDE_CODE_DISABLE_1M_CONTEXT`がネイティブ1M窓を持つ全モデルに適用されるよう変更（固定リストのみだったのを拡大） |
| **2.1.222（2026-08-04 PT）** | **worktree隔離セッションの破壊的gitコマンド実行を修正**（隔離サブエージェントがメインチェックアウトへ破壊的gitコマンドを実行できた問題。ファイル編集・Bash双方に隔離を適用）、**PreToolUse auto-allowフックがバックグラウンドエージェントタスク（サマリー・圧縮・リネーム）でツール制限をバイパスする問題を修正**、`/usage-credits`のTeam/Enterprise向け表示不具合修正、HTTPSプロキシ経由の起動時接続確認がハングする問題を修正、`/usage`のMCPサーバー使用量帰属を実際にツール結果を消費したリクエストのみに限定するよう修正、**Remote Control自動起動の変更**（repo-local設定ではオンにできなくなり、無効化のみ可能。有効化はユーザースコープの`/config`経由に限定）、**`ultraplan`機能を削除** |
| **2.1.221（2026-08-03 PT）** | **Focus view追加**（[VSCode]チャットメニューのトグルでツール実行ログを折り畳み、ターンごとの展開可能サマリー＋実行中インジケーターを表示。`Ctrl+Alt+F`または"Claude Code: Toggle Focus view"コマンドで切替）、**sandbox credential maskingに`mode: "mask"`追加**（Linux/WSL向け。サンドボックス内コマンドはセンチネル値を読み、egress時にプロキシが実値へ置換。macOSは`deny`にフォールバック）、**zsh `[[ ]]`正規表現条件式経由のBash権限チェックバイパスを修正**、`claude plugin validate`にmarketplace/plugin名がClaude Desktopのmanaged marketplace syncで拒否されるケースの警告追加、`claude-api`スキルに`prompt-audit`サブコマンド追加、WebSearchがeffort `xhigh`/`max`＋thinking無効時に400エラーになる問題を修正 |
| **2.1.220（2026-07-25 PT）** | バグ修正・信頼性改善（特筆すべき機能追加なし） |
| **2.1.219（2026-07-24 PT）** | **Claude Opus 5（`claude-opus-5`）追加・デフォルト Opus モデルに昇格**（詳細は [Claude Opus 4.8 完全ガイド](/mdTechKnowledge/blog/claude-opus-4-8-guide/) の後継案内、[Anthropic Messages API 新機能まとめ](/mdTechKnowledge/blog/anthropic-messages-api-new-features-2026/) を参照）、**`sandbox.network.strictAllowlist` 設定追加**（許可リスト外のホストへの通信をプロンプトなしで拒否）、**`DirectoryAdded` hook 追加**、**サブエージェントのネスト生成デフォルトが深度3まで許可に緩和**（v2.1.218でデフォルト無効化されていたのが復活、`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1`で再無効化可。詳細は[Claude Codeサブエージェントの歩き方](/mdTechKnowledge/blog/claude-code-subagent-readonly-switch/)）、stream-json出力でのネストサブエージェントフォワーディング追加（`--forward-subagent-text`指定時）、**Opus 4.7 の fast mode 削除**により `/fast` は Opus 5 / Opus 4.8 のみ対応に（詳細は [Claude Opus 4.7 完全ガイド](/mdTechKnowledge/blog/claude-opus-4-7-guide/)）、**`workflowSizeGuideline` 設定キー追加**（Dynamic Workflows の既定サイズガイドラインを設定ファイルから調整可能に。詳細は [Claude Code Dynamic Workflows 完全ガイド](/mdTechKnowledge/blog/claude-code-dynamic-workflows-guide/)） |
| **2.1.218** | **`/code-review` がバックグラウンドサブエージェントとして実行**されるように変更、**サブエージェントのネスト生成をデフォルト無効化**（`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`で明示的に許可する必要に。v2.1.219で深度3まで再許可、詳細は[Claude Codeサブエージェントの歩き方](/mdTechKnowledge/blog/claude-code-subagent-readonly-switch/)）、**同時実行サブエージェント数の上限追加**（既定20、`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`で調整可）、`--max-budget-usd`到達時にバックグラウンドサブエージェントが停止しない問題を修正、**`/deep-research`が手動起動のみに変更**（Claudeが自律的に起動しなくなった）、**Plan Modeのautoが静的解析で読み取り専用と証明できないBashコマンドを無確認実行しなくなり、auto-mode分類器が判定するよう変更**、スクリーンリーダーモード改善（単語/行削除時のアナウンス追加）、Windows パスの `\u` プレフィックスセグメント文字化け修正、左矢印キーでの会話破棄に確認プロンプト追加（詳細は[Claude Code Tips①](/mdTechKnowledge/blog/claude-code-tips-1-left-arrow-agent-view/)）、Bedrock モデルの価格計算修正、MCP認証・接続系の複数修正など多数のバグ修正リリース |
| **2.1.217** | **絵文字ショートコード自動補完追加**（`:heart:` 等）、Windows の自動更新失敗時の復旧機能追加、**Claude Opus 4.8 のオートコンパクト非動作を修正**、企業 mTLS・OAuth・プロキシ設定が Desktop で無視される問題修正、Remote Control セッションの権限プロンプト表示問題修正など |
| **2.1.216** | **`sandbox.filesystem.disabled` 設定を追加**（ファイルシステム隔離をネットワーク制御と独立に制御可能に）、メッセージ正規化コストの二次関数的増加による遅延を修正、auto mode の 401 エラー後コマンド拒否修正、再開バックグラウンドエージェントのデフォルトエージェント喪失修正、worktree 分離サブエージェントの git リダイレクト回避修正など、**40件中75%がバグ修正**の安定化リリース |
| **2.1.215（2026-07-19 PT）** | **`/verify`・`/code-review` スキルの自動実行を廃止**し、明示的にコマンドを呼んだときだけ実行されるよう変更（従来は特定の条件で自動起動していた） |
| **2.1.214** | **セキュリティ修正中心の大型リリース**。**Windows PowerShell 5.1 のパーミッションチェック迂回を修正**、**単一セグメント `dir/**` 許可ルール**（`Edit(src/**)` 等）がツリー内の任意階層の `dir/` への書き込みを誤って自動承認していた問題を修正（`<cwd>/dir` のみに限定）、**Bash 権限チェックの fail-closed 化**（ファイルディスクリプタリダイレクト形式・10,000文字超コマンドは常にプロンプト・`[[ ]]` 内の zsh 変数添字/修飾子・危険オプションを伴う `help`/`man` を自動承認しない）、**リモートセッションでローカル確認ダイアログより先に権限プロンプトが進む問題を修正**、**`docker` の daemon-redirect フラグ（`--url`/`--connection`/`--identity` 等）にパーミッションプロンプト追加**、乱用/jailbreak 対応の **`EndConversation` ツール追加**（claude.ai では2025年から提供）、長時間ツール呼び出しの定期進捗ハートビート、**Windows PowerShell 系の多数修正**（UTF-16LE 出力で他ツールが UTF-8 として読めない問題・UnicodeDecode/EncodeError・`where.exe`/`fc.exe`/`diff.exe` の誤エラー報告・stdin 待ちでのハング）、**背景デーモンが後継の制御ソケットを削除し健全な後継を kill させる問題を修正**、`/ultrareview` が merge base 無しリポで実行拒否→全追跡ファイルレビューを提案するよう変更、スケジュール済みタスクが自身のプロンプトを未信頼入力として拒否する問題の修正 |
| **2.1.213** | 公開 CHANGELOG に個別エントリなし（詳細非公開の中間リリース）。主要な変更は 2.1.214 に集約 |
| **2.1.212** | **`/fork` の再設計**（会話を**新しいバックグラウンドセッション**にコピー＝`claude agents` に別行で表示。従来の「セッション内サブエージェント起動」は **`/subtask`** に改名）、**セッション全体の WebSearch 呼び出し上限を追加**（既定200・`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` で調整）、**セッション全体のサブエージェント生成上限を追加**（既定200・`CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION`・`/clear` でリセット＝暴走委任ループ防止）、**`claude auto-mode reset` コマンド追加**（既定設定へ戻す・確認プロンプト付き／`--yes` でスキップ）、**2分超の MCP ツール呼び出しを自動的にバックグラウンドへ移動**（セッションを応答可能に維持・`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` で閾値調整）、plan モードがファイル変更 Bash（`touch`/`rm` 等）を無確認実行する問題の修正、`/ultrareview` の PR 参照（`#123`/PR URL 等）認識・origin ブランチ取得・課金確認の各修正 |
| **2.1.211** | **`--forward-subagent-text` フラグ / `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT` 環境変数**（stream-json 出力にサブエージェントの text/thinking を含める）、**権限プレビューのセキュリティ修正**（チャットチャネルへ中継される権限プレビューで双方向上書き（bidi）・ゼロ幅・類似引用符文字を中和）、auto mode が PreToolUse フックの `ask` 判定を上書きしない修正（フックの `ask` が最低でもプロンプトを担保）、Bedrock/Vertex/Foundry の Auto Mode オプトイン不要化を確定（※本体は 2.1.207 で導入） |
| **2.1.210** | **長時間ツール呼び出しの折りたたみ要約に経過時間のライブカウンター追加**（固まって見えず時間が進む）、**`isolation: 'worktree'` サブエージェントが自分の隔離 worktree ではなくメインリポで git 変更コマンドを実行できた問題を修正**（セキュリティ隔離）、`Write(path)`/`NotebookEdit(path)`/`Glob(path)` 権限ルールへの起動時警告（`Edit(path)`/`Read(path)` を推奨）、ultracode トリガー語の webhook ペイロード誤発火修正 |
| **2.1.209** | **`/model` 等のダイアログが `claude agents` バックグラウンドセッションでブロックされる問題を修正**（過度に広範なガードを復元） |
| **2.1.208** | **スクリーンリーダーモード追加**（`claude --ax-screen-reader` で有効化）、**`vimInsertModeRemaps` 設定追加**（vimモードで `jj`→Escape 等の2キーシーケンスをリマップ可能）、`CLAUDE_CODE_PROCESS_WRAPPER` 環境変数サポート追加、フルスクリーンモードのマルチセレクトメニュー・マウスクリック対応改善、fast mode 設定有効時にモデル切替後も自動復元されるよう修正、バックグラウンドエージェント宛メッセージが配信失敗時に保存・再配信されるよう修正、HTTP/2 接続・大規模markdownテーブル・MCPサーバー認証等の多数の修正 |
| **2.1.207** | **Auto Mode が Bedrock / Vertex AI / Foundry で `CLAUDE_CODE_ENABLE_AUTO_MODE` オプトインなしで利用可能に**（無効化は settings の `disableAutoMode`）、**Bedrock / Vertex / Claude Platform on AWS の既定モデルを Opus 4.8 に変更**、auto mode が `.claude/settings.local.json`（repo同梱）から `autoMode` を読まなくなる（`~/.claude/settings.json` を使用）、プラグインのシェルインジェクション修正（`${user_config.*}` のシェル形コマンド拒否）、`/usage-credits` の金額入力の検証強化（$1,000超は明示確認）、長いリスト/表/コードのストリーミング中のフリーズ修正、`claude -p`/SDK の非対話実行がセキュリティ同意なしに consented 記録される問題を修正、多数の Remote Control/背景/worktree 修正 |
| **2.1.206** | **`/cd` にディレクトリ候補補完を追加**（`/add-dir` と同挙動）、**`/doctor` に「チェックイン済み CLAUDE.md のトリミング提案」チェックを追加**（Claude が導出できる内容の削減）、`/commit-push-pr` が設定済み push リモートへの `git push` を自動許可、**`EnterWorktree` がプロジェクトの `.claude/worktrees/` 外の worktree 侵入時に確認プロンプトで保護**、**背景エージェントのバージョンアップが Claude Code 更新直後にバックグラウンドで完了**、期限切れログインが全モデルで誤解を招くエラーになる問題を修正 |
| **2.1.205** | **auto mode にセッション・トランスクリプトファイルの改ざんをブロックするルールを追加**、`--json-schema` が不正スキーマ時に非構造化出力を黙って返す問題を修正、`--max-turns` 到達時に作業中に送られたメッセージが失われる問題を修正、**Windows の worktree 削除が NTFS ジャンクション/シンボリックリンク経由で worktree 外のファイルを消す問題を修正**、背景エージェント/agent list まわりの修正 |
| **2.1.204** | バグ修正・信頼性改善（特筆すべき機能追加なし） |
| **2.1.203** | **ログイン期限切れの警告を追加**（背景セッションが中断される前に再認証できる）、**Manual 権限モード時にフッターへグレーの ⏸ バッジを表示**（現在モードを常時可視化）、MCP `roots/list` にセッションの追加作業ディレクトリを含め変更時に `notifications/roots/list_changed` を送信、多数の背景セッション/デーモン/worktree 分離の安定性修正（macOS の誤った低メモリ検知による15〜20秒スタール、デーモン token 失効で応答不能、worktree 分離サブエージェントが親チェックアウトで実行、`claude agents` へ戻るとサブエージェントが停止し最初からやり直す問題 等）、サブエージェントの再委任抑制、起動メモリ・バイナリを各約7MB削減、`/clear` 後に Windows の背景タスク出力が空になる問題を修正 |
| **2.1.202** | **`/config` に「Dynamic workflow size」設定を追加**（small/medium/large でワークフローのエージェント数規模を制御）、**ワークフロー生成エージェントの OpenTelemetry に `workflow.run_id` / `workflow.name` 属性を追加**（ワークフロー実行の追跡が容易に）、`/workflows` のエージェント一覧レイアウト改善（タイトル幅拡大・時間列・短いモデル名）、Ctrl+R 履歴検索のスキャン中確定/取消でのクラッシュ修正、mTLS ハンドシェイクの一時失敗修正、背景セッション rename の復帰バグ修正、re-invoke したスキルが指示を重複追加する問題を修正、`/review <pr>` を高速な単一パスレビューに戻す |
| **2.1.201** | Claude Sonnet 5 セッションで、ハーネスのリマインダーに mid-conversation system ロールを使用しないよう変更 |
| **2.1.200** | **デフォルト権限モードの名称を「Manual」に変更**（従来「default」と表示されていたモード。CLI・`--help`・VS Code・JetBrains 横断）、**`AskUserQuestion` ダイアログの自動継続（auto-continue）を既定で無効化**（アイドルタイムアウトによる自動続行は `/config` でオプトイン）、多数の背景セッション/デーモン修正（スリープ復帰後にターン途中で静かに停止する問題、キャンセル済みターンの再実行、stale lock でデーモン復帰不能、roster 破損、**レート制限で切られたサブエージェントが空を返す問題＝クリーンに失敗するように** 等）、スクリーンリーダー向け出力改善、`disabledMcpServers` 不正値での起動クラッシュ修正 |
| **2.1.199** | **スタックしたスラッシュスキル呼び出し（`/skill-a /skill-b …`）で先頭のスキルを最大5個まで読み込み**（従来は先頭1個のみ）、**レート制限/サーバエラーで切られたサブエージェントが部分成果を親へ返すように**（静かな失敗を解消）、**plan mode が状態変更系ブラウザツール呼び出しで確認を要求**（read-only の `browser_batch` は自動許可）、サブスクライバーの一時的 429 を自動リトライ（バックオフ付き）、`CLAUDE_CODE_RETRY_WATCHDOG` でリトライ上限300へ、ストリーム途中の overloaded エラーで部分出力を保持、多数の背景エージェント/フック/設定復旧まわりの修正 |
| **2.1.198** | **Claude in Chrome が一般提供（GA）**、**バックグラウンドエージェント通知**（`Notification` フック: `agent_needs_input` / `agent_completed`）、**`/dataviz` スキル**（チャート・ダッシュボード設計＋カラーパレット検証）、**ゲートウェイに Claude Platform on AWS を上流プロバイダ追加**、**バックグラウンドエージェントがコード作業完了時に commit・push・ドラフトPR作成**、Explore エージェントがメインセッションのモデルを継承（Opus上限）、サブエージェント／コンテキスト圧縮が extended thinking 設定を継承、多数の修正（ネットワーク切断でのターン中断→バックオフ再試行、agent teams の failed 誤報告、`/diff` パネル更新、markdown テーブルのフルスクリーン溢れ 等）、`/agents` ウィザード削除（計32変更） |
| **2.1.197** | **Claude Sonnet 5 をデフォルトモデルに**（1M トークンコンテキスト・促進価格。Free/Pro に続き Claude Code のデフォルトも Sonnet 4.6 → Sonnet 5 へ） |
| **2.1.196** | **組織デフォルトモデル対応**（`/model` に「Org default」表示）、起動時の読みやすいデフォルトセッション名、チャットでのファイル添付クリック（Cmd/Ctrl+クリック）、**セキュリティ: `claude mcp list`/`get` が self-approved サーバーを起動しないよう修正**、`/code-review` ワークフロー効率25%改善、stream watchdog デフォルト有効化、背景ジョブ・レート制限・ステータス報告の各修正 |
| **2.1.195** | **`CLAUDE_CODE_DISABLE_MOUSE_CLICKS`**（フルスクリーンモードでマウスのクリック/ドラッグ/ホバーを無効化しつつホイールスクロールは維持）、多数の修正（ハイフン入り識別子（`code-reviewer` / `mcp__brave-search` 等）を持つフック matcher が部分一致で誤発火する問題、**スペースで区切らない言語（日本語・中国語・タイ語）で音声入力の自動送信が発火しない問題**、macOS で既定入力デバイス変更後に長時間セッションの音声入力が無音を拾う問題、プロジェクト `.claude/settings.json` のみで有効化した外部プラグインが毎回の install consent を要求しない問題、`plugin.json` の `name` がマーケットプレイス名と異なると `/plugin` の有効/無効が効かない問題、新しい Claude Code で書かれた背景ジョブが `claude agents` から消える問題、クラッシュした背景タスク再オープン時に最大5秒間ブランク画面になる問題 等）、Linux 音声モードで「マイクなし」と「SoX 未導入」を区別、`claude agents` 完了リストの縦スペース活用、Remote セッション起動時のプロビジョニング・チェックリスト表示。**※ v2.1.192・v2.1.194 はスキップ番号** |
| **2.1.193** | **`autoMode.classifyAllShell` 設定を追加**（**すべての Bash/PowerShell コマンド**を auto-mode 分類器に通す。従来は任意コード実行パターンのみ。既定では従来動作＝オプトイン）、**auto-mode の拒否理由（denial reasons）をトランスクリプト・拒否トースト・`/permissions` の最近の拒否一覧に表示**、`claude_code.assistant_response` OpenTelemetry ログイベント追加（応答テキストを含むが `OTEL_LOG_ASSISTANT_RESPONSES=1` 指定時のみ）、**bash モード（`!`）にライブのファイルパス自動補完**を追加、MCP サーバー認証が必要なときの起動時通知（`/mcp` を案内）、アイドルなバックグラウンドシェルのメモリ圧迫時自動回収 |
| **2.1.191** | **`/rewind` が `/clear` 実行前の状態への会話復元に対応**（クリア前のコンテキストへ巻き戻せる）、**ストリーミング応答中の CPU 使用量を約 37% 削減**（テキスト更新を 100ms 単位でまとめる）、長時間セッションでのターミナル出力キャッシュによるメモリ増加を抑制、多数の修正（ストリーミング中に過去出力を読むとスクロールが最下部へ飛ぶ問題、**タスクパネルから停止した背景エージェントが復活する問題＝停止を恒久化**、`"Bash,PowerShell"` のようなカンマ区切り matcher のフックが発火しない問題、`/permissions` の Recently-denied タブで承認が閉じても残らない問題、Windows Terminal で折り返した `/login` URL の途切れ、組織ポリシーで無効化された `/voice` の汎用メッセージ 等）、MCP の信頼性改善（capability discovery / OAuth discovery・トークン要求の一時的ネットワークエラー時の自動リトライ、HTTP 404 エラーで URL と設定箇所を表示）、サンドボックスのネットワーク許可ダイアログで「Yes」したホストをセッション間記憶 |
| **2.1.190** | バグ修正・信頼性改善（"Bug fixes and reliability improvements"）。**※ v2.1.188・v2.1.189 はスキップ番号** |
| **2.1.187** | **`sandbox.credentials` 設定を追加**（サンドボックス内コマンドが**資格情報ファイル・秘密の環境変数を読み取れないようにブロック**）、**組織設定のモデル制限を model picker / `--model` / `/model` / `ANTHROPIC_MODEL` に適用**（制限モデル選択時に「組織設定により制限」メッセージ表示）、フルスクリーンモードのメニュー（権限プロンプト・`/model`・`/config` 等）でマウスクリック選択に対応、多数の修正（`-p` 実行がモデルターンを生成しなかった場合の `--resume` 失敗、`--json-schema`/Workflow `agent({schema})` の StructuredOutput 無限再呼び出し、応答なしで5分ハングするリモート MCP ツール呼び出しをエラー中断（`CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` で上書き可）、**貼り付けた韓国語/CJK テキストの文字化け修正**、エージェント深度トラッキング（再開・fork サブエージェント）、kill されたエージェントの worktree 登録リーク自動クリーンアップ、agents ビューで「working」のまま固着する背景ジョブ 等）、`/install-github-app` 改善（**GitHub Actions ワークフロー設定を任意化**＝App だけ入れて workflow/secret 手順をスキップ可）、`/btw` の ←/→ ナビゲーション、`/plugin` の未使用プラグイン整理、[VSCode] 大規模セッション再開時の拡張機能フリーズ修正 |
| **2.1.186** | **`claude mcp login <name>` / `claude mcp logout <name>` を追加**（CLI での MCP 認証。SSH 環境の `--no-browser` stdin 対応含む）、**`/workflows` エージェント詳細ビューにステータスフィルター**（`f` キー）、**`/plugin` Installed タブに「Skills」セクション**追加、**`teammateMode: "iterm2"` 設定**追加、**`!` bash コマンド実行後に Claude が自動応答**（`"respondToBashCommands": false` で無効化可）、多数の修正（マシンスリープ後のストリーミング失敗、サブエージェント transcript スクロール位置、背景タスクプレビューの生ツール名表示、並行 CLI セッションの Chrome タブグループ分離、**`Agent(type)` deny ルールの名前付きサブエージェント起動への適用**、背景エージェント使用時の Esc/Ctrl+C 応答性、終了済みサブエージェントを `x` で消せない問題、退役ツールの MCP 切断通知 等）、`CLAUDE_CODE_MAX_RETRIES` の上限を 15 に変更、**背景サブエージェントの権限プロンプトをメインセッションに表示**、`/review <pr>` を `/code-review medium` と同じエンジンに変更 |
| **2.1.185** | **stream-stall（ストリーム停滞）ヒントのメッセージ文言とタイミング閾値を更新**（「No response from API」→「Waiting for API response」系の文言へ。表示までの閾値を **10秒 → 20秒** に延長）。**※ v2.1.184 はスキップ番号** |
| **2.1.183** | **auto モードの安全性向上: 破壊的 git コマンド（`git reset --hard` / `git checkout -- .` / `git clean -fd` / `git stash drop`）を、ローカル変更の破棄を依頼していない場合にブロック**、**廃止予定／自動更新されたモデルが要求された際に警告**、`attribution.sessionUrl` 設定追加（コミット/PR から claude.ai セッションリンクを省略可）、`/config --help`（利用可能なショートハンドキー一覧）、`/config` のトグル挙動変更（Enter と Space の両方で選択中の設定を変更）、ロゴ下の起動時 "setup issues" 行を削除、**破壊的インフラコマンドのブロック拡張: `terraform destroy` / `pulumi destroy` / `cdk destroy` を、対象スタックを明示的に依頼していない場合にブロック。`git commit --amend` も当該セッションでエージェントが作成していないコミットに対してはブロック**、多数の修正（サブエージェント起動時の `thinking.disabled.display: Extra inputs are not permitted` 400 エラー、サブエージェント内 WebSearch が空結果を返す問題、vim モードで履歴移動後にカーソルがプロンプト上へ取り残される問題、Windows Terminal の多重ネストサブエージェント高負荷時のフルスクリーンTUI破損、thinking ブロックのみ返したターンが無出力で静かに完了する問題、ユーザーレベルスキルのスラッシュコマンド補完での重複表示、認証要求 MCP サーバーが認証スタブツールをモデルへ露出、tmux チームメイトペインの起動失敗、チームメイト完了時に起動済み背景タスクが kill される問題、スケジュールタスク/Webhook トリガー配信がキーボード入力として扱われる問題 等） |
| **2.1.181** | **`/config key=value` 構文を追加**（プロンプトから任意の設定を変更。例 `/config thinking=false`）、**`sandbox.allowAppleEvents` opt-in 設定**（macOS でサンドボックス内コマンドが Apple Events を送信可能に）、**`CLAUDE_CLIENT_PRESENCE_FILE` 環境変数**（マーカーファイルを指すとモバイルプッシュ通知を抑制）、**バンドル Bun ランタイムを 1.4 へアップグレード**、長い段落のストリーミング改善（最初の改行を待たず行単位で表示）、thinking 中の API 接続断を自動リトライ、**サブエージェントパネル改善: アイドルのサブエージェントは30秒で自動非表示・リストは最大5行＋スクロールヒント**、MCP OAuth ブラウザページのスタイル改善と成功時の自動クローズ、プロンプトキャッシュ/ファイル書き込み/ネットワーク関連の各種修正、Apple Events 対応のための macOS エンタイトルメント追加、新規環境の起動パフォーマンス最適化。**※ v2.1.180・v2.1.182 はスキップ番号** |
| **2.1.179** | **mid-stream（ストリーミング中）の接続断を改善**: 部分レスポンスを生エラー表示せず保持し、スピナーが "running tool" で固まらないよう修正、**WSL2 + Windows Terminal / VS Code のマウスホイールスクロール修正**（2.1.172 のリグレッション）、サンドボックスの `denyRead`/`allowRead` glob が巨大ディレクトリツリーに対して Bash ツール説明文を肥大化させ Linux でセッション不能になる問題を修正、ターン完了直後にフィードバックサーベイが1桁の返信をセッション評価として誤取得する問題を修正、ウェルカム画面に複数のプロモバナーが積み重なる問題を修正（1セッション最大1つ）、`Ctrl+O` でサブエージェント閲覧時にトランスクリプトが表示されない問題を修正、プロンプト入力クリックでサブエージェント/フッターパネルからフォーカスが戻らない問題を修正、リモートセッションのバックグラウンドタスクがターン間で "still running" のまま固まる問題を修正、**リモートセッションのプラグインロード性能を改善** |
| **2.1.178** | **権限ルールにツールパラメータマッチング構文 `Tool(param:value)` を追加**（ツールの入力パラメータに `*` ワイルドカードでマッチ。例: `Agent(model:opus)` で Opus サブエージェントの起動をブロック）、**ネストした `.claude/skills` ディレクトリのスキルが、その配下のファイルで作業する際に自動ロード**（名前衝突時は `<dir>:<name>` 形式で表示され双方が利用可能）、**ネスト `.claude/` の衝突解決**（作業ディレクトリに最も近い agent / workflow / output-style が優先。プロジェクトスコープの workflow 保存は最も近い既存 `.claude/workflows/` を対象）、**auto モード改善: サブエージェントの起動を起動前に分類器が評価**（サブエージェントがレビューを経ずにブロック対象アクションを要求できる抜け穴を解消）、`/doctor` のレイアウト改善（全セクションで一貫したフラットツリー表示・ステータスアイコン明確化・コマンド名のハイライト）、**Dynamic Workflows のトリガー語を紫シマーでハイライトし、"run a workflow" / "workflow:" など明示フレーズでのみ起動**（語の単なる言及では起動しない）、`/bug` が送信前に説明を必須化（モデル拒否テキストを GitHub Issue タイトルに使わない）、**Agent Teams の大改訂: `TeamCreate` / `TeamDelete` ツールを廃止し、`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 有効時は各セッションが暗黙の1チームを持つモデルへ変更（セットアップ不要で `Agent` ツールの `name` パラメータから直接チームメイトをスポーン）**、多数の修正（stale な websocket/OAuth ファイルディスクリプタ継承による OOM クラッシュ、Claude in Chrome の OAuth アカウント不一致での無音接続失敗、非対話実行でディレクトリ修飾名のネストスキルが権限プロンプトでブロックされる問題、サブエージェント関連〔トランスクリプトにツール結果／ライブ進捗を表示・完了処理中に送ったメッセージの欠落・ctrl+b の背景化で最初からやり直しになる問題〕、カスタム API ゲートウェイ起動時に `claude agents` ワーカーが 401 になる問題、`--fallback-model` を尊重しないコンパクション、認証情報更新後も stale キャッシュで失敗し続ける問題、`disallowedTools` の MCP サーバーレベル指定〔`mcp__server` 等〕が無視される問題、vim モードの undo 等）。**※ v2.1.177 はスキップ番号**（公式 changelog は 2.1.176 → 2.1.178） |
| **2.1.176** | **セッションタイトルを会話の言語で生成**（`language` 設定で固定可）、`footerLinksRegexes` 設定（フッターのリンクバッジを正規表現で）、Bedrock クレデンシャルを `Expiration` までキャッシュ、`availableModels` 強制の抜け穴修正（環境変数経由のリダイレクト・`/fast` 切替を阻止）、Opus 4.8 非対応組織で Fable 5 の auto モードが失敗する問題を修正（最良の Opus へフォールバック）、Remote Control の各種修正（モデルのサイレント切替・切断理由の可読化・別アカウントサインインで切断）、多数の背景セッション安定化 |
| **2.1.175** | **`enforceAvailableModels` マネージド設定** — 有効化すると `availableModels` 許可リストが Default モデルにも適用され（不許可に解決される Default は先頭の許可モデルへフォールバック）、ユーザー／プロジェクト設定でマネージドの許可リストを広げられなくなる |
| **2.1.172** | **サブエージェントが自身のサブエージェントを生成可能（最大5階層）**、Amazon Bedrock が `AWS_REGION` 未設定時に `~/.aws` 設定からリージョン読取（`/status` で取得元表示）、`/plugin` マーケットプレイス閲覧に検索バー、`claude_code.lines_of_code.count` OTEL メトリクスに `model` 属性、**1M コンテキストを usage クレジットなしで使用時のセッション恒久停止を修正**（標準上限まで自動コンパクト）、多数の修正（複数画像の処理エラー、agents ビューの30秒ビジースピナー残留、背景エージェントが別ディレクトリ設定を読む問題、`availableModels` 制限がサブエージェント／advisor 等に未適用、`WebFetch(domain:*.example.com)` ワイルドカードのサブドメイン不一致、リモートのチームメモリストア未検出 等）、パフォーマンス改善（長い会話・アイドル時CPU）、[VSCode] PowerShell ツール呼び出しの生JSON表示修正 |
| **2.1.170** | **Claude Fable 5 へのアクセス追加**（Mythos クラスを安全に一般利用可能にしたモデル。2.1.170 へ更新するとアクセス可能になる）、VS Code 統合ターミナル（または Claude Code 環境変数を継承したシェル）から起動したセッションがトランスクリプトを保存せず `--resume` に表示されない問題を修正 |
| **2.1.169** | **`--safe-mode` フラグ / `CLAUDE_CODE_SAFE_MODE`**（カスタマイズを無効化してトラブルシュート）、**`/cd` コマンド**（プロンプトキャッシュを壊さずにセッションの作業ディレクトリを変更）、**`disableBundledSkills` 設定 / `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS`**（バンドルスキルをモデルから隠す）、`claude agents --json` の出力拡張（新フィールド・フィルタ）、`/workflows` がターン中に即座に開く、`TaskCreate` の信頼性向上（自動入力修復）、`CLAUDE.md` 警告閾値がモデルのコンテキストウィンドウに応じてスケール、多数の修正（Up/Down キーが折返し行を飛ばす問題、enterprise MCP ポリシー強制、macOS の claude.ai 認証時 UI ストール、Windows の `claude -p` 遅延、Git Credential Manager 起動時ポップアップ、Remote Control 再接続、フッターヒント非表示、stale な権限/ダイアログプロンプト、ストリーミング中の CPU 使用率削減 等） |
| **2.1.168** | バグ修正・信頼性向上 |
| **2.1.167** | バグ修正・信頼性向上 |
| **2.1.166** | **`fallbackModel` 設定追加**（プライマリモデルが過負荷／利用不可のときに順に試す最大3つのフォールバックモデルを設定。`--fallback-model` が対話セッションにも適用）、**deny ルールのツール名位置で glob パターン対応**（`"*"` で全ツール拒否。allow ルールは非MCPの glob を拒否、deny の未知ツール名は起動時に警告）、**クロスセッションメッセージングの堅牢化**（他 Claude セッションから `SendMessage` で中継されたメッセージはユーザー権限を持たず、受信側は中継された権限要求を拒否・auto モードもブロック）、**`MAX_THINKING_TOKENS=0` / `--thinking disabled` / モデル別 thinking トグルで、既定で思考するモデルの thinking を無効化可能に**（Claude API 経由。3Pプロバイダは不変）、API が想定外の非リトライ可能エラーを返したとき**フォールバックモデルで1回リトライ**（認証・レート制限・リクエストサイズ・トランスポートエラーは即時表面化）、`claude update` がダウンロード前に対象バージョンを通知、`claude agents` のリストにURL入力で該当セッションを絞り込み。多数の修正（画像処理エラーと余分なトークン消費、起動時ワーカー登録中の一時障害でリモートセッションが恒久停止、JetBrains 2026.1+ 端末のちらつき＝同期出力で解消、Kitty キーボードプロトコル端末で Shift+非ASCII が欠落、Windows の PowerShell コマンド検証ハング、macOS で daemon 死後の `claude --bg-pty-host` が100% CPU、voice モードの stale 認証、無効エントリでマネージド設定の残り有効ポリシーが無効化される問題、`allowedMcpServers`/`deniedMcpServers` の `${VAR}` 参照不一致、git worktree に入った背景セッションが再オープンで crash-loop、Ctrl+O トランスクリプトの思考テキスト重複、`/doctor` の矛盾チェック 等） |
| **2.1.165** | バグ修正・信頼性向上 |
| **2.1.163** | **`requiredMinimumVersion` / `requiredMaximumVersion` マネージド設定追加**（バージョンが許可範囲外なら Claude Code が起動を拒否し、承認済みバージョンへ誘導＝組織でのバージョン固定が可能に）、**`/plugin list` コマンド追加**（インストール済みプラグインを一覧表示、`--enabled` / `--disabled` フィルタ付き）、**バックグラウンドセッションが Claude Code 更新後にバックグラウンドで新バージョンへ更新**（更新後にセッションを開いてもコールドリスタート待ちが発生しなくなった）、`/btw` に「`c` でコピー」ショートカット（生 markdown 回答をクリップボードへコピーし貼り付け先で書式維持）、**Stop / SubagentStop フックが `hookSpecificOutput.additionalContext` を返せるように**（フックエラー扱いされずに Claude へフィードバックしてターンを継続）、Skills でコマンド本文の数字直前にリテラル `$` を入れる `\$` エスケープ構文、stdio MCP サーバーが `--resume` 時に hooks/Bash と同じ `CLAUDE_CODE_SESSION_ID` を受け取る、**`claude -p` がバックグラウンドコマンドの未終了で最終結果後に無限ハングする問題を修正**（stdin クローズ後 ~5s で背景シェルを停止）、`claude -p` が Bedrock/Vertex/Foundry で `CI=true`・Anthropic APIキー未設定時に「ANTHROPIC_API_KEY required」で失敗する問題修正、bazel/EDR 保護 Go ワークフローで `$TMPDIR` が全コマンドに上書きされ失敗する問題修正（2.1.154 リグレッション）、Windows で read-only 属性／OneDrive 配下の session-env ディレクトリで「EEXIST」失敗する問題修正、新規 config ディレクトリで起動中にマネージド設定取得が完了すると組織管理権限ルールがセッション全体に適用されない問題修正、agent view を Esc で抜ける際の端末崩れ・数秒ハング修正、フック `if: "Bash(...)"` 条件がサブシェル/バッククォート内のコマンドにもマッチするよう修正、ホームディレクトリパスの deny ルール（例 `Read(~/Desktop/**)`）が `$HOME` 経由参照の Bash をブロックしない問題修正、`/` メニューの組み込みコマンド/スキル説明の明確化など多数 |
| **2.1.162** | **`claude agents --json` に `waitingFor` フィールド追加**（待機中セッションが何でブロックされているか＝例: 権限プロンプト を表示）、**Remote Control が永続フッターのピル表示に**（起動時メッセージから、セッションへのリンク付き常時表示へ変更）、**`/ide` メニュー・`/terminal-setup`・`/scroll-speed` で Windsurf を Devin Desktop に改名**（エディタのリブランドに追随）、`--tools` で Grep/Glob を明示指定するとネイティブビルドで専用検索ツールを提供（従来は無視）、オートコンプリートのスラッシュコマンドはクリックで即実行せずプロンプトに入力（Enterで実行）、`/effort` がデフォルト永続化の確認表示、設定ディレクトリが読み取り専用時の起動ハング修正・WebFetch 許可ルールがプリアプルーブドドメインに効かない問題修正・Windows のバックスラッシュ表記許可ルール不一致修正など多数 |
| **2.1.161** | **`OTEL_RESOURCE_ATTRIBUTES` の値がメトリクスデータポイントのラベルに反映**（team / repo 等のカスタム次元で使用量メトリクスをスライス可能）、**`claude agents` の行が `done/total` を詳細の前に表示**（作業がファンアウトされているとき。peek は最長実行中の項目を表示）、`/mcp` が未サインインの claude.ai コネクタを「Show unused connectors」行に折りたたみ、**並列ツール呼び出しで失敗した Bash が同一バッチの他呼び出しをキャンセルしなくなった**（各ツールが独立して結果を返す）、フルスクリーンで Linux クリップボードが `wl-copy`/`xclip`/`xsel` 対応・PRIMARY セレクションにもコピー、OTel ログイベントが初期化完了前に送出されると無音で破棄される問題修正、`claude mcp` がシークレットを端末出力する問題修正など多数 |
| **2.1.160** | **Dynamic Workflows のトリガー語を `workflow` → `ultracode` に変更**（`workflow` の語では起動しなくなり、自然文での依頼は引き続き有効。トリガー語はプロンプト入力で violet にハイライト）、**シェル起動ファイル（`.zshenv`/`.zlogin`/`.bash_login`）と `~/.config/git/` への書き込み前にプロンプト追加**（意図しないコマンド実行を防止）、**`acceptEdits` モードでコード実行を許す可能性のあるビルドツール設定ファイル（`.npmrc`/`.yarnrc*`/`bunfig.toml`/`.bazelrc`/`.pre-commit-config.yaml`/`.devcontainer/` 等）書き込み前にプロンプト追加**、単一ファイルの `grep`/`egrep`/`fgrep` 後の Edit が別途 Read 不要に、`/effort ultracode` 関連修正、バックグラウンドセッション／エージェント系の多数の修正（計27変更） |
| **2.1.159** | **内部インフラ改善のみ（ユーザー向け変更なし）** |
| **2.1.158** | **Bedrock / Vertex / Foundry 上の Opus 4.7 / 4.8 で auto mode が利用可能に**（`CLAUDE_CODE_ENABLE_AUTO_MODE=1` でオプトイン） |
| **2.1.157** | **`.claude/skills` 配下の plugin を Marketplace 登録なしで自動ロード**＋`claude plugin init <name>` でスケルトン生成、`settings.json` の **`agent` フィールドがディスパッチセッションに反映**（`--agent <name>` で上書き）、`EnterWorktree` がセッション中に Claude 管理 worktree 間を切替、**worktree をエージェント完了時にアンロック**（`git worktree remove`/`prune` で掃除可能）、**ゼロバイト/破損画像でリクエストがクラッシュする問題を修正**、`/config` に「Workflow keyword trigger」設定（"workflow" 語での誤起動を抑止）など多数 |
| **2.1.154** | **Claude Opus 4.8 がデフォルトモデルに昇格** ＋ **Dynamic Workflows（Research Preview、最大1000サブエージェントをファンアウト並列実行）**。`ultracode` 設定（xhigh effort + 自動オーケストレーション）、**Fast mode 価格3倍安化**、リーンシステムプロンプトのデフォルト化、Agent Teams 改善（`! <command>` で背景シェル起動）、macOS 背景エージェントの権限継続、`/model` セッションデフォルト保存 |
| **2.1.153** | GitHub plugin マーケットプレイスに **`skipLfs`** オプション追加（Git LFS ダウンロードをスキップ）、MCP サーバー認証通知の統合（複数の "needs authentication" を1メッセージに集約）、`claude agents` の PR 列表示改善（単一は `PR #N`、複数は `N PRs`） |
| **2.1.152** | **`/code-review --fix`** — レビュー後に reuse / simplification / efficiency 提案をワーキングツリーに適用（旧 `/simplify` は内部的にこれを呼ぶ形へ統合）、Skill フロントマターに **`disallowed-tools`**（スキル活性中に特定ツールを除外）、**`/reload-skills`** コマンド（セッション再起動なしでスキル再スキャン） |
| **2.1.151** | マイナー修正（公式 changelog に詳細記載なし） |
| **2.1.150** | **内部インフラ改善のみ（ユーザー向け変更なし）** — バックエンド最適化・メンテナンス目的のリリース（コミット `39e853e`） |
| **2.1.149** | `/usage` がスキル／サブエージェント／プラグイン／MCP サーバー別の**カテゴリ別内訳**を表示、`/diff` 詳細ビューをキーボードでスクロール、Markdown が GFM タスクリストチェックボックスをレンダリング、エンタープライズ向け **`allowAllClaudeAiMcps`** 設定追加。**セキュリティ修正多数**（PowerShell 権限バイパス、git worktree sandbox allowlist、PWD/OLDPWD/DIRSTACK 変数追跡）、macOS の `find` がファイル/vnode テーブル枯渇させる問題修正 |
| **2.1.148** | v2.1.147 で混入した **Bash ツールが毎回 exit code 127 を返すリグレッション**を緊急修正 |
| **2.1.147** | **`/simplify` を `/code-review` にリネーム** — effort レベル指定 (`/code-review high` 等) で正確性バグを検出、`--comment` で GitHub PR にインラインコメントとして投稿可能。**pin した background sessions がアイドル時も生存維持**＋アップデート時に in-place 再起動。auto-updater にリトライロジック追加、エンタープライズログイン制約強制の不具合修正、コマンド出力で `&` 文字表示不具合修正、プラグインエージェントが Agent type をドロップする問題修正、Windows PowerShell ツール系不具合修正 |
| **2.1.145** | **`claude agents --json`** をスクリプト用に追加、`agent_id` / `parent_agent_id` を OpenTelemetry span に含める、`/plugin` がインストール前に commands/agents/skills/hooks/MCP を表示、フルスクリーンでエージェントパネルがマウス hover/click 対応、MCP prompt コマンドの検証エラー修正、UI フリーズ/トランスクリプト系修正多数 |
| **2.1.144** | **`/resume` バックグラウンドセッション対応** — `claude --bg` や Agent View 経由で起動したバックグラウンドセッションが `/resume` のインタラクティブ一覧に **`bg` タグ付き** で混在表示。バックグラウンド作業の引継ぎが対話セッションと同じ UI で完結。**`/plugin` パネル最終更新日表示** — Marketplace の browse/discover ペインに各プラグインの最終更新日が表示され、メンテ状況を即判断可能。**`/model` セッション単位化** — `/model` は現在のセッションだけにモデル変更を適用するように変更。`d` キーで新規セッション用デフォルトを設定。**他**：背景サブエージェント完了通知の経過時間表示（例 "3h 2m 5s"）、`/extra-usage` → `/usage-credits` リネーム（旧名残存）、`api.anthropic.com` 到達不可時の起動ハング 75s→15s タイムアウト、ターミナル化け修正、MCP/OAuth/バックグラウンドセッション系のバグ修正多数 |
| **2.1.143** | **Plugin dependency enforcement** — プラグイン間の依存関係を宣言的に解決し、不足プラグインの自動インストール／バージョン整合チェック／循環依存検知を行うランタイム強制機構。**`claude project purge` コマンド拡張** — プロジェクト履歴の選択削除（セッション単位・期間指定・パターン指定）を `claude project purge` 配下に統合（v2.1.126 で導入された雛形を本コマンドラインに昇格）。**Projected context cost display**（`/plugin` Marketplace browse の per-turn/per-invocation トークン見積もり）、**worktree.bgIsolation: "none"** 設定（バックグラウンドセッションが worktree を経由せず working copy を直接編集）、**PowerShell -ExecutionPolicy Bypass** デフォルト適用（`CLAUDE_CODE_POWERSHELL_RESPECT_EXECUTION_POLICY=1` で opt-out）、バックグラウンドセッションのアイドル復帰時にモデル/effort を保持 |
| **2.1.140 系** | **Plugin Marketplace 関連変更**（マーケットプレース連携・配布フローの整備）、**`/plugin` コマンド整備**（インストール／削除／一覧／詳細表示）、**`/skills` リアルタイムフィルタ**（タイプしながら絞り込み）、その他 CLI 全般で 13 件の変更 |
| **2.1.139** | **Agent View (Research Preview)** — `claude agents` コマンドまたはセッション内左矢印キー（←）で起動。実行中／入力待ち／完了セッションを一覧表示し、複数バックグラウンドエージェントを横断管理可能（Pro/Max/Team/Enterprise/API 全プラン対応、標準レート制限適用）。**`/goal` コマンド** — 完了条件（goal）を設定すると Claude が自動的にタスクを継続実行 |
| **2.1.138** | `ANTHROPIC_BEDROCK_SERVICE_TIER` 環境変数追加（`default` / `flex` / `priority`）、`/resume` に **PR URL を貼り付けて該当セッションを検索**（GitHub・GitHub Enterprise・GitLab・Bitbucket 対応）、**Remote Control 有効時の「Push when Claude decides」プッシュ通知オプション**（Claude が判断したタイミングで通知）、**`/tui` コマンド追加**（ちらつきなしのフルスクリーン描画）、Bedrock / Vertex / Foundry での 429 エラー修正、MCP **重複コネクタヒント**（同一 URL の claude.ai コネクタ／ローカル定義の重複検知） |
| **2.1.137** | [VSCode] Windows で extension がアクティベーション失敗する問題修正（v2.1.131 と同種の追加修正） |
| **2.1.136** | `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL` で OTel 経由で品質サーベイ回答を集めるエンタープライズ向けセッション品質サーベイ再有効化、`settings.autoMode.hard_deny` で auto モード分類器の無条件ブロックルール（ユーザー意図や allow 例外に関わらず拒否）、`.mcp.json`/プラグイン/claude.ai コネクター由来の MCP サーバーが VS Code/JetBrains/Agent SDK の `/clear` 後に静かに消える問題修正、並行 credential 書き込みで rotate 直後の OAuth トークンが上書きされ再ログイン強制される稀な login loop 修正、複数 MCP サーバー同時 refresh で OAuth refresh トークンが失われ毎日再認証が必要だった問題修正、ツール呼び出し後の redacted thinking ブロックで extended thinking が API 400 を出す問題修正、プロジェクトパスにアンダースコアを含む `--resume`/`--continue` がセッションを見つけられない問題修正、`Edit(...)` 許可ルールがあっても plan モードがファイル書き込みをブロックしない問題修正、WSL2 で xclip/wl-paste が画像読めない場合に PowerShell フォールバックで Windows クリップボードからの画像ペーストが動作、キャッシュクリーンアップが実行中セッションで使用中のバージョンを削除する問題修正、スラッシュコマンドダイアログのフッターヒント・スペーシング・矢印キースタイル統一、bash 出力と markdown コードブロックでの色位置ずれ修正、`@` ファイルピッカーがセッション中に作成したファイル/100エントリ超ディレクトリで見つからない問題修正、`/usage` 週次リセットが時刻を表示していたのを暦日付表示に修正、CJK 端末でのウェルカムバナー overflow 修正、`/insights` クラッシュ修正、`AskUserQuestion` の multi-select 配列回答が破棄される問題修正、その他 30件超のバグ修正・UI 改善（v2.1.134・v2.1.135 はスキップ番号） |
| **2.1.133** | **`worktree.baseRef` 設定（`fresh` \| `head`）** で `--worktree`/`EnterWorktree`/agent-isolation worktree のベース branch を制御。**注: デフォルトは `fresh` に戻り、`EnterWorktree` のベースは `origin/<default>` に再変更**（v2.1.128 以降は local HEAD だった）。未 push commit を保持したい場合は `worktree.baseRef: "head"` を設定。`sandbox.bwrapPath`/`sandbox.socatPath` マネージド設定（Linux/WSL の bubblewrap/socat バイナリパス指定）、`parentSettingsBehavior` 管理者キー（`'first-wins'`/`'merge'`、SDK `managedSettings` をポリシーマージに参加させる）、フックが effort.level JSON フィールドと `$CLAUDE_EFFORT` 環境変数を受け取れるように・Bash ツールでも参照可、focus モード挙動改善、メモリ圧迫時の warm-spare バックグラウンドワーカー解放によるメモリ使用量改善、refresh トークンレースでの並列セッション全 401 dead-end 修正、`Edit`/`Write` のドライブルート（`C:\`）/POSIX `/` 許可ルールが不正にマッチして毎回プロンプトする問題修正、history/session-log ファイルロック compromise 時の未ハンドル `ECOMPROMISED` rejection 修正、conversation compaction 中の Esc 押下でスプリアス "Error compacting conversation" 通知が出る問題修正、MCP OAuth フロー全体（discovery/dynamic client registration/token exchange/refresh）が `HTTP(S)_PROXY`/`NO_PROXY`/mTLS を尊重するよう修正、`--add-dir`/SDK `additionalDirectories` で渡したマップトネットワークドライブで Read/Write/Edit が拒否される問題修正、claude.ai からの Remote Control stop/interrupt がローカル Esc と同等にキャンセルしない問題修正、`/effort` が他の同時セッションの effort を意図せず変更する問題修正、サブエージェントが project/user/plugin スキルを Skill ツール経由で発見できない問題修正、`claude --help` に `--remote-control` フラグを表示、[VSCode] `claudeCode.claudeProcessWrapper` の "Unsupported platform" 修正 |
| **2.1.132** | `CLAUDE_CODE_SESSION_ID` 環境変数を Bash ツールサブプロセスに追加（hooks の `session_id` と一致）、`CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1` でフルスクリーン代替スクリーンレンダラを無効化（端末ネイティブのスクロールバックに会話を残す）、Ctrl+V 画像ペースト中の "Pasting…" フッターヒント、外部 SIGINT（IDE stop ボタン/`kill -INT`）でグレースフルシャットダウン実行（端末モード復元と `--resume` ヒント表示）、ネイティブビルドでの terminal close/SSH disconnect 中の uncaught exception 修正、tool error truncation で絵文字が壊れた `--resume` の `no low surrogate in string` 失敗修正・既破損セッションは load 時にサニタイズ、plan-mode セッション再開時の `--permission-mode` 無視と `ExitPlanMode` 後の plan-mode 再適用失敗修正、laptop sleep/wake/Ctrl+Z/`fg` 後のフルスクリーン空白画面修正、Indic conjunct/ZWJ 絵文字が行ラップしたときのカーソル mid-grapheme 着地修正、vim オペレータが NFD 分解アクセント文字を破損する問題修正、`/` で始まるテキストペーストが silently swallow される問題修正、bracketed paste と focus event/mouse-tracking が干渉してエスケープシーケンスがプロンプトに混入する問題修正、Cursor/VS Code 1.92-1.104 の上流 xterm.js bug によるマウスホイール過速修正、JetBrains 2025.2 端末のスクロールホイールハンドリング修正、`/usage` Ctrl+S が Linux/X11 でクリップボードコピー時にハングする問題修正、`/terminal-setup` の Windows Terminal 矛盾エラー修正、`/effort` ピッカーが `CLAUDE_CODE_EFFORT_LEVEL` を反映しない問題修正、`/status` のデフォルトモデル誤表示修正、スラッシュコマンド autocomplete が ~3-5 件で頭打ちだったのを端末高に応じてスケール、statusline `context_window` トークン数が累積セッション合計を表示していたのを現在のコンテキスト使用量に修正、Alt+T (思考トグル) が iTerm2/Terminal.app デフォルトで効かない問題修正、`claude agents` 経由でバックグラウンドセッションを再開した後の Windows でのキーボード入力 dead 修正、stdio MCP サーバーが非プロトコルデータを stdout に書くと 10GB+ RSS の無限メモリリーク修正、`tools/list` 失敗の MCP サーバーが silently 0 ツールになる問題を 1 回リトライ＋"connected · tools fetch failed" 表示に変更、Bedrock/Vertex で `ENABLE_PROMPT_CACHING_1H` 設定時の 400 エラー修正 |
| **2.1.131** | VS Code extension が Windows でアクティベーション失敗する問題修正（バンドル SDK のハードコードビルドパス、`createRequire` polyfill bug）、Mantle エンドポイント認証が `x-api-key` ヘッダー欠落で失敗する問題修正 |
| **2.1.129** | `--plugin-url <url>` で `.zip` プラグインを URL から取得（セッション限定）、`CLAUDE_CODE_FORCE_SYNC_OUTPUT=1` で同期出力強制有効化（Emacs `eat` 等）、`CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE` で Homebrew/WinGet インストール時にバックグラウンド自動更新＋再起動プロンプト、プラグインマニフェスト `themes`/`monitors` を `experimental` 配下に移行（旧トップレベルは警告）、ゲートウェイ `/v1/models` モデル探索を `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` でオプトイン化（v2.1.126〜v2.1.128 は自動だった）、`Ctrl+R` 履歴ピッカーがデフォルトで全プロジェクト検索に復帰（v2.1.124 以前の挙動、`Ctrl+S` で現セッション/プロジェクト絞込）、サードパーティ展開（Bedrock/Vertex/Foundry/`ANTHROPIC_BASE_URL`）でスピナーヒントが Anthropic 一次サーフェスを指さなくなる、`skillOverrides` 設定が機能（`off`/`user-invocable-only`/`name-only`）、`claude_code.pull_request.count` OTel メトリクスが MCP ツール経由 PR/MR もカウント、ポリシー拒否エラーに API Request ID を含める、未認識 400 ステータスで生 JSON が表示される問題修正、`/clear` 後にターミナルタブタイトルがリセットされない問題修正、`/rename` セッションタイトルチップがダイアログ表示時に消える問題修正、サブエージェント実行中にエージェントパネルが隠れる問題修正（v2.1.122 リグレッション）、Ctrl+G 外部エディタで会話履歴が空白化する問題修正、`/context` のレンダ済み ASCII グリッドが会話に流出する問題修正（約 1.6k トークン節約）、`/agents` ライブラリ矢印キー操作のスクロール改善、`/branch` 成功メッセージに `/resume` 用セッション ID 追加、絵文字入り太字ヘッダーの末尾欠け修正、エンタープライズ/チームの `user:inference` スコープ欠落 OAuth クレデンシャルでサーバー管理設定ポリシーが適用されない問題修正、wake-from-sleep 後の OAuth refresh race による全セッションログアウト問題修正、1 時間プロンプトキャッシュ TTL が無音で 5 分にダウングレードされる問題修正、`/clear`/compact 後の `/effort`/`/model` 切替時のキャッシュミス警告誤表示修正、`Bash(mkdir *)` `Bash(touch *)` 等の許可ルールが in-project パスで効かない問題修正、`deniedMcpServers` の `*://` スキームワイルドカードが大文字小文字混在ホスト名にマッチしない問題修正、voice mode の `--debug` で WebSocket 警告がエラーログ化される問題修正、[VSCode] `/clear` が会話コンテキスト・表示中トランスクリプトをクリアしない問題修正 |
| **2.1.128** | `/color` 引数なしでランダムセッションカラー、`/mcp` で接続済サーバーのツール数表示・0ツールで接続したサーバーをフラグ表示、`--plugin-dir` が `.zip` プラグインアーカイブ受付、`--channels` がコンソール（API key）認証で利用可能（マネージド設定 `channelsEnabled: true` 必要）、`/model` ピッカーで Opus 4.7 重複エントリ統合（"Opus" 表示）、サブプロセス（Bash/フック/MCP/LSP）が `OTEL_*` 環境変数を継承しないよう変更、MCP `workspace` 予約サーバー名化、MCP 再接続時のツール名一覧フラッディング解消（サーバープレフィックスで要約）、SDK ホストの Bash 許可プロンプトに localSettings 永続化サジェスト、`EnterWorktree` が local HEAD からブランチ作成（origin/<default> ではなく未push commit を保持）、auto モード分類器エラー時のヒント追加（リトライ/`/compact`/`--debug`）、多数のバグ修正（フォーカスモード暗転・OSC 9通知・Remote Control・>10MB stdin・MCP 画像取りこぼし・vim NORMAL モード Space・OSC 9;4 進捗ちらつき 等）、headless `--output-format stream-json` の `init.plugin_errors` に `--plugin-dir` 失敗を含める（v2.1.127 はスキップ番号） |
| **2.1.126** | `/model` ピッカーが `ANTHROPIC_BASE_URL` のゲートウェイ `/v1/models` エンドポイントからモデルを一覧表示、`claude project purge [path]` コマンド追加（`--dry-run`/`-y`/`-i`/`--all` 対応）、`--dangerously-skip-permissions` の対象パス拡張（`.claude/`・`.git/`・`.vscode/`・シェル設定ファイル等のバイパス）、WSL2/SSH/コンテナ環境で `claude auth login` の OAuth コードをターミナル貼付可能に、PowerShell 7（Microsoft Store/MSI/.NETグローバルツール版）プライマリシェル検出、2000px超の画像ペースト時の自動ダウンスケール修正、マネージド設定 `allowManagedDomainsOnly` / `allowManagedReadPathsOnly` が無視される問題を修正（v2.1.124・v2.1.125 はスキップ番号） |
| **2.1.123** | `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 設定時の OAuth 認証 401 ループを修正 |
| **2.1.122** | `ANTHROPIC_BEDROCK_SERVICE_TIER` 環境変数（`default` / `flex` / `priority`）、PR URL を `/resume` に貼り付けで該当セッション検索（GitHub・GitLab・Bitbucket・GitHub Enterprise 対応）、`/mcp` で同一URLのclaude.aiコネクター併記、OpenTelemetryの `api_request`/`api_error` 数値属性化、`/branch` フォーク `tool_use ids without tool_result` 修正、Vertex AI/Bedrock の `output_config` エラー修正 |
| **2.1.121** | `alwaysLoad` MCP サーバー設定オプション、`claude plugin prune` コマンド、`/skills` タイプフィルター検索、`PostToolUse` フックが全ツールに対応、フルスクリーンスクロール修正、MCP サーバー起動時のトランジエントエラー自動リトライ（最大3回） |
| **2.1.120** | `/ultrareview` の非対話型スクリプト実行モード追加（`claude ultrareview path/to/changes` 形式、`--json` オプション） |
| **2.1.119** | `/config` 設定永続化（project/local/policy 優先順）、`--from-pr` で GitLab/Bitbucket/GitHub Enterprise 対応、`prUrlTemplate` 設定、`PostToolUse` フックに `duration_ms` 追加 |
| **2.1.118** | `/cost` と `/stats` を `/usage` に統合、Vim ビジュアルモード（`v`/`V`）、カスタムテーマ、Hooks から MCP ツール呼び出し（`type: "mcp_tool"`）、`DISABLE_UPDATES` 環境変数 |
| **2.1.117** | フォークサブエージェント（`CLAUDE_CODE_FORK_SUBAGENT=1`）、`--agent` で `mcpServers` ロード、Native macOS/Linux ビルドで Glob/Grep を bfs/ugrep に置換、Pro/Max の Opus/Sonnet 4.6 デフォルト effort を high に |
| **2.1.116** | `/resume` 大幅高速化（40MB+ で最大 67%）、MCP stdio サーバー起動高速化、`/usage` タブで即時表示、`/terminal-setup` でスクロール感度設定 |
| **2.1.115** | エージェントチームメイトのツール要求時のクラッシュ修正 |
| **2.1.114** | エージェントチームメイトのツール要求時のクラッシュ修正 |
| **2.1.113** | CLI がプラットフォーム別ネイティブバイナリを起動、`sandbox.network.deniedDomains` 追加、`/ultrareview` 高速化、Bash 連鎖 `cd <current-directory> && git` で承認不要に |
| **2.1.112** | "claude-opus-4-7 temporarily unavailable" auto モードエラー修正 |
| **2.1.111** | Claude Opus 4.7 xhigh 提供開始、`/effort` 対話型スライダー、`/ultrareview` コマンド、`/less-permission-prompts` スキル、PowerShell ツール拡大、auto モードに `--enable-auto-mode` 不要化 |
| **2.1.110** | `/tui` コマンド・`/focus` コマンド追加、push 通知ツール、`autoScrollEnabled` 設定、`Ctrl+G` 外部エディタにレスポンス含める設定、テレメトリ無効環境でも session recap 有効化 |
| **2.1.109** | 拡張思考インジケータ改善（回転プログレスヒント追加） |
| **2.1.108** | セッション再開 recap 機能、1時間プロンプトキャッシュ TTL オプトイン、`/model` 切替警告、`/resume` ピッカー改善、メモリフットプリント削減 |
| **2.1.105** | EnterWorktree `path` パラメータ、PreCompact フック、プラグインバックグラウンドモニタ、`/proactive` エイリアス、`/doctor` 改善、WebFetch 改善 |
| **2.1.104** | パーミッション制御強化（ブロック済みツールの明示的承認要求）、システムリマインダー簡素化 |
| **2.1.101** | `/team-onboarding` コマンド、OS CA 証明書ストア信頼、LSP コマンドインジェクション修正 |
| **2.1.98** | Vertex AI 対話型セットアップ、Perforce モード、Monitor ツール、Linux サブプロセスサンドボックス |
| **2.1.97** | Focus ビュー（`Ctrl+O`）、ステータスライン `refreshInterval`、NO_FLICKER 大量修正 |
| **2.1.96** | Bedrock Mantle 認証修正（2.1.94 リグレッション） |
| **2.1.94** | Amazon Bedrock Mantle 対応、デフォルト effort を high に変更、Slack MCP 連携改善、CJK テキスト化け修正 |
| **2.1.92** | Bedrock 対話型セットアップ、`/cost` モデル別内訳、`/release-notes` バージョンピッカー、Write ツール高速化 |
| **2.1.91** | MCP ツール結果永続化オーバーライド、プラグイン実行ファイル同梱、トランスクリプトチェーン修正 |
| **2.1.90** | /powerup コマンド、auto モード境界遵守修正、PowerShell セキュリティ強化 |
| **2.1.89** | PreToolUse defer、PermissionDenied フック、CRLF 二重化修正、autocompact ループ修正 |
| **2.1.84** | Windows PowerShell ツール（プレビュー） |
| **2.1.75** | Opus 4.6 で 1M コンテキスト ウィンドウ |
| **2.1.71** | /loop コマンド、Cron スケジューリング |
| **2.1.59** | 自動メモリ保存、/copy コマンド |
| **2.1.49** | Worktree 隔離、--worktree フラグ |
| **2.1.32** | Claude Opus 4.6、自動メモリ、Agent Teams マルチエージェント |
| **2.1.0** | スキル統合、Vim 拡張、Plan モード、Agent Teams 基盤 |
| **2.0.74** | LSP（Language Server Protocol）ツール |
| **2.0.72** | Claude in Chrome ベータ |
| **2.0.64** | エージェント async 実行、Named sessions（/rename） |
| **2.0.60** | バックグラウンド エージェント サポート |

---

## バージョン別詳細（新しい順）

> **※ 詳細記載は 2.1.176 まで**。2.1.177 以降の各バージョン（〜最新 2.1.322）は上記「全バージョン一覧」を参照してください。

### 2.1.176（2026-06-12 PT）— **会話言語でのセッションタイトル生成 / `availableModels` 強制の堅牢化**

セッションタイトルを会話の言語で自動生成するようになったほか、`availableModels` 許可リストの抜け穴修正、Fable 5 の auto モード修正、Remote Control の安定化を含む大型の修正リリース。

- **セッションタイトルを会話の言語で生成** — `language` 設定で特定言語に固定可能
- **`footerLinksRegexes` 設定** — フッター行に正規表現マッチのリンクバッジを表示（ユーザー／マネージド設定で構成）
- **Bedrock クレデンシャルキャッシュ改善** — `awsCredentialExport` のクレデンシャルを固定1時間でなく `Expiration` までキャッシュ
- **`availableModels` 強制の抜け穴を修正** — エイリアスのモデル選択が `ANTHROPIC_DEFAULT_*_MODEL` 環境変数でブロック対象モデルへリダイレクトされる問題、`/fast` が許可リスト外モデルへ切り替わる場合にトグルを拒否
- **Fable 5 の auto モード修正** — Opus 4.8 非対応の組織で Fable 5 の auto モードが失敗する問題を修正（分類器が利用可能な最良の Opus モデルへフォールバック）
- **Remote Control の各種修正** — web/mobile からの接続でセッションのモデルがサイレント切替される問題、切断通知が数値コードでなく可読な理由を表示、別アカウントにサインインしたときに切断
- その他多数の修正 — フック `if` 条件のツールパスマッチ（`Edit(src/**)`・`Read(.env)` 等）、tmux/SSH 下の `/copy`・クリップボード、`/cd`・worktree 移動後の git ブランチ表示、`claude agents` のウィンドウ操作、背景セッションの安定化（Windows ネットワークパス・ReadOnly デーモン・アイドル後の「認証方式を解決できない」失敗 等）

### 2.1.175（2026-06-11 PT）— **`enforceAvailableModels` マネージド設定**

- **`enforceAvailableModels` マネージド設定** — 有効化すると `availableModels` 許可リストが Default モデルにも適用される。不許可モデルに解決される Default は先頭の許可モデルへフォールバックし、ユーザー／プロジェクト設定がマネージドの `availableModels` リストを拡張できなくなる

### 2.1.174（2026-06-11 PT）— **`wheelScrollAccelerationEnabled` / `/model` ピッカー改善**

- **`wheelScrollAccelerationEnabled` 設定** — フルスクリーンモードでマウスホイールのスクロール加速を無効化
- **`/model` ピッカーの表示改善** — Default が解決するモデルファミリーを隠さず、Max/Team Premium/Enterprise では Opus、Pro/Team では Sonnet、従量課金 API では Opus を独立行として表示
- **Workflow ツール修正** — `agent()` サブエージェントにエージェント単位の attribution ヘッダが欠落する問題を修正
- **[VSCode] `/usage` に使用量内訳** — キャッシュミス・ロングコンテキスト・サブエージェント、スキル/エージェント/プラグイン/MCP 別の内訳を直近24h/7d で表示
- その他修正 — `ANTHROPIC_DEFAULT_SONNET_MODEL` 指定時の `/model` ラベル、Bedrock GovCloud（`us-gov-*`）の推論プロファイルプレフィックス誤り（400エラー）、背景セッションのプロバイダ環境変数継承、git コミットの co-author モデル名、`/advisor` のブロック済みモデル事前選択 等

### 2.1.173（2026-06-10 PT）— Fable 5 モデル名の正規化修正

- **Fable 5 の `[1m]` サフィックス正規化** — Fable 5 は 1M コンテキストを既定で含むため、`[1m]` サフィックスが付いたモデル名を自動的に除去
- Windows でサンドボックスを設定有効化した際の誤った「sandbox dependencies missing」起動警告を修正

### 2.1.172（2026-06-10 PT）— **サブエージェントの多階層生成（最大5階層）**

サブエージェントが自身のサブエージェントを生成できるようになり、エージェントの階層的なファンアウトが可能になったリリース。1M コンテキスト関連の重要修正と多数の安定化も含む。

- **サブエージェントが自身のサブエージェントを生成可能（最大5階層）** — エージェントがさらに下位のサブエージェントへ作業を委任でき、深さ5までの階層的なタスク分解が可能に
- **Amazon Bedrock のリージョン自動読取** — `AWS_REGION` 未設定時に `~/.aws` 設定ファイルからリージョンを読み取り、AWS SDK と同じ優先順位に整合。`/status` でリージョンの取得元を表示
- **`/plugin` マーケットプレイスに検索バー追加** — マーケットプレイスのプラグイン閲覧時に検索でフィルタ可能
- **OTEL メトリクス拡張** — `claude_code.lines_of_code.count` メトリクスに `model` 属性を追加
- **1M コンテキストの恒久停止を修正** — usage クレジットなしで 1M コンテキストを使用するセッションが恒久的にスタックする問題を修正（標準のコンテキスト上限まで自動的にコンパクトして復帰）
- バグ修正多数 — 会話に複数画像が含まれるときの「画像を処理できず削除した」エラー繰り返し、agents ビューでワーカー応答後も最大30秒ビジースピナーが残る問題、背景エージェントがプリウォームされたワーカー上で別ディレクトリのプロジェクト設定（`.mcp.json` 承認・trust）を読む問題、`availableModels` 制限がサブエージェントのモデル上書き／ディスパッチ用モデルピッカー／advisor モデルに適用されない問題、Bedrock の `/model` ピッカーが提供されないモデルを表示し選択でサイレントにモデル変更する問題、`WebFetch(domain:*.example.com)` のワイルドカードドメインルールがサブドメインに一致しない問題、メモリリコールがリモートセッションでマウントされたチームメモリストア（`CLAUDE_MEMORY_STORES`）を見つけられない問題、ワークフロー検証が `Date.now()`/`Math.random()` に言及しただけのスクリプトを誤って拒否する問題 等
- **パフォーマンス改善** — 長い会話でのメッセージ正規化の冗長処理を削減、アイドル時の CPU 使用率削減（`/goal` ステータスチップの 5Hz 再描画停止 等）、Claude in Chrome のブラウザツールを単一バッチで読み込み
- **その他** — 非対話時の Usage Policy 拒否メッセージに新セッション開始／モデル変更の提案を追加、`/code-review` が claude.ai 未サインインでも `ultra` オプションを表示、Remote Control フッター表示を「/rc active」に短縮、リモートセッションでの `/loop` 推奨を停止、[VSCode] PowerShell ツール呼び出しが生 JSON でなく適切なコマンド表示／権限ダイアログでレンダリングされるよう修正・表示シェル出力から ANSI エスケープを除去

> 注: **2.1.171 は欠番**（公式 changelog に記載なし。2.1.170 の次は 2.1.172）。

### 2.1.170（2026-06-09 PT）— **Claude Fable 5 へのアクセス追加**

Mythos クラスを安全に一般利用可能にした新モデル **Claude Fable 5** へのアクセスを追加するリリース。

- **Claude Fable 5 の導入** — Mythos クラスを一般利用向けに安全化したモデルで、「これまで一般提供してきたどのモデルの能力をも上回る」とされる。**2.1.170 へ更新するとアクセス可能**になる（詳細は別シリーズ [Claude Fable 5 徹底解剖](/blog/claude-fable-5-overview/) を参照）
- **バグ修正（セッショントランスクリプト）** — VS Code 統合ターミナル、または Claude Code の環境変数を継承した任意のシェルから起動した際に、セッションがトランスクリプトを保存せず `--resume` に表示されない問題を修正

### 2.1.169（2026-06-08 PT）— **`--safe-mode` / `/cd` コマンド / `disableBundledSkills`**

トラブルシュート用セーフモード、作業ディレクトリ変更コマンド、スキル制御設定を中心とする機能追加＋多数の修正を含むリリース。

- **`--safe-mode` フラグ / `CLAUDE_CODE_SAFE_MODE` 環境変数追加** — カスタマイズ（設定・プラグイン・スキル等）を無効化して起動し、問題の切り分けを容易にする
- **`/cd` コマンド追加** — セッションの作業ディレクトリを**プロンプトキャッシュを壊さずに**新しいディレクトリへ移動できる
- **`disableBundledSkills` 設定 / `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS` 環境変数追加** — バンドルされた組み込みスキルをモデルから隠す
- `claude agents --json` の出力を拡張（新フィールド・フィルタリングオプション）、`claude agents` を並行セッション向けに勧めるヒントを追加
- `/workflows` がターン実行中でも即座に開くように
- `TaskCreate` の信頼性向上（入力の自動修復）
- `CLAUDE.md` の警告閾値がモデルのコンテキストウィンドウサイズに応じてスケール、スキルタグの色コントラスト改善
- 多数の修正: Up/Down 矢印キーが折り返し行をまたいでコマンド履歴を飛ばす問題、再接続時／IDE 設定での enterprise MCP ポリシー強制、リモートセッション再アタッチ時に権限・ダイアログプロンプトが再表示される問題、macOS で claude.ai 認証情報利用時の ~30-50ms UI ストール、Windows でのスラッシュコマンド/スキルスキャン時の `claude -p` 遅延、Windows 起動時の Git Credential Manager ポップアップ、MCPB プラグインキャッシュの無効化、背景エージェントがプロジェクトレベルの環境設定を無視する問題、Remote Control 再接続、ストリーミング・アニメーション中の CPU 使用率削減、フッターヒント非表示、retire→wake サイクルでの背景セッションのフラグ保持 など

### 2.1.168（2026-06-06 PT）

- バグ修正・信頼性向上のみ（公式リリースノートに個別項目の記載なし）

### 2.1.167（2026-06-06 PT）

- バグ修正・信頼性向上のみ（公式リリースノートに個別項目の記載なし）

### 2.1.166（2026-06-06 PT）— **`fallbackModel` 設定 / deny ルールの glob 対応 / クロスセッションメッセージング堅牢化**

フォールバックモデル、権限ルールの glob、マルチセッション安全性を中心とする機能追加＋多数の修正を含むリリース。

- **`fallbackModel` 設定追加** — プライマリモデルが過負荷／利用不可のとき、**順に試す最大3つのフォールバックモデル**を設定できる。`--fallback-model` が**対話セッションにも**適用されるようになった
- **deny ルールのツール名位置で glob パターン対応** — `"*"` で全ツールを拒否できる。allow ルールは非MCPの glob を拒否し、deny ルールの未知ツール名は起動時に警告
- **クロスセッションメッセージングの堅牢化** — 他の Claude セッションから `SendMessage` で中継されたメッセージは**ユーザー権限を持たない**。受信側は中継された権限要求を拒否し、auto モードもこれをブロックする
- **既定で思考するモデルの thinking を無効化可能に** — `MAX_THINKING_TOKENS=0` / `--thinking disabled` / モデル別 thinking トグルが、Claude API 経由で既定思考モデルの thinking を無効化（サードパーティプロバイダ経由は変更なし）
- **API の想定外エラー時にフォールバックモデルで1回リトライ** — 非リトライ可能エラーを返した場合、フォールバックモデルでターンを1回再試行。認証・レート制限・リクエストサイズ・トランスポートエラーは即時表面化
- `claude update` がダウンロード前に**対象バージョンを通知**（従来は無音）
- `claude agents`: リストにURLを入力すると、最初のプロンプトにそのURLを含むセッションに絞り込み
- 多数の修正: 処理不能画像での「image could not be processed」エラーと余分なトークン消費、起動時ワーカー登録中の一時的バックエンド障害でリモートセッションが恒久停止する問題、JetBrains 2026.1+ IDE 端末（IntelliJ/PyCharm/WebStorm 等）のちらつき（同期出力の有効化で解消）、Kitty キーボードプロトコル端末（WezTerm/Ghostty/kitty）で Shift+非ASCII 文字（例 Shift+ä → Ä）が欠落する問題、Windows で kill されたプロセスの子が出力パイプを保持した際の PowerShell コマンド検証ハング、macOS で daemon 死後に `claude --bg-pty-host` が100% CPU で回り続ける問題、`/voice` 切替後に stale な認証チェックが残る問題、無効エントリを含むマネージド設定が残りの有効ポリシーの強制を無音で無効化する問題、`allowedMcpServers`/`deniedMcpServers` の `${VAR}` 参照が一致しない問題、git worktree に入った背景セッションが `claude agents` から再オープンすると「No conversation found」で crash-loop する問題、Ctrl+O トランスクリプト表示の思考テキスト重複、リモートセッション内で `/doctor` が矛盾した「Not inside a remote session」失敗を表示する問題 など

### 2.1.165（2026-06-05 PT）

- バグ修正・信頼性向上のみ（公式リリースノートに個別項目の記載なし）

> 注: **2.1.164 は欠番**（公式 changelog に記載なし）。

### 2.1.163（2026-06-04 PT）— **バージョン固定（requiredMin/MaxVersion）/ `/plugin list` / バックグラウンド自動更新**

組織でのバージョン統制、プラグイン一覧、バックグラウンド更新の体験改善を中心とするリリース。

- **`requiredMinimumVersion` / `requiredMaximumVersion` マネージド設定追加** — バージョンが許可範囲外なら Claude Code が起動を拒否し、承認済みバージョンへ誘導。組織で使用バージョンを固定できる
- **`/plugin list` コマンド追加** — インストール済みプラグインを一覧表示。`--enabled` / `--disabled` フィルタ付き
- **バックグラウンドセッションが Claude Code 更新後にバックグラウンドで新バージョンへ更新** — 更新後にセッションを開いてもコールドリスタート待ちが発生しなくなった
- **`/btw` に「`c` でコピー」ショートカット** — 生 markdown 回答をクリップボードへコピーし、貼り付け先で書式を維持
- **Stop / SubagentStop フックが `hookSpecificOutput.additionalContext` を返せるように** — フックエラー扱いされずに Claude へフィードバックしてターンを継続できる
- **Skills**: コマンド本文で数字の直前にリテラル `$` を入れる `\$` エスケープ構文を追加
- stdio MCP サーバーが `--resume` 時に hooks/Bash と同じ `CLAUDE_CODE_SESSION_ID` を受け取る
- **`claude -p` の修正**: バックグラウンドコマンドが終了しないと最終結果後に無限ハングする問題（stdin クローズ後 ~5s で背景シェルを停止）、Bedrock/Vertex/Foundry で `CI=true`・Anthropic APIキー未設定時に「ANTHROPIC_API_KEY required」で失敗する問題を修正
- bazel/EDR 保護 Go ワークフローで `$TMPDIR` が全コマンドに上書きされ失敗する問題修正（2.1.154 リグレッション）、Windows で read-only 属性／OneDrive 配下の session-env ディレクトリで「EEXIST」失敗する問題修正
- 新規 config ディレクトリで起動中にマネージド設定取得が完了すると組織管理権限ルールがセッション全体に適用されない問題、agent view を Esc で抜ける際の端末崩れ・数秒ハング、フック `if: "Bash(...)"` がサブシェル/バッククォート内コマンドにマッチしない問題、ホームディレクトリの deny ルール（例 `Read(~/Desktop/**)`）が `$HOME` 経由参照の Bash をブロックしない問題などを修正
- `/` メニューの組み込みコマンド/スキルの説明を明確化、サブスクリプション切替サジェストを起動時アナウンス枠に表示

### 2.1.162（2026-06-03 PT）— **`waitingFor` / Remote Control フッター常時表示 / Windsurf→Devin Desktop 改名**

`claude agents` 系の改善と、エディタ連携・起動まわりの修正を中心とするリリース。

- **`claude agents --json` に `waitingFor` フィールド追加** — 待機中セッションが何でブロックされているか（例: 権限プロンプト）を表示
- **`--tools` での Grep/Glob 明示指定が機能** — 埋め込み検索を持つネイティブビルドで、Grep/Glob を明示すると専用検索ツールが提供される（従来はこれらの名前が無音で無視されていた）
- **`/effort` がデフォルト永続化を確認表示** — 選択したレベルが新規セッションのデフォルトとして永続化される場合に確認を表示
- **オートコンプリートのスラッシュコマンドはクリックで即実行しない** — メニューでクリックするとプロンプトに入力され、Enter で実行する挙動に変更
- **Remote Control が永続フッターのピル表示に** — 起動時メッセージではなく、セッションへのリンク付きのフッターピルとして常時表示されるよう変更
- **`/ide` メニュー・`/terminal-setup`・`/scroll-speed` で Windsurf を Devin Desktop に改名** — エディタのリブランドに追随
- 設定ディレクトリが読み取り専用／書き込み不可のときの無音起動ハングを修正（インメモリ設定で起動し、空白画面ではなく起動エラーを表示）
- WebFetch 許可ルールが組み込みプリアプルーブドドメインに適用されない問題を修正（明示的な `WebFetch(domain:...)` の deny/ask/allow がプリアプルーブド自動許可より優先）
- Windows の許可ルールがバックスラッシュ表記（`~\`、`\\server\share`）や大文字小文字違いのパスで一致しない問題、Read の deny ルールが Glob/Grep 結果からファイルを隠さない問題を修正
- そのほか stream-json/SDK セッションでのターン冒頭 Esc 取りこぼし、絵文字混入時の API 400 `no low surrogate in string`、MCP per-server `timeout` の 1000ms 未満値処理、LSP の `workspaceSymbol`、`claude agents` の表示幅／名前列／アタッチ／画像ペースト、起動通知の整理など多数の修正

### 2.1.161（2026-06-02 PT）— **OTEL_RESOURCE_ATTRIBUTES のメトリクスラベル反映 + `claude agents` の done/total 表示**

テレメトリとエージェント表示の改善を含むリリース。

- **`OTEL_RESOURCE_ATTRIBUTES` の値がメトリクスデータポイントのラベルに含まれるように** — team や repo といったカスタム次元で使用量メトリクスをスライスできるようになった
- **`claude agents` の行が `done/total` を詳細の前に表示** — 作業がファンアウトされているときに完了数／総数を表示し、peek では最長実行中の項目を表示
- **`/mcp` が未サインインの claude.ai コネクタを折りたたみ表示** — 一度もサインインしていないコネクタを「Show unused connectors」行の下にまとめる
- **並列ツール呼び出しで失敗した Bash が他をキャンセルしない** — 同一バッチ内の Bash コマンドが失敗しても他の呼び出しはキャンセルされず、各ツールが独立して結果を返す
- フルスクリーンモードでクリップボードが Linux で `wl-copy`/`xclip`/`xsel` を利用、クリップボードと PRIMARY セレクション両方にコピー（ミドルクリック貼り付け対応）
- OpenTelemetry ログイベントがテレメトリ初期化完了前に送出されると無音で破棄される問題を修正
- `claude mcp` の list/get/add がシークレットを端末に出力する問題を修正（`${VAR}` 参照を展開せず、認証ヘッダー・URL シークレットを秘匿）
- そのほか `claude -p` の stdout 破損、`/usage-credits` の再ログイン誤発生、`/autofix-pr` の worktree 誤判定、Windows hooks の bash 明示呼び出し失敗、Write ツール結果レンダリングのクラッシュなど多数の修正

### 2.1.160（2026-06-01 PT）— **セキュリティ強化 + Dynamic Workflows トリガー語変更**

セキュリティ関連のプロンプト追加と、Dynamic Workflows のトリガー語変更を含む27変更のリリース。

- **Dynamic Workflows のトリガー語を `workflow` → `ultracode` に変更** — `workflow` という語ではワークフローが起動しなくなった（自分の言葉で依頼すれば引き続き起動する）。トリガー語はプロンプト入力で violet（紫）にハイライトされる
- **シェル起動ファイルへの書き込み前にプロンプトを追加** — `.zshenv` / `.zlogin` / `.bash_login` および `~/.config/git/` への書き込みは意図しないコマンド実行につながり得るため、書き込み前に確認プロンプトを表示
- **`acceptEdits` モードでビルドツール設定ファイルの書き込み前にプロンプトを追加** — コード実行を許す可能性のある `.npmrc` / `.yarnrc*` / `bunfig.toml` / `.bazelrc` / `.pre-commit-config.yaml` / `.devcontainer/` 等を `acceptEdits` モードでも書き込み前に確認
- **`grep` 閲覧後の Edit が別途 Read 不要に** — 単一ファイルの `grep` / `egrep` / `fgrep` コマンドが read-before-edit チェックを満たすようになった
- **`/effort ultracode` 関連修正** — モデルが xhigh を実行できない場合に dynamic workflows 設定のせいだと誤って表示する問題を修正。ultracode をサポートしないモデルでは ultracode を提示しないように変更
- WSL で copy-on-select が Windows クリップボードに書き込めない問題を修正（OSC 52 ではなく PowerShell interop を使用、MobaXterm 等の OSC 52 非対応端末でも動作）
- サードパーティプロバイダ（Bedrock/Vertex/Foundry）での auto mode 利用不可メッセージを、モデルのせいにするのではなく `CLAUDE_CODE_ENABLE_AUTO_MODE` オプトインを案内するよう修正
- `CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE` を削除（no-op 化）、起動時の JetBrains プラグインインストール提案を削除
- そのほかバックグラウンドセッション／`claude agents`／`claude --bg`／音声モード／Windows 入力応答性／vim モードなど多数の修正（計27変更）

### 2.1.159（2026-05-31 PT）

- **内部インフラ改善のみ（ユーザー向け変更なし）** — 公式リリースノートに "Internal infrastructure improvements (no user-facing changes)" と明記

### 2.1.158（2026-05-30 PT）

- **Auto mode が Bedrock / Vertex / Foundry 上の Opus 4.7 および Opus 4.8 で利用可能に** — `CLAUDE_CODE_ENABLE_AUTO_MODE=1` を設定してオプトイン。サードパーティ展開（Bedrock/Vertex/Foundry）でも、分類器による事前アクションレビュー付きの auto mode が使えるようになった

### 2.1.157（2026-05-29 PT）

v2.1.154 の Opus 4.8 / Dynamic Workflows ロールアウト後の修正版だが、**plugin / worktree 周りで実質的な機能追加**を多数含む。

- **`.claude/skills` 配下の plugin を Marketplace 登録なしで自動ロード** — `claude plugin init <name>` で `.claude/skills` に新規 plugin のスケルトンを生成。`/plugin` 引数のオートコンプリート（サブコマンド／インストール済み plugin 名／既知 Marketplace の plugin）も追加
- **`settings.json` の `agent` フィールドがディスパッチセッションで尊重される** — `--agent <name>` で上書き可能
- **`EnterWorktree` がセッション中に Claude 管理 worktree 間を切替可能に**
- **Claude 管理 worktree をエージェント完了時にアンロック** — `git worktree remove`/`prune` でクリーンアップできるよう変更（30日リテンション後の orphan 化も修正）
- **ゼロバイト/破損画像（paste・MCP・dialog 経由）がリクエストをクラッシュさせる問題を修正** — テキストプレースホルダにフォールバック
- `tool_decision` テレメトリに `tool_parameters`（bash コマンド・MCP/skill 名）を追加（`OTEL_LOG_TOOL_DETAILS=1` 時）
- `/config` に **「Workflow keyword trigger」設定** — プロンプト中の "workflow" 語で動的ワークフローが起動するのを抑止。トリガー語直後の backspace で起動要求を取り消し（alt+w と同等）
- [VSCode] Opus 4.8 で fast mode インジケータが出ない問題、background subagent の Stop が効かない問題を修正
- そのほか `--resume`／`claude agents`／WSL 画像ペースト／長い会話のレンダリング性能など多数の修正

### 2.1.154（2026-05-28 PT、2026-05-29 JST）— **Opus 4.8 デフォルト化 + Dynamic Workflows**

このバージョンが本シリーズで**最大級の機能追加**。Anthropic 公式の Claude Opus 4.8 リリースに合わせた一括展開。

- **Claude Opus 4.8 がデフォルトモデルに昇格** — `/effort xhigh` が高難度タスク向けデフォルト。既存ユーザーの個別設定は保持
- **Dynamic Workflows（Research Preview）** — プロンプトに "workflow" を含めると、Claude が **数十〜最大1000サブエージェント** をバックグラウンドでファンアウト実行・並列ブレスト・収束。`/workflows` で実行状況を確認
- **`ultracode` 設定** — `xhigh effort` + 自動オーケストレーション on を組み合わせた高難度モード
- **Fast mode 価格3倍安化** — Opus 4.8 では「標準レート×2 で2.5倍速」へ（従来は更に高額）
- **リーンシステムプロンプトのデフォルト化** — Haiku / Sonnet / Opus 4.7 以前を **除く** 全モデルで適用
- **Agent Teams 改善** — `claude agents` 内で `! <command>` でバックグラウンドシェルセッション起動、attach / detach 可能。`claude --bg --exec '<command>'` でも同等
- **macOS バックグラウンドエージェントの権限継続** — Privacy & Security に "Claude Code" として統一表示、アップグレード後も付与済み権限を保持
- **`/model` セッションデフォルト保存** — 通常は新規セッションのデフォルトとして保存、`s` キーで現在セッションのみ変更（IDE 動作に一致）
- **`claude agents` autocomplete 改善**

### 2.1.153（2026-05-28 PT）

- GitHub plugin マーケットプレイス: `skipLfs` オプション追加（clone/update で Git LFS ダウンロードをスキップ）
- MCP サーバー認証通知の統合（複数の "needs authentication" 通知を1メッセージに集約）
- `claude agents` の PR 列改善: 単一PRは `PR #N`、複数は `N PRs` 形式で表示

### 2.1.152（2026-05-27 PT）

- **`/code-review --fix`** — レビュー実行後に reuse / simplification / efficiency の提案をワーキングツリーに適用
- 旧 `/simplify` は内部的に `/code-review --fix` を呼び出す形へ統合
- **Skill フロントマターに `disallowed-tools`** — スキル活性中に特定ツールをモデルから除外可能
- **`/reload-skills` コマンド** — セッション再起動なしでスキルディレクトリを再スキャン

### 2.1.151（2026-05-25 PT）

- マイナー修正（公式 changelog に詳細記載なし）

### 2.1.150（2026-05-23 PT）

- **内部インフラ改善のみ（ユーザー向け変更なし）** — 公式リリースノートには "Internal infrastructure improvements (no user-facing changes)" と明記。CLI コマンド・UI・既存挙動の変更はない
- バックエンド最適化・メンテナンスを目的とするリリース。新規バグ修正もこのバージョンでは公開されていない
- コミットハッシュ: `39e853e`

### 2.1.149（2026-05-22 PT）

- **`/usage` カテゴリ別内訳** — スキル／サブエージェント／プラグイン／MCP サーバー別のトークン消費を分解表示。コスト要因の特定が大幅に容易化
- **`/diff` 詳細ビューをキーボードスクロール対応** — マウス不要で長い差分を確認可能
- **GFM タスクリストチェックボックス対応** — Markdown 描画で `- [ ]` / `- [x]` が視覚的に表示
- **エンタープライズ設定 `allowAllClaudeAiMcps`** — claude.ai 由来 MCP コネクタを組織横断で許可するワイルドカード設定
- **セキュリティ修正多数**:
  - PowerShell 権限バイパスの抜け穴
  - git worktree sandbox allowlist の不備
  - `PWD` / `OLDPWD` / `DIRSTACK` の変数追跡における権限解析ギャップ
- macOS で `find` がファイル/vnode テーブルを枯渇させる問題修正
- 各種 UI 修正・権限プロンプト修正

### 2.1.148（2026-05-22 PT）

- v2.1.147 で混入した **Bash ツールが毎回 exit code 127 を返すリグレッション**の緊急修正。バージョン番号は 1 つしか進めなかったが、Bash ベースのワークフロー全停止級の影響だったため即日 hotfix リリース

### 2.1.147（2026-05-21 PT）

- **`/simplify` → `/code-review` リネーム** — コマンド名と挙動を再定義
  - `/code-review [effort]` で **effort レベル**（`standard` / `high` / `xhigh` / `max`）を選択してコード正確性のバグを検出
  - **`--comment` フラグ**で GitHub PR の該当行にインラインコメントとして投稿
  - 旧 `/simplify` の "cleanup-and-fix" 挙動は廃止
- **Pinned background sessions の永続化** — `/pin` でピン留めした背景セッションは、アイドル時もメモリから降ろされず生存維持。Claude Code 本体のアップデートが発生してもそのセッションは **in-place 再起動**で文脈を保持
- **Auto-updater リトライロジック** — 一時的ネットワークエラーを自動リトライし、原因別のエラーカテゴリを報告
- **エンタープライズログイン制約強制** — 組織ポリシーで許可されていない認証フローが通ってしまう不具合修正
- コマンド出力での `&` 文字 HTML エスケープによる表示崩れ修正
- プラグインエージェントが Agent type 情報を伝播しない問題修正
- Windows PowerShell ツール系の複数バグ修正

### 2.1.145（2026-05-19 PT）

- **`claude agents --json`** — Agent View で扱う情報を JSON で出力するフラグ。CI/CD やシェルパイプラインから状態取得・自動化に利用可能
- **OTEL span 拡張** — `agent_id` と `parent_agent_id` を span 属性に含め、サブエージェント階層をテレメトリで追跡可能に
- **`/plugin` インストール前プレビュー** — Marketplace 一覧で各プラグインが提供する commands / agents / skills / hooks / MCP サーバー一覧を**インストール前**に確認可能
- **フルスクリーンでエージェントパネルのマウス操作対応** — hover / click でセッション選択
- **MCP prompt コマンドの検証エラー修正** — 引数を要求しない MCP prompt が誤って「引数不足」エラーを出していた問題修正
- UI フリーズ・トランスクリプト描画系の修正多数

### 2.1.144（2026-05-19 PT / 2026-05-19 JST）

- **`/resume` バックグラウンドセッション対応** — `claude --bg` や Agent View で起動したバックグラウンドセッションが、`/resume` のインタラクティブ一覧と同じピッカーに混在表示されるようになった
  - 各エントリには **`bg` タグ** が付与され、バックグラウンド由来かインタラクティブ由来かを一目で識別可能
  - 「バックグラウンドで走らせていた作業を対話セッションとして引き継ぎたい」「バックグラウンド ↔ インタラクティブの境界を意識せず作業履歴を辿りたい」というユースケースに対応
- **`/plugin` ブラウズパネルの最終更新日表示** — Plugin Marketplace の browse / discover ペインに各プラグインの **最終更新日**が表示
  - メンテナンスが続いているか、放置プラグインかが視覚的に判別できる
  - 信頼性評価の判断材料が増えた
- **`/model` がセッション単位変更に変更** — `/model` は **現在のセッションのみ** にモデル変更を適用する挙動に
  - モデルピッカーで **`d` キーを押す** と、新規セッション用のデフォルトを設定可能
  - 旧挙動は global default を変更していたため、複数並行セッションでの誤適用がしばしば発生していた
- **背景サブエージェント完了通知の経過時間表示** — 例: `"Agent completed · 3h 2m 5s"` のように所要時間を併記
- **`/extra-usage` → `/usage-credits` リネーム** — CLI 全体で "extra usage" 表記を "usage credits" に統一（旧コマンド名は引き続き動作）
- **`api.anthropic.com` 到達不可時の起動ハング修正** — サイドチャネル API 呼び出しのタイムアウトを **75秒 → 15秒** に短縮
- **ターミナル描画系修正** — ウィンドウリサイズイベント取り逃しによる描画化け、長時間セッションでの段階的描画破壊を修正
- MCP / OAuth / バックグラウンドセッション系のバグ修正多数

### 2.1.143（2026-05-15 PT / 2026-05-16 JST）
- **Plugin dependency enforcement** — プラグイン間の依存関係を宣言的に解決するランタイム強制機構
  - プラグインマニフェストの `dependencies` フィールドを参照し、起動時／インストール時に不足プラグインを自動取得
  - バージョン整合性チェック（semver 範囲指定）とバージョン不一致時の警告／インストール拒否
  - 循環依存（A→B→A）を検知してロード時にエラー表示
  - 既存の `claude plugin install` フローと統合され、依存ツリー全体を一括解決
- **`claude project purge` コマンド** — プロジェクト履歴の選択削除を専用コマンド化
  - セッション単位・期間指定・パターン指定で履歴／キャッシュを精密に削除
  - `--dry-run` で削除対象のプレビュー、`-i` で対話的選択、`--all` でプロジェクト全履歴の一括削除
  - v2.1.126 で導入された機能を本格コマンドラインに昇格、プロジェクト切替時のディスク領域回収・機密情報の選択的消去を容易化

### 2.1.140 系
- **Plugin Marketplace 関連変更** — マーケットプレース上のプラグイン配布・連携フロー周辺の整備
- **`/plugin` コマンド整備** — プラグインの **インストール／アンインストール／一覧／詳細表示** を `/plugin` 配下で統一
- **`/skills` リアルタイムフィルタ** — スキル一覧で **タイプしながらの絞り込み（インクリメンタルフィルタ）** に対応
- その他 CLI 全般で **13 件の変更**（バグ修正・UI 改善含む）

### 2.1.139（2026-05-11 PT / 2026-05-12 JST）
- **Agent View (Research Preview)** — 複数バックグラウンドセッションを横断管理する新ビュー
  - 起動方法: ターミナルで `claude agents` 実行、または既存セッション内で **左矢印キー（←）** 押下
  - 表示内容: Session ID / Status（実行中／入力待ち／完了）/ Latest Response / Last Interaction
  - 主な操作: 行選択で最終ターンプレビュー、入力待ちセッションへのインライン返信、Enter でフル会話履歴、`/bg` で既存セッションを Agent View 管理下に、`claude --bg [task]` で新規バックグラウンド起動
  - 提供範囲: Pro / Max / Team / Enterprise / Claude API すべて（標準レート制限）
- **`/goal` コマンド** — 完了条件（goal）を設定すると Claude がその条件を満たすまで **自動的にタスクを継続実行**

### 2.1.138（2026-05-09 JST）
- **`ANTHROPIC_BEDROCK_SERVICE_TIER` 環境変数** — Bedrock の Service Tier を `default` / `flex` / `priority` から選択可能
- **`/resume` への PR URL ペースト検索** — GitHub / GitHub Enterprise / GitLab / Bitbucket の PR URL を貼り付けると、該当セッションを自動検索
- **Remote Control 有効時の「Push when Claude decides」プッシュ通知オプション** — Claude 側がタイミングを判断して通知を送信
- **`/tui` コマンド** — ちらつきのないフルスクリーン描画モードに切替
- **Bedrock / Vertex / Foundry の 429 エラー修正**
- **MCP 重複コネクタヒント** — 同一 URL の claude.ai コネクタとローカル定義の重複を検知してヒント表示

### 2.1.137
- **VS Code extension の Windows アクティベーション失敗を修正** — v2.1.131 と同種の追加修正

### 2.1.136
- **`CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL`** — OpenTelemetry 経由で品質サーベイ回答を収集するエンタープライズ向けに、セッション品質サーベイを再有効化
- **`settings.autoMode.hard_deny`** — auto モード分類器のうち、ユーザー意図や allow 例外に関わらず無条件にブロックするルール
- **`/clear` 後の MCP サーバー喪失修正** — `.mcp.json` / プラグイン / claude.ai コネクター由来の MCP サーバーが、VS Code extension・JetBrains plugin・Agent SDK の `/clear` で静かに消える問題
- **OAuth login loop 修正** — 並行 credential 書き込みで rotate 直後の OAuth トークンが上書きされ、再ログイン強制される稀な問題
- **MCP OAuth refresh トークン喪失修正** — 複数 MCP サーバー同時 refresh で refresh トークンが失われ、毎日再認証が必要だった問題
- **extended thinking の API 400 修正** — ツール呼び出し後の redacted thinking ブロック発行で 400 を返す問題
- **`--resume` / `--continue` のアンダースコアパス問題修正** — プロジェクトパスにアンダースコアを含むセッションが見つからない問題
- **plan モードの Edit 許可ルール尊重修正** — `Edit(...)` の allow ルールがあっても plan モードがファイル書き込みをブロックしない問題
- **WSL2 画像ペースト** — xclip/wl-paste で画像読めないとき PowerShell フォールバックで Windows クリップボードから読み込み
- **キャッシュクリーンアップ競合修正** — 実行中セッションで使用中のバージョンを削除する問題
- **スラッシュコマンドダイアログ UI 統一** — フッターヒント・スペーシング・矢印キースタイル統一、ローディング中のダイアログフレーム即時表示
- **bash / markdown コードブロックの色位置ずれ修正**
- **ReasonML diff の "undefined" アーティファクト修正**
- **worktree 削除後の終了ダイアログ修正** — 誤ったディレクトリで未コミット警告を出す問題
- **`@` ファイルピッカー改善** — セッション中に作成したファイル / 100 エントリ超ディレクトリ / git 管理外ディレクトリでのマッチ
- **fullscreen のツール失敗 click-to-expand 修正** — 出力が truncate されたときのクリック展開
- **Backspace / Ctrl+Backspace 入れ替わり修正** — Ctrl+G で外部エディタを開いた後、persistent extended-key モードの端末で
- **`/usage` 週次リセット表示修正** — 時刻ではなく暦日付表示に
- **CJK 端末ウェルカムバナー overflow 修正**
- **`/insights` クラッシュ修正** — tool calls の input フィールド malformed 時
- **レンダラクラッシュ修正** — ツールの折りたたみ可否がセッション中に変化したとき
- **`plugin.json` の `skills` エントリ修正** — デフォルト `skills/` ディレクトリを隠す問題、ファイルパス指定でエラー表示
- **IDE shell-integration ロックファイル** — `CLAUDE_CONFIG_DIR` を尊重するよう修正
- **コピー時の trailing whitespace 削除**
- **プラグインの uninstall/enable/disable** — slug を case-insensitive にマッチ
- **tool error truncation のサロゲートペア負カウント修正**
- **`CLAUDE_ENV_FILE` SessionStart hooks の env 変数** — `/resume`/`/clear` 後の stale 化修正
- **`/branch` のマルチライン session title** — ペーストされた複数行名のサニタイズ
- **`AskUserQuestion`** — multi-select 配列回答が破棄される問題
- **`/clear <name>` のセッションラベル付与修正**
- **`CronList` 表示** — qualifiers と scheduled prompt の欠落修正
- **マーケットプレイス削除キー** — `r`（retry と衝突）から `d` に変更
- ※ v2.1.134・v2.1.135 はスキップ番号

### 2.1.133
- **`worktree.baseRef` 設定（`fresh` | `head`）** — `--worktree`、`EnterWorktree`、agent-isolation worktree の **ベース branch を制御**。**注: デフォルトは `fresh`（origin/<default> ベース）に戻り、v2.1.128 以降の `EnterWorktree` 仕様（local HEAD ベース）から再変更**。未 push commit を保持したい場合は `worktree.baseRef: "head"` を明示
- **`sandbox.bwrapPath` / `sandbox.socatPath`** — Linux/WSL のマネージド設定で bubblewrap / socat バイナリパスを指定可能
- **`parentSettingsBehavior`** — 管理者 tier の admin キー（`'first-wins'` / `'merge'`）。SDK `managedSettings` をポリシーマージに opt-in
- **フックが effort レベルを取得可能** — `effort.level` JSON フィールド + `$CLAUDE_EFFORT` 環境変数。Bash ツールコマンド内でも `$CLAUDE_EFFORT` を読める
- **focus モード挙動改善**
- **メモリ使用量改善** — メモリ圧迫時に warm-spare バックグラウンドワーカーを解放
- **並列セッション 401 dead-end 修正** — refresh トークンレースで shared credentials が wipe される問題
- **`Edit` / `Write` ドライブルート許可ルール修正** — `C:\` / POSIX `/` がスコープのルールが不正にマッチして毎回プロンプトを出す問題
- **`ECOMPROMISED` unhandled rejection 修正** — history / session-log ファイルロックが clock skew や slow disk で compromise されたとき
- **conversation compaction 中の Esc 押下** — スプリアス "Error compacting conversation" 通知修正
- **MCP OAuth フロー全体のプロキシ尊重** — discovery / dynamic client registration / token exchange / token refresh のすべてで `HTTP(S)_PROXY` / `NO_PROXY` / mTLS が機能
- **マップトネットワークドライブ修正** — `--add-dir` / SDK `additionalDirectories` 渡しで Read/Write/Edit が拒否される問題
- **claude.ai からの Remote Control stop/interrupt 修正** — ローカル Esc と同等にキャンセルしない問題（stuck tool/prompt 中断後にキューメッセージが進まない）
- **`/effort` の sessions 跨ぎ波及修正** — 1 セッションでの変更が他の同時セッションの effort を変える問題
- **サブエージェントのスキル発見修正** — project / user / plugin スキルを Skill ツール経由で発見できない問題
- **`claude --help`** — `--remote-control` を `--remote-control-session-name-prefix` と並列に表示
- **[VSCode]** `claudeCode.claudeProcessWrapper` の "Unsupported platform" 修正（Claude バイナリ非同梱ビルド時）

### 2.1.132
- **`CLAUDE_CODE_SESSION_ID` 環境変数** — Bash ツールサブプロセスに追加（hooks の `session_id` と一致）
- **`CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN=1`** — フルスクリーン代替スクリーンレンダラを無効化し、端末ネイティブのスクロールバックに会話を残す
- **`Ctrl+V` 画像ペースト中の "Pasting…" フッターヒント**
- **外部 SIGINT のグレースフルシャットダウン** — IDE stop ボタン / `kill -INT` で端末モード復元と `--resume` ヒント表示
- **ネイティブビルドの terminal close / SSH disconnect 修正** — uncaught exception
- **`--resume` の絵文字 `no low surrogate in string` 修正** — tool error truncation 起因。既破損セッションは load 時にサニタイズ
- **plan-mode セッション再開修正** — `-p --continue`/`--resume` 時の `--permission-mode` 無視と、`ExitPlanMode` 後の plan-mode 再適用失敗
- **laptop sleep/wake / Ctrl+Z / `fg` 後のフルスクリーン空白画面修正**
- **Indic conjunct / ZWJ 絵文字のカーソル修正** — 行ラップ時の Ctrl+E/A/K/U/矢印キーで mid-grapheme 着地
- **vim オペレータの NFD 文字破損修正** — 分解アクセント文字
- **`/` 始まりテキストペースト修正** — silently swallow / unknown-command reply
- **bracketed paste 修正** — focus event / mouse-tracking との干渉でエスケープシーケンスがプロンプトに混入
- **マウスホイール過速修正** — Cursor / VS Code 1.92-1.104 の上流 xterm.js bug
- **JetBrains IDE 2025.2 端末のスクロールホイール修正** — spurious arrow keys / wrong-direction / runaway acceleration
- **`/usage` Ctrl+S** — Linux/X11 でのクリップボードコピーハング修正
- **`/terminal-setup`** — Windows Terminal で Shift+Enter ネイティブ対応の矛盾エラー修正
- **`/effort` ピッカー** — `CLAUDE_CODE_EFFORT_LEVEL` 環境変数オーバーライドを反映
- **`/status`** — デフォルトモデル誤表示修正
- **スラッシュコマンド autocomplete** — ~3-5 件頭打ちを端末高に応じてスケール
- **statusline `context_window`** — 累積セッション合計から現在のコンテキスト使用量に修正
- **Alt+T 思考トグル修正** — iTerm2 / Terminal.app デフォルト（Option as Meta 無効）でも動作
- **Windows のキーボード入力 dead 修正** — `claude agents` 経由でバックグラウンドセッション再開後
- **stdio MCP サーバー不正出力での無限メモリリーク修正** — 非プロトコルデータを stdout に書くと 10GB+ RSS
- **MCP `tools/list` 失敗時** — silently 0 ツールから 1 回リトライ + "connected · tools fetch failed" 表示
- **claude.ai MCP コネクター表示修正** — 未認可サーバーが "failed" ではなく "needs auth" 表示。headless `-p` モードの非 transient 4xx リトライ抑止
- **スラッシュコマンドダイアログ・`/login`/`/upgrade`/`/extra-usage` のスペーシング統一**
- **`/tui fullscreen` 起動バナー** — メモリ使用量低減・マウスサポート・auto-copy on select の説明追加
- **Bedrock / Vertex 400 エラー修正** — `ENABLE_PROMPT_CACHING_1H` 設定時

### 2.1.131
- **VS Code extension の Windows アクティベーション失敗修正** — バンドル SDK のハードコードビルドパス（`createRequire` polyfill bug）
- **Mantle エンドポイント認証修正** — `x-api-key` ヘッダー欠落

### 2.1.129（旧最新）
- **`--plugin-url <url>`** — `.zip` プラグインアーカイブを URL から取得して現在のセッションのみで使用
- **`CLAUDE_CODE_FORCE_SYNC_OUTPUT=1`** — 同期出力の自動検出を取りこぼすターミナル（Emacs `eat` など）で強制有効化
- **`CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE`** — Homebrew / WinGet インストール時に Claude Code がバックグラウンドで `upgrade` コマンドを実行し、再起動を促す
- **プラグインマニフェスト整理** — `themes` と `monitors` は `"experimental": { ... }` 配下で宣言する形に。トップレベル宣言は引き続き動くが `claude plugin validate` で警告
- **ゲートウェイモデル探索のオプトイン化** — `/model` ピッカーの `/v1/models` 探索は `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` で明示有効化（v2.1.126〜v2.1.128 は自動だった）
- **`Ctrl+R` 履歴ピッカーが全プロジェクト検索に復帰** — v2.1.124 以前の挙動。現プロジェクト/セッションに絞り込みたいときは `Ctrl+S`
- **サードパーティ展開でのスピナーヒント抑制** — Bedrock / Vertex / Foundry / `ANTHROPIC_BASE_URL` ゲートウェイ利用時、Anthropic 一次サーフェスを指すヒントを表示しない
- **`skillOverrides` 設定が動作** — `off` でモデル/`/` から非表示、`user-invocable-only` でモデルからのみ非表示、`name-only` で description を折りたたみ
- **`claude_code.pull_request.count` OTel メトリクスの拡張** — シェルコマンド経由だけでなく MCP ツール経由 PR/MR もカウント
- **ポリシー拒否メッセージに API Request ID** — サポートデバッグが容易に
- **バグ修正多数**:
  - 未認識 400 ステータスエラーで根本メッセージではなく生 JSON が表示される事象
  - `/clear` でターミナルタブタイトルがリセットされない事象
  - `/rename` のセッションタイトルチップが許可/その他ダイアログ表示中に消える事象
  - サブエージェント実行中にエージェントパネルが隠れる事象（v2.1.122 リグレッション）
  - Ctrl+G 外部エディタへのハンドオフでプロンプト上の会話履歴が空白化する事象
  - `/context` がレンダ済み ASCII ビジュアライゼーショングリッドを会話にダンプする事象（呼び出しごとに約 1.6k トークン浪費）
  - `/agents` ライブラリで矢印キーナビゲーション時、リストがビューポート超過時にハイライト中エージェントが見えなくなる事象
  - `/branch` 成功メッセージに新ブランチの `/resume` 用セッション ID が含まれない事象
  - キーキャップ/ZWJ/肌の色絵文字を含む太字ヘッダーがフルスクリーンモードで末尾文字を失う事象
  - `user:inference` スコープを欠く OAuth クレデンシャルを保存したエンタープライズ/チームでサーバー管理設定ポリシーが適用されない事象
  - wake-from-sleep 後の OAuth refresh race により全実行中セッションがログアウトする事象
  - 1 時間プロンプトキャッシュ TTL が無音で 5 分にダウングレードされる事象
  - `/clear` / compact 後に `/effort` / `/model` を変更するとキャッシュミス警告が誤表示される事象
  - `Bash(mkdir *)` / `Bash(touch *)` 等の許可ルールが in-project パスで尊重されない事象
  - `deniedMcpServers` の `*://` スキームワイルドカードが大文字小文字混在ホスト名にマッチしない事象
  - voice mode の `--debug` 中に無害な WebSocket 警告がエラーログとして記録される事象
  - [VSCode] `/clear` が会話コンテキストと表示中トランスクリプトをクリアしない事象

### 2.1.128
- **`/color` ランダムセッションカラー** — 引数なしで `/color` を実行するとランダムにセッションカラーが選ばれる
- **`/mcp` ツール数表示** — 接続済みサーバーごとのツール数を表示。**0 ツールで接続したサーバーをフラグ警告**
- **`--plugin-dir` の `.zip` 対応** — ディレクトリだけでなく `.zip` プラグインアーカイブも受け付ける
- **`--channels` がコンソール（API key）認証で利用可能** — マネージド設定で `channelsEnabled: true` を有効化する必要あり
- **`/model` ピッカー改善** — Opus 4.7 の重複エントリを統合し、現在の Opus を「Opus 4.7」ではなく「Opus」と表示
- **サブプロセスへの `OTEL_*` 環境変数継承を停止** — Bash / フック / MCP / LSP のサブプロセスが CLI 自身の OTLP エンドポイントを引き継がなくなる
- **MCP `workspace` を予約サーバー名に** — 既存の同名サーバーは警告付きでスキップ
- **MCP 再接続時のツール名フラッディング解消** — 再アナウンスはサーバープレフィックスで要約表示
- **SDK ホストに `localSettings` 永続化サジェスト** — Bash 許可プロンプトで「Always allow」が `.claude/settings.local.json` に書き込まれる
- **`EnterWorktree` が local HEAD ベース** — 仕様通り local HEAD から新規ブランチを作成（旧: `origin/<default>`）。**未 push commit が消える事故を解消**
- **auto モード分類器エラーにヒント追加** — リトライ・`/compact`・`--debug` 実行を案内
- **その他バグ修正多数**:
  - フォーカスモードで前の応答が一瞬暗転する事象修正
  - `/exit` 時に Kitty 等で OSC 9 を通知扱いし「4;0;」が表示される事象修正
  - Remote Control のレート制限時の空メッセージを修正
  - `claude -p` への 10MB 超 stdin パイプでクラッシュループ修正
  - フルスクリーンで折り返し行のリンクが非クリッカブルになる事象修正
  - `/plugin` Components パネルで `--plugin-dir` 経由プラグインが「Marketplace not found」表示される事象修正
  - MCP ツール結果が structured content と content blocks 同時返却時に画像を落とす事象修正
  - リスト内コードブロックのコピペで先頭空白が混入する事象修正
  - `/config` のタブナビゲーションでフォーカスが消える事象修正
  - OSC 8 非対応端末でリンクラベルが消える → `label (url)` 形式に
  - 1Mコンテキストモデルで autocompact ウィンドウより小さい時に「Prompt is too long」誤判定修正
  - 並列シェルツールで読み取り専用コマンド失敗時の兄弟キャンセル修正
  - effort 非対応モデルでバナーに「with X effort」が表示される事象修正
  - `/fast` を 3P プロバイダで実行時に無関係スキルへのファジーマッチを修正
  - Bedrock デフォルトモデルが `global.*` に解決されてしまう事象修正
  - vim NORMAL モードの `Space` がカーソル右移動するよう修正（標準 vi 挙動）
  - 進捗インジケータ（OSC 9;4）がツール呼び出し間で点滅消失する事象修正
  - resume 時の `/rename` 失敗・stale な「remote-control is active」表示・stale `installed_plugins.json` の PATH 汚染を修正
  - MCP stdio サーバーで `CLAUDE_CODE_SHELL_PREFIX` 設定時の引数破損修正
  - サブエージェント要約のキャッシュミス修正（`cache_creation` 約3倍削減）
  - `/plugin update` が npm 由来プラグインの新版を検出しない事象修正
  - サブエージェント要約の連続実行抑止（idle時のトークンコストを抑制）
- **headless `--output-format stream-json`**: `init.plugin_errors` が `--plugin-dir` 読み込み失敗も含むように
- ※ v2.1.127 はスキップ番号

### 2.1.126
- **`/model` ピッカーのゲートウェイ対応** — `ANTHROPIC_BASE_URL` で指定したゲートウェイの `/v1/models` エンドポイントからモデル一覧を取得して表示
- **`claude project purge [path]` コマンド追加** — トランスクリプト・タスク・ファイル履歴・設定エントリを一括削除。`--dry-run`（実行せず確認）、`-y`（確認なし）、`-i`（対話）、`--all`（全プロジェクト）に対応
- **`--dangerously-skip-permissions` の対象パス拡張** — `.claude/`・`.git/`・`.vscode/`・シェル設定ファイル等の保護パスへの書き込みプロンプトもバイパスされるよう拡張
- **OAuth コードのターミナル貼付対応** — WSL2 / SSH / コンテナ環境で `claude auth login` の OAuth コードをターミナルに直接貼り付け可能に
- **PowerShell 7 プライマリ検出** — Microsoft Store / MSI / .NET グローバルツール版の PowerShell 7 をプライマリシェルとして検出・利用
- **画像ペースト自動ダウンスケール修正** — 2000px 超の画像ペースト時に自動でダウンスケールする処理の不具合を修正
- **セキュリティ修正** — マネージド設定の `allowManagedDomainsOnly` / `allowManagedReadPathsOnly` が無視されていた問題を修正
- ※ v2.1.124・v2.1.125 はスキップ番号（内部ビルド）

### 2.1.123
- **OAuth 認証 401 ループの修正** — `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` を設定した状態で OAuth 認証が 401 エラーを繰り返してログインできない問題を修正

### 2.1.122
- **`ANTHROPIC_BEDROCK_SERVICE_TIER` 環境変数追加** — Amazon Bedrock 経由利用時に `default` / `flex` / `priority` のサービス階層を選択可能に
- **PR URL を `/resume` に貼り付けで該当セッション検索** — GitHub・GitHub Enterprise・GitLab・Bitbucket の PR URL に対応し、関連セッションの再開が容易に
- **`/mcp` 表示の改善** — 手動追加した MCP サーバーと同 URL の claude.ai コネクターも併記表示するよう修正
- **OpenTelemetry の数値属性化** — `api_request` / `api_error` の数値属性を文字列ではなく数値型で出力するよう修正
- **`/branch` フォーク失敗の修正** — `tool_use ids were found without tool_result blocks` で失敗していた問題を修正
- **Vertex AI / Bedrock `invalid_request_error: output_config` 修正** — マルチクラウド利用時のエラーを解消

### 2.1.121
- **`alwaysLoad` MCP サーバー設定オプション** — MCP サーバー設定で `alwaysLoad` を指定すると、起動時に常時ロードされる
- **`claude plugin prune` コマンド追加** — 不要・未使用のプラグインを一括削除可能に
- **`/skills` タイプフィルター検索** — スキルをタイプ（種別）でフィルターして検索可能に
- **`PostToolUse` フックが全ツールに対応** — これまで一部ツールのみだった `PostToolUse` フックがすべてのツールで発火するように拡張
- **MCP サーバー起動時のトランジエントエラー自動リトライ** — 起動時の一時的なエラーに対し最大 3 回まで自動でリトライ
- **フルスクリーンスクロール修正** — フルスクリーンモードでのスクロール挙動の不具合を修正

### 2.1.120
- **`/ultrareview` 非対話型スクリプト実行モード追加** — `claude ultrareview path/to/changes` の形式で CLI から直接コードレビューを実行可能に
- **`--json` オプション追加** — `/ultrareview` の結果を JSON 形式で出力できるようになり、CI/CD パイプラインや外部ツールとの連携が容易に

### 2.1.119
- **`/config` 設定の永続化** — `~/.claude/settings.json` に保存、project/local/policy の優先順で上書き
- **`prUrlTemplate` 設定** — カスタム コードレビュー URL を定義可能
- **`CLAUDE_CODE_HIDE_CWD` 環境変数** — 起動ロゴでの作業ディレクトリ表示を抑制
- **`--from-pr` 拡張** — GitLab マージリクエスト・Bitbucket プルリクエスト・GitHub Enterprise PR の URL を受付
- **`--print` モードのフロントマター尊重** — エージェントの `tools:` / `disallowedTools:` を反映
- **`--agent <name>` の `permissionMode`** — 組み込みエージェントの定義を尊重
- **PowerShell ツールの自動承認対応** — permission モードで auto-approve 可能に
- **`PostToolUse` / `PostToolUseFailure` フックに `duration_ms` 追加** — ツール実行時間を取得可能
- **サブエージェント / SDK MCP サーバーの並列再構成** — 接続を並列化
- **プラグイン依存解決の改善** — 別プラグインのバージョン制約で固定された場合、最も高い満たすタグへ自動更新
- **OpenTelemetry 拡張** — `tool_result` / `tool_decision` イベントに `tool_use_id` を含める
- **ステータスライン拡張** — stdin JSON に `effort.level` と `thinking.enabled` を追加
- **セキュリティ強化** — `blockedMarketplaces` の `hostPattern` / `pathPattern` 適用を修正
- **バグ修正多数** — CRLF 貼り付けで余分な空行が挿入される問題、kitty キーボードプロトコルで複数行貼り付けが改行を失う問題、Bash ツールが拒否されると Glob/Grep ツールも消える問題、フルスクリーンで上スクロールが下に戻る問題、MCP HTTP の非 JSON 応答での OAuth エラー、Rewind オーバーレイで画像添付が "(no prompt)" 表示、auto モードが plan モードを上書きする問題、`PostToolUse` 非同期フックが空トランスクリプトエントリを生成する問題、Vertex AI でツール検索デフォルト無効化（`ENABLE_TOOL_SEARCH` でオプトイン）、`@`-file タブ補完がプロンプト全体を置き換える問題、macOS Terminal.app 起動時のゴミ文字 `p` 表示、MCP ヘッダーの `${ENV_VAR}` プレースホルダー未置換、MCP OAuth トークン交換時のクライアントシークレット未送信、`/skills` Enter キーがダイアログを閉じてしまう問題、`/agents` 詳細ビューで利用不可ツールが "Unrecognized" と誤表示される問題、Windows でプラグイン MCP サーバーが起動しない問題、`/export` の実セッションモデル表示、verbose 出力設定の永続化、`/usage` プログレスバーのラベル重なり、プラグイン MCP の `${user_config.*}` 任意フィールド参照、`/plan` 既存プラン未反映、`/reload-plugins` / `/doctor` の無効プラグインへのエラー報告、`isolation: "worktree"` のサブエージェントが古い worktree を再利用する問題等を修正

### 2.1.118
- **Vim ビジュアルモード追加** — `v` でビジュアル、`V` でビジュアルラインモード
- **`/cost` と `/stats` を `/usage` に統合**
- **カスタムテーマ** — `/theme` から作成・切替、または `~/.claude/themes/` で JSON 編集
- **Hooks から MCP ツール呼び出し** — `type: "mcp_tool"` で MCP ツールを直接実行
- **`DISABLE_UPDATES` 環境変数** — 全ての更新パスをブロック
- **WSL 設定継承** — `wslInheritsWindowsSettings` で Windows 側のマネージド設定を WSL に継承
- **auto モード `"$defaults"`** — allow / deny / environment にデフォルトを含める指定
- **「Don't ask again」オプション** — auto モード opt-in プロンプトに追加
- **`claude plugin tag`** — リリース git タグ作成（バージョン検証付き）
- **`--continue`/`--resume` の `/add-dir` 対応** — 追加ディレクトリ含むセッションを検索
- **`/color` で claude.ai 同期** — Remote Control 接続時にアクセントカラーを同期
- **`/model` ピッカーの環境変数尊重** — `ANTHROPIC_DEFAULT_*_MODEL_NAME` / `_DESCRIPTION` を反映
- **バグ修正多数** — `/mcp` メニューで `headersHelper` サーバーの OAuth アクション非表示、MCP OAuth トークンの `expires_in` 欠落による毎時再認証、MCP step-up authorization のサイレント更新、MCP OAuth リフレッシュ競合、macOS キーチェーン同時更新の競合、事前失効トークンでのリフレッシュ失敗、Linux/Windows での `~/.claude/.credentials.json` 破損クラッシュ、`CLAUDE_CODE_OAUTH_TOKEN` 環境変数下で `/login` が効かない問題、エージェントタイプフックが非 Stop イベントで失敗する問題、`prompt` フックがエージェントフック検証サブエージェント呼び出しで再発火する問題、`/fork` がフォークごとに親をディスク書き込み、Alt キーコンボでキー入力フリーズ、Remote Control がローカル `model` 設定を上書き、Remote Control セッションが一時的 JWT 更新でアーカイブ等を修正

### 2.1.117
- **フォークサブエージェント外部ビルド有効化** — `CLAUDE_CODE_FORK_SUBAGENT=1` で利用可能
- **エージェントフロントマター `mcpServers` ロード** — `--agent` 経由のメインスレッドセッションで適用
- **`/model` 選択の永続化** — プロジェクトピンに関わらず再起動後も維持
- **`/resume` の大規模セッション要約提案** — 古い大規模セッションの再読み込み前に要約を提示
- **起動高速化** — ローカル / claude.ai MCP サーバー接続を並列化
- **`plugin install` の依存自動補完** — 既存プラグインへの不足依存をインストール
- **マーケットプレイス追加時の依存自動解決** — `claude plugin marketplace add` で実施
- **`cleanupPeriodDays` の対象拡張** — `tasks/` / `shell-snapshots/` / `backups/` も保持期間スイープ対象に
- **OpenTelemetry 拡張** — `user_prompt` に `command_name` / `command_source` 追加
- **Native macOS/Linux ビルド** — Bash 経由で `Glob` / `Grep` を `bfs` / `ugrep` に置き換え
- **Windows 起動高速化** — `where.exe` ルックアップをキャッシュ
- **Pro/Max の Opus/Sonnet 4.6 デフォルト effort を `high` に**
- **バグ修正多数** — Plain-CLI OAuth セッションがトークン期限切れで死ぬ問題（reactive refresh に変更）、`WebFetch` の大規模 HTML ページでのハング、プロキシの HTTP 204 でのクラッシュ、`CLAUDE_CODE_OAUTH_TOKEN` 期限切れ時の `/login` が効かない問題、`Ctrl+_` プロンプト undo の無反応、Bun 下のリモート API リクエストで `NO_PROXY` 無視、低速接続でのエスケープ / リターン誤作動、SDK `reload_plugins` の直列接続、Bedrock application-inference-profile での thinking 無効時 400 エラー、MCP `elicitation/create` の print/SDK モード自動キャンセル、サブエージェント別モデルでのファイルマルウェア警告、バックグラウンドタスクでの idle 再描画ループ、Opus 4.7 `/context` 膨張・早期 autocompact（1M コンテキスト）等を修正

### 2.1.116
- **`/resume` 大幅高速化** — 大規模セッション（40MB+）で最大 67% 高速化
- **MCP 起動高速化** — stdio サーバーで `resources/templates/list` を遅延化
- **フルスクリーンスクロール改善** — `/terminal-setup` でスクロール感度を設定可能
- **思考スピナーのインライン進捗表示** — "still thinking" / "almost done" を表示
- **`/config` 検索のオプション値マッチ** — 例: "vim" で Editor mode を発見
- **`/doctor` を応答中に開ける**
- **`/reload-plugins` とバックグラウンド自動更新で不足依存を自動インストール**
- **Bash ツールの GitHub API レート制限ヒント** — `gh` がレート制限に達するとヒントを表示
- **`/usage` タブの即時 5 時間 / 週次表示**
- **エージェントフロントマター `hooks:`** — `--agent` 実行時にフック発火
- **セキュリティ強化** — サンドボックス auto-allow が dangerous-path チェックをバイパスする問題を修正
- **配布元変更** — `https://downloads.claude.ai/claude-code-releases` に
- **バグ修正多数** — Devanagari/Indic スクリプトの列整列の崩れ、Kitty プロトコル端末での `Ctrl+-` undo 不発火、`Cmd+Left/Right` の行境界ジャンプ、`Ctrl+Z` のラッパープロセス（npx, bun run）経由ハング、インラインモードでのスクロールバック重複、低背端末での検索モーダルオーバーフロー、VS Code 統合ターミナルの空白セル、API 400 cache control TTL 順序エラー、`/branch` の 50MB 超トランスクリプト拒否、`/resume` の大ファイル空表示、`/plugin` Installed タブの重複表示、worktree 進入後の `/update` と `/tui` 等を修正

#### 4月23日 Anthropic 公式ポストモーテム
4月20日前後にユーザーから報告されていた Claude の応答品質低下について、4月23日に Anthropic 公式エンジニアリングブログでポストモーテムが公開されました。原因として以下の3つのバグが特定されたと報告されています。

1. **デフォルト推論努力（reasoning effort）が high → medium に意図せず変更** — 内部設定変更により、本来 high であるべき推論努力レベルが medium にダウングレードされていた
2. **キャッシュクリアバグ** — プロンプトキャッシュのクリア処理に不具合があり、想定外の挙動を引き起こしていた
3. **詳細度プロンプト変更** — 応答の詳細度（verbosity）に関するプロンプト変更が、出力品質に影響を与えていた

Anthropic は影響を受けた全利用者に対し、利用制限（rate limit）リセットを実施しました。

参考リンク: [https://www.anthropic.com/engineering/april-23-postmortem](https://www.anthropic.com/engineering/april-23-postmortem)

### 2.1.115
- **クラッシュ修正** — エージェントチームメイトのツール要求時の権限ダイアログクラッシュを修正

### 2.1.114
- **クラッシュ修正** — エージェントチームメイトのツールアクセス要求時の権限ダイアログクラッシュを修正

### 2.1.113
- **CLI ネイティブバイナリ起動** — プラットフォーム別ネイティブ Claude Code バイナリを optional dependency として配布
- **`sandbox.network.deniedDomains` 追加** — 特定ドメインをブロック可能
- **フルスクリーン拡張** — `Shift+↑/↓` で選択を端を超えて拡張する際スクロール
- **マルチライン入力改善** — `Ctrl+A` / `Ctrl+E` で論理行の先頭 / 末尾へ移動
- **Windows `Ctrl+Backspace`** — 前の単語を削除
- **長 URL のクリック可能化** — 折り返し時も OSC 8 ハイパーリンク維持
- **`/loop` 制御** — Esc で待機中の wakeup をキャンセル、"Claude resuming /loop wakeup" 表示
- **`/extra-usage` の Remote Control 対応**
- **Remote Control クライアントの `@`-file 自動補完取得**
- **`/ultrareview` 高速化** — 並列チェック・diffstat・アニメーション
- **サブエージェントストール検知** — 10 分超のストールで明確なエラーを返す
- **Bash 複数行コメント表示** — 1 行目に複数行コメントがある場合トランスクリプトに全文表示
- **連鎖コマンドの承認不要化** — `cd <current-directory> && git ...` で再プロンプトしない
- **セキュリティ強化** — macOS の `/private/{etc,var,tmp,home}` を危険指定、`env` / `sudo` / `watch` / `ionice` / `setsid` ラッパー検知、`Bash(find:*)` の `-exec` / `-delete` 自動承認停止
- **バグ修正多数** — MCP タイムアウト処理で別呼び出しがタイムアウトを解除する問題、`Cmd-backspace` / `Ctrl+U` の削除方向、インラインコードのパイプによるマークダウンテーブル崩れ、サブエージェント表示中に入力したメッセージの非表示・誤帰属、`dangerouslyDisableSandbox` の権限プロンプトバイパス、`/effort auto` 確認メッセージ、絵文字の "copied N chars" 過剰カウント、Windows での `/insights` `EBUSY` クラッシュ、`CLAUDE_CODE_EXTRA_BODY` effort 400 エラー、`NO_COLOR` でのプロンプトカーソル消失、`ToolSearch` ランキング、再開長コンテキストの compacting 失敗、`plugin install` バージョン競合報告、SDK 画像処理クラッシュ、Remote Control サブエージェントトランスクリプトストリーミング、Opus 4.7 `thinking.type.enabled` 400 エラー等を修正

### 2.1.112
- **クリティカル修正** — auto モードでの "claude-opus-4-7 temporarily unavailable" エラーを修正

### 2.1.111
- **Claude Opus 4.7 xhigh 提供開始** — `/effort` から利用可能
- **Opus 4.7 で auto モード提供** — Max サブスクライバー向け
- **`xhigh` effort レベル追加** — `high` と `max` の間に位置
- **`/effort` 対話型スライダー** — 矢印キーで選択
- **「Auto (match terminal)」テーマオプション** — 端末のモードに合わせる
- **`/less-permission-prompts` スキル** — トランスクリプトをスキャンして許可リスト提案
- **`/ultrareview` コマンド** — 並列マルチエージェントによるコードレビュー
- **auto モードの利用要件緩和** — `--enable-auto-mode` 不要に
- **PowerShell ツール展開** — Windows でロールアウト（`CLAUDE_CODE_USE_POWERSHELL_TOOL` で制御）、Linux/macOS では `=1` で有効化
- **読み取り専用 Bash 改善** — グロブ・安全な `cd && ...` で承認プロンプトを表示しない
- **タイポ補正** — 最も近いサブコマンドを提案（例: `udpate` → `update`）
- **プランファイル名にプロンプト由来の文字列** — 例: `fix-auth-race-snug-otter.md`
- **`/setup-vertex` / `/setup-bedrock` 改善** — パス表示・モデルシード
- **`/skills` トークン数ソート** — `t` キーで切替
- **入力バッファ操作** — `Ctrl+U` でクリア、`Ctrl+Y` で復元
- **`Ctrl+L`** — 全画面再描画＋プロンプトクリア
- **トランスクリプトフッター** — `[`（dump）と `v`（editor）ショートカット表示
- **headless `--output-format stream-json`** — `plugin_errors` を含める
- **`OTEL_LOG_RAW_API_BODIES` 環境変数追加** — デバッグ用
- **v2.1.110 の非ストリーミングフォールバックリトライ上限を取り消し**
- **バグ修正多数** — iTerm2 + tmux のターミナルティアリング、`@` 補完のプロジェクト全再スキャン、編集後の LSP 診断遅延表示、`/context` 余分な空行、`/clear` でのセッション名喪失、プラグインエラーハンドリング改善、Claude が存在しない `commit` スキルを呼ぶ問題、誤った "GitHub API rate limit" ヒント、`CLAUDE_ENV_FILE` がコメント行で終わる問題、Windows での `CLAUDE_ENV_FILE` 適用とパスケース正規化等を修正

### 2.1.110
- **`/tui` コマンドと `tui` 設定** — `/tui fullscreen` で同セッションのまま flicker-free レンダリングへ切替
- **プッシュ通知ツール** — Remote Control + 「Push when Claude decides」設定有効時、Claude がモバイル通知を送信可能
- **`Ctrl+O` の動作変更** — normal と verbose トランスクリプト切替のみに、focus ビューは新コマンド `/focus` で切替
- **`autoScrollEnabled` 設定追加** — フルスクリーンモードで会話の自動スクロールを無効化可能
- **`Ctrl+G` 外部エディタにレスポンス含める設定** — `/config` から有効化
- **`/plugin` Installed タブ改善** — 注意要・お気に入りが上位、無効項目は折りたたみ、`f` でお気に入り
- **`/doctor` のスコープ警告** — 同じ MCP サーバーが複数スコープで異なるエンドポイントの場合警告
- **`--resume` / `--continue` のスケジュールタスク復活** — 期限切れでなければ復元
- **Remote Control 拡張** — `/context` / `/exit` / `/reload-plugins` がモバイル / web から動作
- **Write ツールの IDE 編集通知** — IDE diff で承認前にユーザーが編集した場合モデルに通知
- **Bash ツールタイムアウト適正化** — ドキュメント記載の最大値を強制
- **SDK / headless の分散トレース連携** — `TRACEPARENT` / `TRACESTATE` を環境から読み取り
- **session recap のテレメトリ無効環境対応** — Bedrock / Vertex / Foundry / `DISABLE_TELEMETRY` 環境でも有効化、`/config` または `CLAUDE_CODE_ENABLE_AWAY_SUMMARY=0` でオプトアウト
- **バグ修正多数** — SSE/HTTP 接続中断時の MCP ツール呼び出しハング、API 到達不能時の非ストリーミングフォールバックリトライによる数分ハング、focus モードでの session recap 等のシステム表示欠落、選択中・ツール実行中のフルスクリーン CPU 過負荷、マーケットプレイスエントリが依存を省略した場合の `plugin install` の依存無視、`disable-model-invocation: true` スキルが `/<skill>` mid-message で失敗する問題、`--resume` で実行中・異常終了セッションの最初のプロンプトが `/rename` 名の代わりに表示される問題、マルチツール呼び出しターン中のキューメッセージ二重表示、サブエージェントトランスクリプトを含むセッションディレクトリ全削除、CLI 再起動後（`/tui`、provider セットアップウィザード等）のキー入力ドロップ、macOS Terminal.app 等同期出力非対応端末での起動時表示崩れ、信頼できないファイル名による「Open in editor」のコマンドインジェクション対策、`PermissionRequest` フックの `updatedInput` が `permissions.deny` 規則に再評価されない問題（`setMode:'bypassPermissions'` 更新が `disableBypassPermissionsMode` を尊重）、`PreToolUse` フック `additionalContext` のドロップ、stdio MCP サーバーのゴミ非 JSON 行による切断（v2.1.105 リグレッション）、`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` / `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` 設定時の余分な Haiku リクエスト、パイプ（非 TTY）Ink 出力の単一広い行による過大メモリ確保、フルスクリーンモーダルでの `/skills` メニュースクロール、Remote Control セッション期限切れ時のジェネリックエラー、claude.ai からの Remote Control セッション名前変更がローカル CLI に反映されない問題等を修正

### 2.1.109（旧最新）
- **拡張思考インジケータ改善** — 長い操作中に回転するプログレスヒントを表示し、思考中の状態がより分かりやすくなった

### 2.1.108
- **セッション再開 recap 機能** — セッション再開時にコンテキストの要約（recap）を自動提供。`/config` で設定可能、`/recap` で手動実行、`CLAUDE_CODE_ENABLE_AWAY_SUMMARY` 環境変数で強制可能
- **1時間プロンプトキャッシュ TTL** — `ENABLE_PROMPT_CACHING_1H` 環境変数で API キー・Bedrock・Vertex・Foundry で 1 時間キャッシュにオプトイン可能（`FORCE_PROMPT_CACHING_5M` で 5 分 TTL 強制も可能）
- **スラッシュコマンドのスキル経由発見** — モデルが `/init`、`/review`、`/security-review` 等のスラッシュコマンドを Skill ツール経由で発見・実行可能に
- **`/undo` エイリアス** — `/rewind` のエイリアスとして `/undo` を追加
- **`/model` 切替警告** — 会話中のモデル切り替え前に「次の応答は全履歴をキャッシュなしで再読み込み」と警告表示
- **`/resume` ピッカー改善** — 現在のディレクトリのセッションをデフォルト表示（`Ctrl+A` で全プロジェクト表示に切替）
- **メモリフットプリント削減** — ファイル読み込み・編集・シンタックスハイライティングの言語文法をオンデマンド読み込みに変更
- **エラーメッセージ改善** — サーバーレート制限とプラン使用制限を区別、5xx/529 エラーは status.claude.com リンク表示、不明なスラッシュコマンドは最も近い候補を提案
- **verbose インジケータ** — 詳細トランスクリプト表示時に「verbose」インジケータを追加（`Ctrl+O`）
- **プロンプトキャッシュ無効化時の警告** — `DISABLE_PROMPT_CACHING*` 環境変数でキャッシュ無効化されている場合、起動時に警告表示
- **バグ修正多数** — `/login` コードプロンプトでペーストが機能しない問題（v2.1.105 回帰）、テレメトリ無効化時のキャッシュ TTL フォールバック、`language` 設定時の発音区別記号削除問題、Remote Control セッションタイトル上書き問題等を修正
- ※ v2.1.106 は内部ビルド番号としてスキップ（未公開）

### 2.1.105
- **EnterWorktree `path` パラメータ** — 既存リポジトリの worktree に切り替え可能に
- **PreCompact フック** — 終了コード 2 または `{"decision":"block"}` を返して compaction をブロック可能
- **プラグインバックグラウンドモニタ** — トップレベル `monitors` マニフェストキーでセッション開始時またはスキル実行時に自動アーム
- **`/proactive` エイリアス** — `/loop` のエイリアスとして追加
- **API ストリーム停止処理改善** — データなし 5 分後にアボートし、ストリーミングなしで再試行（無期限ハング防止）
- **`/doctor` 改善** — ステータスアイコン付きレイアウト、`f` キーで Claude が報告された問題を修正可能に
- **WebFetch 改善** — 取得ページから `<style>`/`<script>` を削除し、CSS が重いページでもテキストに到達しやすく
- **スキル説明上限引き上げ** — 250 文字から 1,536 文字に拡大、説明が切断されている場合は起動時に警告
- **Worktree クリーンアップ改善** — PR が squash-merge された worktree を適切に削除
- **バグ修正多数** — キューに入れたメッセージの画像ドロップ、長い会話でのプロンプト入力の画面空白、ASCII アート先頭空白の切り詰め、Alt+Enter 改行挿入の回帰（v2.1.100）、stdio MCP サーバーの不正形式出力でのハング、429 レート制限の生 JSON 表示等を修正

### 2.1.104
- **パーミッション制御の強化** — パーミッション設定でブロックされているツール呼び出しについて、自動実行せず明示的なユーザー承認を要求するように変更（意図しない外部アクションの防止）
- **システムリマインダープロンプトの簡素化** — システムリマインダーのバリエーションを 4 種類から 2 種類に削減し、一貫性を向上
- ※ v2.1.102・v2.1.103 は内部ビルド番号としてスキップ（未公開）

### 2.1.101
- **`/team-onboarding` コマンド追加** — ローカルの Claude Code 利用状況からチームメイト向けオンボーディングガイドを自動生成
- **OS CA 証明書ストアをデフォルトで信頼** — エンタープライズ TLS プロキシが追加設定なしで動作（`CLAUDE_CODE_CERT_STORE=bundled` でバンドル CA のみに切替可能）
- **LSP コマンドインジェクション脆弱性修正** — `which` フォールバックでのコマンドインジェクションを修正（セキュリティ）
- `/ultraplan` やリモートセッション機能が Web 側セットアップなしにデフォルトのクラウド環境を自動作成
- brief モードでプレーンテキスト応答時に 1 回リトライするよう改善
- tool-not-available エラーで理由と対処法を説明するよう改善
- レート制限リトライメッセージでどの制限に引っかかったかとリセット時刻を表示
- `claude -p --resume <name>` が `/rename` や `--name` 設定のセッションタイトルを受付
- 長いセッションでの仮想スクローラーメモリリーク修正
- `--resume`/`--continue` で大規模セッションの会話コンテキストが失われる問題を修正
- ハードコードされた 5 分リクエストタイムアウトが `API_TIMEOUT_MS` に関係なく遅いバックエンドを中断する問題を修正
- `--setting-sources` で `user` を含まない場合に 30 日超の会話履歴が削除される問題を修正
- サブエージェントが動的追加された MCP サーバーの MCP ツールを継承しない問題を修正
- `RemoteTrigger` ツールの `run` アクションが空ボディでサーバーに拒否される問題を修正
- Grep ツールの組み込み ripgrep バイナリパスが古くなった場合に ENOENT → システム `rg` にフォールバック
- `/resume` ピッカーの複数の問題を修正
- `ctrl+]`、`ctrl+\`、`ctrl+^` キーバインドが Terminal.app 等で発火しない問題を修正
- **[VSCode]** チャット入力下のファイル添付がエディタタブクローズ時にクリアされない問題を修正

### 2.1.98
- **Google Vertex AI 対話型セットアップウィザード** — GCP 認証、プロジェクト・リージョン設定、認証情報検証、モデルピニングをガイド
- **`CLAUDE_CODE_PERFORCE_MODE` 環境変数追加** — Edit/Write が読み取り専用ファイルで `p4 edit` ヒント付きエラーを返す
- **Monitor ツール追加** — バックグラウンドスクリプトからのイベントストリーミング用
- **Linux サブプロセスサンドボックス追加** — PID 名前空間分離、セッションごとのスクリプト実行数制限
- **Bash ツール権限バイパス修正** — バックスラッシュエスケープされたフラグが読み取り専用として自動許可される脆弱性を修正（セキュリティ）
- **複合 Bash コマンドの安全チェックバイパス修正**（セキュリティ）
- `/dev/tcp/...` や `/dev/udp/...` へのリダイレクトが自動許可ではなくプロンプト表示に修正
- ストリーミング応答のストール時にフォールバックせずタイムアウトする問題を修正
- 429 リトライが小さな `Retry-After` 値で全試行を約 13 秒で消費する問題を修正（指数バックオフ適用）
- kitty キーボードプロトコル有効時に xterm/VS Code で大文字が小文字に変換される問題を修正
- `/export` が絶対パスや `~` を尊重せず、拡張子を `.txt` に書き換える問題を修正
- MCP HTTP/SSE 接続で約 50MB/時の未解放バッファ蓄積を修正（2.1.97）
- エージェントチームメンバーが `--dangerously-skip-permissions` 使用時にリーダーの権限モードを継承しない問題を修正

### 2.1.97
- **Focus ビュートグル（`Ctrl+O`）追加** — NO_FLICKER モードでプロンプト・1 行ツールサマリー・最終応答を表示
- **ステータスライン `refreshInterval` 設定追加** — N 秒ごとにステータスラインコマンドを再実行
- **Cedar ポリシーファイルのシンタックスハイライト追加**
- CJK 句読点の後でも `/` や `@` 補完がトリガーされるよう改善（日本語入力でスペース不要に）
- コンテキスト残量少警告が永続行ではなく一時フッター通知に変更
- NO_FLICKER モードの大量修正（クラッシュ、メモリリーク、Windows Terminal スクロール、CJK テキストコピー文字化け等）
- `--dangerously-skip-permissions` が保護パスへの書き込み承認後に accept-edits モードにダウングレードされる問題を修正
- auto/bypass-permissions モードでサンドボックスネットワークアクセスプロンプトを自動承認
- Bash ツール権限の env 変数プレフィックスとネットワークリダイレクトチェック強化
- Bedrock SigV4 認証が空文字列設定時に失敗する問題を修正（GitHub Actions）
- ワークツリー分離サブエージェントが作業ディレクトリを親セッションに漏洩する問題を修正

### 2.1.96
- **Bedrock 認証エラー修正** — `AWS_BEARER_TOKEN_BEDROCK` または `CLAUDE_CODE_SKIP_BEDROCK_AUTH` 使用時に `403 "Authorization header is missing"` でリクエストが失敗する問題を修正（2.1.94 でのリグレッション）

### 2.1.94
- **Amazon Bedrock Mantle 対応** — `CLAUDE_CODE_USE_MANTLE=1` を設定することで Mantle 経由の Bedrock を利用可能に
- **デフォルト effort レベル変更** — API キー、Bedrock/Vertex/Foundry、Team、Enterprise ユーザーのデフォルトが「medium」から「high」に変更（`/effort` で制御可能）
- **Slack MCP 連携改善** — send-message ツール呼び出し時にクリック可能なチャンネルリンク付きのコンパクトな `Slacked #channel` ヘッダーを表示
- **プラグインスキル改善** — `"skills": ["./"]` で宣言されたスキルがディレクトリ名ではなくフロントマターの `name` を呼び出し名として使用
- **フック機能追加** — `keep-coding-instructions` フロントマターフィールド対応、`hookSpecificOutput.sessionTitle` で `UserPromptSubmit` フックからセッションタイトル設定可能に
- 429 レート制限で長い `Retry-After` ヘッダー返却時にエージェントがスタックして見える問題を修正
- macOS で Console ログインがキーチェインロック時に無言で失敗する問題を修正（`claude doctor` で診断可能に）
- プラグインスキルの YAML フロントマターで定義されたフックが無視される問題を修正
- 長時間セッションでスクロールバックに同じ diff が繰り返し表示される問題を修正
- **CJK およびマルチバイトテキストが UTF-8 シーケンス分割時に U+FFFD に化ける問題を修正**
- `--resume` が他のワークツリーのセッションを直接再開できるように改善

### 2.1.92
- **`forceRemoteSettingsRefresh` ポリシー設定追加** — CLI 起動時にリモート管理設定の取得完了までブロックし、取得失敗時は終了する fail-closed 方式
- **Bedrock 対話型セットアップウィザード** — ログイン画面で「3rd-party platform」選択時に AWS 認証、リージョン設定、資格情報検証、モデルピン留めをガイド
- **`/cost` のモデル別・キャッシュヒット内訳表示** — サブスクリプションユーザー向けに詳細なコスト内訳を表示
- **`/release-notes` が対話型バージョンピッカーに** — バージョンを選んでリリースノートを確認可能に
- **Remote Control セッション名のデフォルトプレフィックス** — ホスト名を使用、`--remote-control-session-name-prefix` で上書き可能
- **プロンプトキャッシュ期限切れ通知** — Pro ユーザーがセッションに戻った際、次のターンで送信される非キャッシュトークン数をフッターに表示
- 大きなファイルに対する Write ツールの diff 計算速度が **60% 向上**（タブ/`&`/`$` を含むファイル）
- tmux ウィンドウ強制終了後にサブエージェント生成が失敗する問題を修正
- 拡張思考が空白のみのテキストブロックを生成した際の API 400 エラー修正
- フルスクリーンモードのスクロールバックで同じメッセージが重複表示される問題を修正
- `/tag` コマンドと `/vim` コマンドを削除（vim モード切替は `/config` → Editor mode から）

### 2.1.91
- **MCP ツール結果の永続化オーバーライド** — `_meta["anthropic/maxResultSizeChars"]` アノテーション（最大 500K）により、DB スキーマ等の大きな結果がトランケーションされずに通過可能に
- **`disableSkillShellExecution` 設定追加** — スキル・カスタムスラッシュコマンド・プラグインコマンドでのインラインシェル実行を無効化
- **ディープリンクでの複数行プロンプト対応** — `claude-cli://open?q=` でエンコードされた改行（`%0A`）が拒否されなくなった
- **プラグインの実行ファイル同梱** — プラグインが `bin/` 以下に実行ファイルを配置し、Bash ツールからベアコマンドとして呼び出し可能に
- `--resume` 時に非同期トランスクリプト書き込み失敗で会話履歴が失われる可能性のあるトランスクリプトチェーン断絶を修正
- iTerm2、kitty、WezTerm、Ghostty、Windows Terminal で `cmd+delete` が行頭まで削除しない問題を修正
- Edit ツールがより短い `old_string` アンカーを使用し、出力トークンを削減

### 2.1.90
- `/powerup` コマンド追加 — アニメーション デモ付きのインタラクティブ レッスンで Claude Code の機能を学習
- `CLAUDE_CODE_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE` 環境変数追加（オフライン環境向け）
- `.husky` を保護ディレクトリに追加（acceptEdits モード）
- **auto モードがユーザーの明示的な境界（「push しないで」等）を無視する問題を修正**
- レート制限ダイアログの無限ループ クラッシュ修正
- `--resume` 時の deferred tools/MCP サーバーでの完全キャッシュ ミス修正（v2.1.69 リグレッション）
- PostToolUse format-on-save フック後の連続 Edit/Write エラー修正
- PowerShell セキュリティ強化: 末尾 `&` バイパス、アーカイブ展開 TOCTOU、パース失敗時の deny ルール劣化修正
- `Get-DnsClientCache` と `ipconfig /displaydns` を auto-allow から除外（DNS キャッシュ プライバシー）
- MCP ツール スキーマ キャッシュ最適化、SSE 大規模フレーム線形処理化
- `/resume` プロジェクト セッション並列読み込み改善

### 2.1.89
- `PreToolUse` フックに `"defer"` パーミッション判定追加 — ヘッドレス セッション一時停止対応
- `CLAUDE_CODE_NO_FLICKER=1` 環境変数（alt-screen レンダリング）
- `PermissionDenied` フック追加（`{retry: true}` でリトライ可能）
- 名前付きサブエージェントを `@` メンション候補に追加
- `MCP_CONNECTION_NONBLOCKING=true` で `-p` モード時の MCP 接続待機スキップ
- **`/buddy` コマンド追加**（エイプリルフール イースターエッグ、4月1日以降も動作継続）
  - 入力ボックスの横に ASCII アートの小さな生き物（Companion）を常駐表示
  - 生き物の種類はランダム割り当て（ゴースト、子猫、タコなど）、固有名も自動付与（Cinder, Waffleth 等）
  - コーディング中のイベントに反応して吹き出しでコメント（`post_response` / `addressed` / `pet` トリガー）
  - `"companionEnabled": true/false`（settings.json）で有効・無効切り替え可能
  - Bedrock 環境では動作しない制限あり、吹き出しは英語のみ（多言語対応は未実装）
- **Edit/Write ツールが Windows で CRLF を二重化する問題を修正**
- **CJK/絵文字を含むプロンプト履歴が 4KB 境界でドロップされる問題を修正**
- **Windows Terminal Preview 1.25 で Shift+Enter が送信になる問題を修正**
- **Windows PowerShell 5.1 で stderr プログレス出力が失敗と誤報告される問題を修正**
- `StructuredOutput` スキーマ キャッシュ バグ修正（複数スキーマ時 ≈50% 失敗率）
- 長時間セッションでの大規模 JSON 入力メモリ リーク修正
- autocompact スラッシュ ループ修正（3回連続上限到達でエラー停止）
- ネストされた CLAUDE.md の長セッション再注入修正
- LSP サーバー クラッシュ後のゾンビ状態修正（自動再起動化）
- 1GB 超ファイルへの Edit ツール OOM クラッシュ修正
- **思考サマリーがインタラクティブ セッションでデフォルト非生成に変更**
- `Edit` が `Bash` で閲覧済みファイルに別途 `Read` なしで動作するよう変更

### 2.1.87
- Cowork Dispatch でメッセージが配信されない問題を修正

### 2.1.86
- `X-Claude-Code-Session-Id` ヘッダー追加
- `.jj` と `.sl` を VCS 除外リストに追加
- ファイル操作のアウト・オブ・メモリ クラッシュ修正
- Terminal 設定ファイルの不要な書き込み削除
- ファイル読み込み時の JSON エスケープ不要化によるトークン削減

### 2.1.85
- 条件付きフック `if` フィールド追加
- MCP OAuth RFC 9728 サポート
- ToolSearch の改善
- Pre/PostToolUse フック強化

### 2.1.84
- **PowerShell ツール追加**（Windows オプトイン プレビュー）
- TaskCreated フック追加
- WorktreeCreate HTTP サポート
- MCP ツール説明 2KB 上限
- Prompt キャッシュ最適化

### 2.1.83
- **Transcript 検索機能追加**
- `managed-settings.d/` ドロップイン ディレクトリ
- CwdChanged / FileChanged フック イベント追加

### 2.1.81
- `--bare` フラグ追加
- `--channels` 権限リレー
- Remote Control セッション管理
- OAuth マルチセッション同時リフレッシュ問題修正

### 2.1.80
- `rate_limits` フィールド（statusline スクリプト向け）
- MCP OAuth Client ID Metadata Document
- 並列ツール結果の復元

### 2.1.79
- `--console` フラグ（Anthropic Console 認証）
- トライアル リモート セッション管理

### 2.1.78
- **レスポンス テキストの行ごとストリーミング**
- StopFailure フック イベント追加
- `${CLAUDE_PLUGIN_DATA}` プラグイン永続状態

### 2.1.77
- **Opus 4.6 のデフォルト最大出力トークン 64k に拡張**
- Sandbox ファイルシステム `allowRead` 設定
- `/copy N` インデックス付きコピー

### 2.1.76
- **MCP Elicitation サポート**（フォーム入力ダイアログ）
- `isolation: worktree` エージェント サポート
- PostCompact フック
- `/effort` コマンド追加

### 2.1.75
- **Opus 4.6 で 1M コンテキスト ウィンドウがデフォルト**
- `/color` コマンド（プロンプトバー色変更）
- メモリ ファイル最終更新タイムスタンプ

### 2.1.74
- `/context` アクション提案
- `autoMemoryDirectory` 設定
- Streaming API メモリ リーク修正

### 2.1.73
- `modelOverrides` 設定（カスタム プロバイダー マッピング）
- 複雑な bash コマンド フリーズ修正

### 2.1.72
- `/copy` ファイル書き込み機能（`w` キー）
- ExitWorktree ツール
- エフォート レベル簡略化（low/medium/high）

### 2.1.71
- **/loop コマンド追加**（定期実行）
- **Cron スケジューリング ツール**
- voice:pushToTalk キーバインディング

### 2.1.69
- **/claude-api スキル追加**
- **エージェント チーム サポート拡大**
- Voice STT 10 言語追加（合計 20 言語対応）

### 2.1.68
- **Opus 4.6 が中程度エフォートのデフォルトモデルに**
- **Ultrathink キーワード再導入**
- Opus 4 / 4.1 削除

### 2.1.63
- `/simplify` `/batch` コマンド追加
- HTTP フック サポート
- MCP ツール自動ディスカバリー（deferred loading）
- Claude.ai コネクター統合

### 2.1.59
- **Claude 自動メモリ保存機能**
- **/copy コマンド追加**（対話型コード選択）
- `/memory` コマンド追加

### 2.1.50〜2.1.52
- **WorktreeCreate / WorktreeRemove フック**
- Worktree セッション メモリ リーク修正
- Task 管理システム進化

### 2.1.49
- **--worktree フラグ追加**
- **Subagent `isolation: worktree` サポート**
- バックグラウンド エージェント強制終了 Ctrl+F

### 2.1.45〜2.1.48
- **Sonnet 4.6 サポート追加**
- Agent Teams teammates 修正
- 自動コンテキスト切り替え

### 2.1.32〜2.1.44
- **Claude Opus 4.6 リリース**
- **自動メモリ機能**
- **Agent Teams マルチエージェント コラボレーション**
- エージェント バックグラウンド実行サポート

### 2.1.30
- **PDF `pages` パラメータ**（ページ範囲指定）
- `/debug` コマンド
- MCP OAuth 事前設定クライアント認証

### 2.1.27
- `--from-pr` フラグ（PR からセッション開始）
- PR 自動リンク
- Git 統合強化

### 2.1.20〜2.1.22
- PR レビュー ステータス インジケーター
- Arrow キー Vim NORMAL モード対応
- Task 削除機能
- 構造化出力 非インタラクティブ モード

### 2.1.19
- **Task 管理システム新規追加**
- `$0`、`$1` ショートハンド引数
- Agent メモリ フロントマター

### 2.1.16〜2.1.18
- **新しい Task 管理システム**（依存関係追跡）
- **カスタマイズ可能なキーバインディング**
- React Compiler 最適化

### 2.1.14〜2.1.15
- Bash コマンド履歴ベース オートコンプリート
- プラグイン内検索
- npm インストール廃止通知

### 2.1.9
- MCP ツール検索 `auto:N` 閾値設定
- `plansDirectory` 設定
- PreToolUse フック `additionalContext`

### 2.1.7
- Wildcard パーミッション ルール セキュリティ修正
- MCP ツール検索 `auto` デフォルト有効化
- Tool 結果 50K 文字のディスク永続化

### 2.1.3〜2.1.5
- **スキルとスラッシュ コマンドの統合**
- バックグラウンド タスク無効化 環境変数
- Tool hook 実行タイムアウト 60s → 10分に延長
- `CLAUDE_CODE_TMPDIR` 環境変数

### 2.1.2
- **Bash コマンド インジェクション セキュリティ修正**
- Tree-sitter メモリ リーク修正
- Winget インストール サポート

### 2.1.0（メジャー リリース）
大幅な機能拡張を含むメジャー バージョン。

**主要な新機能：**
- **スキル自動ホット リロード**
- **スラッシュ コマンドと Skill の統合**
- **Vim モーション大幅拡張**（テキスト オブジェクト、オペレーターなど）
- **Plan モード統合**
- **Wildcard Bash パーミッション**（`npm *`、`git * main` など）
- **Agent Teams マルチエージェント基盤**
- `/teleport`、`/remote-env` コマンド追加
- Ctrl+B バックグラウンド化統合

**主要な修正：**
- 敏感データのロギング公開を修正（セキュリティ）
- OAuth トークン マルチセッション同時リフレッシュ修正
- ファイル読み込みエンコーディング修正

---

## 2.0 シリーズ（安定版）

### 2.0.74〜2.0.76
- **LSP（Language Server Protocol）ツール追加**
- Kitty / Alacritty / Zed / Warp ターミナル サポート

### 2.0.72
- **Claude in Chrome ベータ機能**
- ブラウザ制御
- @ mention ファイル提案スピード 3x 改善

### 2.0.70
- Enter キー Prompt 提案受け入れ
- MCP ツール wildcard パーミッション `mcp__server__*`
- メモリ使用量 3x 削減

### 2.0.67
- **Thinking モード（Opus 4.5）デフォルト有効**
- `/permissions` 検索機能
- Enterprise managed settings サポート

### 2.0.65
- Alt+P / Option+P モデル切り替え
- Context window 情報を statusline に表示

### 2.0.62〜2.0.64
- **自動コンパクティング即座化**
- **Named session サポート**（`/rename`）
- エージェント async 実行
- `/stats` ユーザー統計
- `.claude/rules/` メモリ ルール

### 2.0.60
- **バックグラウンド エージェント サポート**
- `--disable-slash-commands` フラグ
- MCP サーバー クイック トグル

### 2.0.59
- `--agent` CLI フラグ
- Agent System Prompt カスタマイズ

---

## カテゴリ別まとめ

### セキュリティ対応
| バージョン | 内容 |
|-----------|------|
| 2.1.353 | 管理設定の不正な `sandbox` 値の扱い、`pluginRedirects` 前のプラグインの秘密情報の削除、認証拒否後に MCP ツールが2回実行される場合がある問題を修正。リンク経由の MCP サインインは、完了後に確認（既定は No） |
| 2.1.352 | 安全チェックが指摘した再帰削除を ask ルールがあってもブロック、`claude purge` が別プロジェクトのセッションを消す問題、`claude setup-token` のトークンに改行が入る問題 |
| 2.1.349 | 信頼していないフォルダで `git status` などの前に確認、サンドボックス有効時に変数を設定するコマンドがサンドボックス外で動く前に確認、MCP サインインがサーバー指定のスコープを要求するよう修正 |
| 2.1.348 | Windows の Git Bash でのホームフォルダ削除の拒否、シンボリックリンクの `.git/hooks` や設定ファイルが削除される場合がある問題を修正 |
| 2.1.347 | ホーム・ディスク全体の `rm` を拒否、認証局の印がない証明書を拒否、`xargs` 経由の許可ルールの厳格化 |
| 2.1.346 | `claude mcp get` が `Authorization` トークンなどの秘密のヘッダー・環境変数の値を表示しない（`[REDACTED]`）、macOS・Linux のサンドボックスが Claude Code 自身のプログラムを読み取り専用に保つ、auto mode が `PreToolUse`・`PermissionRequest` フックが実行するスクリプトへの編集をチェック、Git over SSH が、鍵や `~/.ssh` がシンボリックリンクのとき `allowRead` を付けても失敗する問題 |
| 2.1.345 | auto mode がスキル・コマンド・エージェントのフックの承認を無視、サンドボックス内の Bash も他と同様にチェック（`sandbox.autoAllowBashIfSandboxed` では承認しない）、managed の不正な `sandbox` 設定が無視されなくなる、`permissions.webFetchAllowRulesSkipAsk` と `sandbox.allowManagedExcludedCommandsOnly`、暗号解読とフラグされたメッセージのモデル自動切り替え |
| 2.1.341 | サンドボックス内のコマンドが、保存された SSH・クラウドなどのログインを既定で読まない、`claude -p` が別アカウントのセッションを続ける前に止まる、信頼していない別リポジトリの worktree を使う前に確認、組織が制限したコネクタのツールは毎回確認 |
| 2.1.340 | accept edits モードがすべての `mv` を確認、auto mode がフラグされた MCP のブラウザ・シミュレーター操作を許可ルールがあってもブロック、Team・Enterprise のログイン切れで原則停止、別アカウントへのサインインで Remote Control が止まる、プラグインのダウンロードが git の `insteadOf` を適用できないと失敗 |
| 2.1.334 | mTLS クライアント証明書のセッションが、一時的な HTTP 400 のあとに期限切れ・使えない証明書へ切り替わる問題、macOS のサンドボックス内の `git` が、キーチェーンや `NODE_EXTRA_CA_CERTS` で信頼した社内 CA の証明書検査に失敗する問題 |
| 2.1.333 | 更新・追加した mTLS クライアント証明書が、サーバーが HTTP 400 の証明書ページを返すときモデル要求に届かない問題（証明書エラーの文面も確認項目を示すように）、`/rewind` が、編集に失敗して後で戻されたファイルを削除する問題 |
| 2.1.332 | macOS の computer use は Esc でアクション間に停止でき、PreToolUse フックが確認を求めた理由が Read・Grep・Glob・Edit・Write のプロンプトにも出る。`PreSkillShellCommand` フックでスキルのインラインシェルコマンドを拒否可能 |
| 2.1.331 | 復元に失敗した後の rewind がファイルを削除しうる問題 |
| 2.1.330 | `rm` の承認を拡大（ルート・ホーム・最上位フォルダ・作業フォルダを指す `rm`）、`deniedMcpServers` の名前指定の適用範囲を明確化 |
| 2.1.329 | Linux の `/sandbox` の `allowUnixSockets` の誤表示、削除したプラグインの MCP サーバーが残る問題、macOS の Keychain で繰り返しサインアウトされる問題 |
| 2.1.328 | PermissionRequest フックが書き換えたサンドボックス除外コマンドがサンドボックス外で動く問題、サンドボックス失敗の明示的な報告 |
| 2.1.325 | zstd 圧縮されたレスポンスのデコードの問題。サンドボックス化した Bash を既定で通常の権限フローに（`sandbox.autoAllowBashIfSandboxed: true` で従来の動作）、信頼していないリポジトリの読み取り専用 git コマンドは先に確認、追加ディレクトリの `.claude` 配下へのサンドボックス書き込みを拒否 |
| 2.1.323 | `--settings` や SDK の設定でサンドボックスをオンにしたのに検証に失敗すると、`claude -p` と SDK がサンドボックスなしで Bash を実行する問題（起動時に停止）、サンドボックス化したコマンドが Claude Code のファイルチェックポイントのコピーを読める問題、auto mode が使えないときにより緩いモードで始まる問題（Manual で開始） |
| 2.1.321 | MCP の OAuth 要求がリダイレクト先へ秘密（リフレッシュトークン等）を送る問題、読み取り専用 Bash がサンドボックス外で確認なしに実行される問題、Bash の権限チェックが誤ったフォルダで書き込みを判定する問題、ディレクトリへの `cp`・`mv` に deny ルール・保護ファイルの確認が効かない問題を修正 |
| 2.1.319 | 細工した環境変数プレフィックスで Bash の権限チェックを回避できる問題、worktree 作成時のサンドボックス脱出、accept-edits・auto mode で `sed` が権限チェックを飛ばす問題、`/rewind` がシンボリックリンク経由でファイルを復元・削除しうる問題を修正。auto mode は、サーバーが確認できない呼び出しを内蔵分類器へフォールバックせず確認または拒否するよう変更 |
| 2.1.318 | `deniedMcpServers` の URL 指定が Anthropic 提供サーバーや、クラウドセッション・Self-Hosted Runner のコネクタにも適用されるように変更 |
| 2.1.317 | Web・シェルのツール呼び出しがアカウントのメールアドレスをネットワークへ送る前に確認するように変更 |
| 2.1.316 | `--restricted` セッションが Read 許可ルールの範囲で作業ディレクトリ外のファイルをアップロードした問題を修正 |
| 2.1.309 | サンドボックス内 Bash がシェル起動ファイルをサンドボックス外で実行していた問題、`--mcp-config` の MCP 設定ファイル書き換え、複合コマンドの権限チェック誤信頼など多数修正 |
| 2.1.292 | UNC パス読み取りのセキュリティ修正 |
| 2.1.232 | PowerShell / Git Bash 経由の権限バイパス修正 |
| 2.1.223 | Bash 権限バイパス・権限プロンプト隠蔽・workflow サンドボックス脱出の3件を修正 |
| 2.1.101 | LSP バイナリ検出の POSIX `which` コマンドインジェクション修正 |
| 2.1.98 | Bash ツール権限バイパス修正、複合コマンド安全チェックバイパス修正、ネットワークリダイレクト修正 |
| 2.1.90 | PowerShell バイパス・TOCTOU・deny ルール劣化修正、DNS キャッシュ プライバシー |
| 2.1.7 | Wildcard パーミッション セキュリティ修正 |
| 2.1.2 | Bash コマンド インジェクション修正 |
| 2.1.0 | 敏感データ ロギング公開修正 |

### パフォーマンス改善
| バージョン | 内容 |
|-----------|------|
| 2.1.321 | `claude install` とインストールスクリプトが2〜4秒短縮、信頼済み TLS 証明書の読み込みを高速化、長いセッションで大きなファイルの1行読みを繰り返すとメモリが増える問題を修正 |
| 2.1.319 | `/context` が全体の視覚グリッドを以降のターンで毎回 Claude に送る問題を修正（Claude が読むのは表のみ。各リストは上位10行、オンデマンドの MCP ツールはサーバーごとに1行）、ネットワークファイルシステム上のプロジェクトで起動時に全ファイルを列挙する問題を修正 |
| 2.1.318 | macOS で多数の Bash コマンドを実行中にメモリが増えて止まる問題を修正、バックグラウンドのサブエージェントのシェルコマンドを3分でバックグラウンドへ移しプロンプトキャッシュ切れを防止 |
| 2.1.317 | プラグインが多い headless セッションのメモリ使用量と起動の遅さを修正 |
| 2.1.314 | 多数のサブエージェントを走らせる長い headless/SDK ターンで、親セッションが各サブエージェントのツール結果を保持しないよう改善 |
| 2.1.299 | アイドルコンパクション（放置した長い会話を要約し、キャッシュ切れ後の再読み込みを削減） |
| 2.1.257 | 長い会話のレンダリング性能改善、キー入力ごとの再描画削減 |
| 2.1.238 | 長時間セッションのメモリリーク修正 |
| 2.1.90 | MCP スキーマ キャッシュ最適化、SSE 線形処理化、セッション並列読み込み |
| 2.1.86 | JSON エスケープ不要化でトークン削減 |
| 2.1.74 | Streaming API メモリ リーク修正 |
| 2.1.29 | Resume パフォーマンス 68% 削減 |
| 2.0.70 | メモリ使用量 3x 削減 |

### Windows 対応
| バージョン | 内容 |
|-----------|------|
| 2.1.321 | 標準の Git for Windows で起動のたびに git.exe を確認しなくなり起動が速くなった、PATH 上のプログラムを補助プロセスなしで探すようにして起動と最初のコマンドが速くなった、Claude Code が自分で起動するプログラム（git など）の探索で相対パス・UNC・ネットワーク共有へのリンクを除外 |
| 2.1.319 | 他のプログラムが開いているファイルを待つ時間を延ばし、保存中に強制終了されても `~/.claude.json` が空になりにくく改善 |
| 2.1.317 | 一部ボリュームで全ツール呼び出しが拒否される問題（作業ディレクトリの判定をフォルダの識別子の比較に変更）、scratchpad などの一時パスがプロジェクトのパス長に応じて伸びて260文字制限に当たる問題を修正 |
| 2.1.316 | Git Bash でエイリアス・関数が失われる問題、Grep/Glob がタイムアウト後に戻らない問題を修正 |
| 2.1.310 | Git Bash が無い環境で PreToolUse/PermissionRequest フックが素通りする問題を修正 |
| 2.1.287 | 起動時にシェルツールの競合を警告 |
| 2.1.89 | CRLF 二重化修正、Shift+Enter 修正、PowerShell stderr 誤報告修正 |
| 2.1.84 | PowerShell ツール追加（プレビュー） |
| 2.1.2 | Winget インストール サポート |
| 2.1.0 | テキスト スタイル Windows ミスアライメント修正 |
