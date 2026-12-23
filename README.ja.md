<div align="center">

<img src="assets/logo.svg" alt="Boris Workflow Skills logo" width="96" height="96" />

# boris-claude-skills

**Boris Cherny（`@bcherny`）の Claude Code ワークフロー 12 原則すべてを網羅した、Claude Code・Google Antigravity・OpenAI Codex 対応プラグイン・スキル集。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-orange.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin-4285F4.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![OpenAI Codex Plugin](https://img.shields.io/badge/OpenAI%20Codex-Plugin-10A37F.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![Unofficial Community Project](https://img.shields.io/badge/Status-Unofficial-lightgrey.svg)](#-出典および免責事項)

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · **日本語**

</div>

---

> **非公式コミュニティプラグイン：** 本リポジトリは Anthropic、Google、OpenAI、または Boris Cherny による公式プロジェクトではなく、提携・承認されたものでもありません。2026 年 12 月 23 日に公開された Boris Cherny（`@bcherny`）の Claude Code 活用法スレッドにインスパイアされて作成されたオープンソースのコミュニティ実装です。

---

## このリポジトリの目的

多くの開発者は今も 1 年前と同じやり方でコーディングエージェントを使っています。複数のターミナルタブでチェックアウトを行き来し、細かい手順でマイクロマネジメントし、毎回「はい、はい、はい」と承認を押し、エンドツーエンド検証をスキップしがちです。

`boris-claude-skills` は、**Boris Cherny の 12 原則すべてを漏れなく** **スキル（Skills）**、**サブエージェント（Agents）**、**常時ルール（Rules）**、**テンプレート（Templates）** としてまとめ、**Claude Code**・**Google Antigravity**・**OpenAI Codex** のどれでも同じように使えるようにしています。

- **12/12 原則を完全網羅：** Projects/Tag での委任やクラウド実行から、ネスト可能な `verify` スキル、7 つの週次 Routines、脅威モデル付きドキュメント、PR stewarding、指標駆動の最適化ループ、解説用アーティファクト・動画、Frontier Retry Log まで収録。
- **3 プラットフォーム対応：** `.claude-plugin/`（Claude Code プラグイン＋マーケットプレイス）、ルート `plugin.json` + `rules/AGENTS.md`（Antigravity ネイティブプラグイン）、`.codex-plugin/plugin.json` + `.agents/plugins/marketplace.json`（OpenAI Codex プラグイン＋マーケットプレイス）を同梱し、13 個の `skills/`・2 個の `agents/`・`templates/` を完全共有。
- **多言語対応：** 全スキルがユーザーの言語（日本語・英語・韓国語・中国語など）で応答し、README も 4 言語で提供します。

---

## インストール方法

### 1. Claude Code（プラグイン & マーケットプレイス）

```bash
# 方法 A：Claude Code 内のマーケットプレイスコマンドでインストール
/plugin marketplace add JAICHANGPARK/boris-claude-skills
/plugin install boris-claude-skills@boris-claude-skills-marketplace

# 方法 B：ローカルクローンを読み込んでテスト
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
claude --plugin-dir ./boris-claude-skills
```

### 2. Google Antigravity（ネイティブプラグイン）

```bash
# 方法 A：グローバルインストール（全ワークスペースで利用可能）
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git \
  ~/.gemini/config/plugins/boris-claude-skills

# 方法 B：ワークスペース単位でインストール（Git でチーム共有）
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git \
  .agents/plugins/boris-claude-skills

# 方法 C：ローカルクローンから agy CLI でインストール
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
agy plugin install ./boris-claude-skills
```

有効化・無効化は Antigravity の **Customizations / Plugins** UI、または以下の CLI からいつでも切り替えられます。

```bash
agy plugin enable boris-claude-skills
agy plugin disable boris-claude-skills
```

### 3. OpenAI Codex（プラグイン & スキル）

```bash
# 方法 A：Codex Plugin Marketplace CLI でインストール（推奨）
codex plugin marketplace add JAICHANGPARK/boris-claude-skills --ref main
codex plugin add boris-claude-skills@boris-claude-skills-marketplace

# 方法 B：スキルのみを Codex 用にコピー（グローバルまたはリポジトリ単位）
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
cp -R boris-claude-skills/skills/* ~/.agents/skills/
# （特定リポジトリのみに適用する場合は ./.agents/skills/ へコピー）
```

Codex では `$` プレフィックスで各スキルを呼び出せます（例：`$boris-audit`、`$verify`、`$routines`、`$principles-docs`、`$code-review-steward`、`$optimize-loop`）。また、Codex Desktop の Plugins Directory からもインストールできます。

### 4. 汎用 Skills CLI（`npx skills`）

対応ツールへ `skills/` だけを追加したい場合：

```bash
npx skills add JAICHANGPARK/boris-claude-skills
```

### アップデート方法

- **Claude Code：** `/plugin update boris-claude-skills`
- **Antigravity（Git クローン）：** `git -C ~/.gemini/config/plugins/boris-claude-skills pull`（または `.agents/plugins/boris-claude-skills` 内で `git pull`）
- **OpenAI Codex：** `codex plugin marketplace upgrade boris-claude-skills-marketplace`

---

## 12 原則の完全マッピング

| # | Boris Cherny の原則 | スキル（`skills/`） | 同梱アセット |
| --- | --- | --- | --- |
| **1** | **95% Projects, 5% Tag**（CLI は任意） | [`project-delegation`](skills/project-delegation/SKILL.md) | Project ブリーフ & 並列衝突チェック |
| **2** | **すべての作業をクラウドで実行**（時間/日/週単位） | [`cloud-readiness`](skills/cloud-readiness/SKILL.md) | クラウド移行チェックリスト & ローカル例外ガイド |
| **3** | **すべてに Auto mode を使用**（`/permissions` 学習ループ） | [`auto-permissions`](skills/auto-permissions/SKILL.md) | 最小権限 `.claude/settings.json` ガイド |
| **4** | **E2E の自己検証手段を与える**（ネスト `verify`） | [`verify`](skills/verify/SKILL.md) | [`web-chrome`](templates/verify/web-chrome-verify.md), [`ios-simulator`](templates/verify/ios-simulator-verify.md), [`docker-service`](templates/verify/docker-service-verify.md) |
| **5** | **Routines を積極活用**（7 つの週次メンテ全部） | [`routines`](skills/routines/SKILL.md) | [`routine-catalog.md`](skills/routines/references/routine-catalog.md), [`routine-runner`](agents/routine-runner.md) |
| **6** | **欲しい結果を伝え、細かく指示しすぎない** | [`high-level-prompt`](skills/high-level-prompt/SKILL.md) | アンチパターン診断 & 高レベルプロンプト書き換え |
| **7** | **普段のツールと MCP を渡す** | [`mcp-context`](skills/mcp-context/SKILL.md) | [`mcp-stack.example.json`](templates/mcp/mcp-stack.example.json)（GitHub, Datadog, Slack, BigQuery, Google Docs） |
| **8** | **製品・設計原則と脅威モデルをコードに文書化** | [`principles-docs`](skills/principles-docs/SKILL.md) | [`PRODUCT.md`](templates/docs/PRODUCT.md), [`DESIGN.md`](templates/docs/DESIGN.md), [`SECURITY.md`](templates/docs/SECURITY.md) |
| **9** | **コードレビュー・Stewarding・承認を自動化** | [`code-review-steward`](skills/code-review-steward/SKILL.md) | [`pr-steward`](agents/pr-steward.md), [`claude-code-review.yml`](templates/ci/claude-code-review.yml) |
| **10** | **Claude ですべてを最適化**（CI・バンドル・遅延） | [`optimize-loop`](skills/optimize-loop/SKILL.md) | [`routine-runner`](agents/routine-runner.md), `verify`（#4）と連携 |
| **11** | **解説動画やアーティファクトをよく頼む** | [`explain-artifact`](skills/explain-artifact/SKILL.md) | 単一ファイル HTML アーキテクチャ探索ツール & 動画絵コンテ |
| **12** | **難しすぎると思う仕事も任せる** | [`ambitious-scope`](skills/ambitious-scope/SKILL.md) | スコープ拡張ラダー & `docs/FRONTIER-RETRY-LOG.md` パターン |

**同梱監査スキル & 常時ルール：**
- **監査スキル（3 プラットフォーム共通）：** [`skills/boris-audit/SKILL.md`](skills/boris-audit/SKILL.md) — 現在のリポジトリを 12 原則で診断し（`✅ Ready` / `⚠️ Partial` / `❌ Missing`）、最優先の 3 アクションを提案します。Claude Code では `/boris-claude-skills:boris-audit`、Codex では `$boris-audit`、Antigravity では自然言語で呼び出せます。
- **常時ルール（Antigravity）：** [`rules/AGENTS.md`](rules/AGENTS.md) — 原則ドキュメント参照、E2E 検証、根本原因修正、MCP コンテキスト確認、計測ベースの最適化を常に促します。

---

## クイックスタート & 使用例

### 1. リポジトリを 12 原則で監査する

**Claude Code：**
```text
/boris-claude-skills:boris-audit
```

**OpenAI Codex：**
```text
$boris-audit
```

**Antigravity（または全環境共通の自然言語指示）：**
```text
このリポジトリを Boris Cherny の 12 原則に沿って監査してください。
```

### 2. ネストされた E2E `verify` スキルを構築する（#4）

```text
Web フロントエンド（Chrome フロー）、iOS アプリ（シミュレーター）、API サービス（Docker Compose）向けの
ネストされた .claude/skills/verify/SKILL.md ファイルを作成してください。
```

### 3. `PRODUCT.md`・`DESIGN.md`・脅威モデル `SECURITY.md` を作成する（#8）

```text
このコードベースをもとに docs/PRODUCT.md、docs/DESIGN.md、docs/SECURITY.md（明示的な脅威モデルと
許容リスクセクション付き）を生成し、CLAUDE.md から参照できるようにしてください。
```

### 4. 7 つの週次メンテナンス Routines を設計する（#5）

`routines` スキルは元スレッドの 7 項目すべてを網羅しています：
1. デッドコードの削除
2. ファジングによるクラッシュ検出
3. リリース済み実験・フラグのインライン化
4. Flaky テストの修正（CI データ活用）
5. CI 速度の最適化
6. バンドルサイズの削減
7. ドキュメントの最新化

プロンプト例：
```text
このリポジトリに適用できる週次 Routine スケジュールを曜日別に分散して設計してください。
Boris スタイルの高レベルプロンプトと E2E verify 条件も含めてください。
```

### 5. Effort 別のコードレビュー & 自動 PR Stewarding（#9）

```text
PR #42 に対して docs/SECURITY.md を踏まえた /code-review high を実行し、
CI の失敗やレビューコメントがすべて解消されるまで stewarding してください。
```

### 6. 計測駆動の最適化ループ（#10）

```text
90 パーセンタイル CI 時間を 5 分未満に最適化し、チェックがスキップされていないことも検証してください。
目標達成まで計測・修正・検証を繰り返し、週次 Routine 化の提案もしてください。
```

### 7. 細かすぎるプロンプトを書き換え、スコープを広げる（#6 & #12）

```text
以下のプロンプトを高レベルな結果重視プロンプトに書き換え、さらに重要な設計判断だけ
自分がレビューするシステム全体スコープ版も提示してください：
「tests/unit/ の全ユニットテストを 5 回実行し、results.txt に書き出して…」
```

---

## リポジトリ構成

```text
boris-claude-skills/
├── plugin.json                              # Antigravity ネイティブプラグインマニフェスト
├── .claude-plugin/
│   ├── plugin.json                          # Claude Code プラグインマニフェスト
│   └── marketplace.json                     # Claude Code マーケットプレイスカタログ
├── .codex-plugin/
│   └── plugin.json                          # OpenAI Codex プラグインオーバーレイ
├── .agents/
│   └── plugins/
│       └── marketplace.json                 # OpenAI Codex マーケットプレイスカタログ
├── assets/
│   └── logo.svg                             # プラグインアイコン（ライト/ダーク両対応）
├── rules/
│   └── AGENTS.md                            # Antigravity 常時運用ルール
├── agents/
│   ├── pr-steward.md                        # 自律 PR steward サブエージェント (#9)
│   └── routine-runner.md                    # メンテナンス & 最適化ランナー (#5, #10)
├── skills/
│   ├── boris-audit/SKILL.md                 # 12 原則リポジトリ監査 & オンボーディング
│   ├── project-delegation/SKILL.md          # #1  95% Projects, 5% Tag
│   ├── cloud-readiness/SKILL.md             # #2  クラウド実行対応チェック
│   ├── auto-permissions/SKILL.md            # #3  Auto mode & /permissions
│   ├── verify/SKILL.md                      # #4  ネスト E2E 検証
│   ├── routines/
│   │   ├── SKILL.md                         # #5  週次 Routines
│   │   └── references/routine-catalog.md    #     7 つの標準ルーチン一覧
│   ├── high-level-prompt/SKILL.md           # #6  結果重視プロンプト
│   ├── mcp-context/SKILL.md                 # #7  ツール & MCP コンテキスト
│   ├── principles-docs/SKILL.md             # #8  PRODUCT / DESIGN / SECURITY 文書
│   ├── code-review-steward/SKILL.md         # #9  レビュー・Stewarding・承認
│   ├── optimize-loop/SKILL.md               # #10 計測駆動の最適化ループ
│   ├── explain-artifact/SKILL.md            # #11 解説動画 & アーティファクト
│   └── ambitious-scope/SKILL.md             # #12 挑戦的スコープ & 再試行ログ
├── templates/
│   ├── docs/                                # PRODUCT.md, DESIGN.md, SECURITY.md
│   ├── verify/                              # web-chrome, ios-simulator, docker-service
│   ├── mcp/mcp-stack.example.json           # プレースホルダーのみの MCP 設定 (${ENV_VAR})
│   └── ci/claude-code-review.yml            # GitHub Actions レビューワークフロー
├── README.md                                # 英語ドキュメント
├── README.ko.md                             # 韓国語ドキュメント
├── README.zh.md                             # 中国語（簡体字）ドキュメント
├── README.ja.md                             # 日本語ドキュメント
└── LICENSE                                  # MIT ライセンス
```

---

## ローカル検証

変更後は以下のコマンドで 3 プラットフォームのマニフェストを検証できます。

```bash
# JSON 構文チェック
jq . plugin.json .claude-plugin/plugin.json .claude-plugin/marketplace.json .codex-plugin/plugin.json .agents/plugins/marketplace.json templates/mcp/mcp-stack.example.json > /dev/null

# Claude Code プラグイン & マーケットプレイス検証
claude plugin validate .
claude plugin validate .claude-plugin/plugin.json
claude plugin validate .claude-plugin/marketplace.json

# Antigravity ネイティブプラグイン検証（strict — 警告・エラー 0 件）
agy plugin validate . --strict

# OpenAI Codex 検証（隔離された一時 CODEX_HOME を使用）
TMP_CODEX_HOME=$(mktemp -d)
CODEX_HOME="$TMP_CODEX_HOME" codex plugin marketplace add "$(pwd)"
CODEX_HOME="$TMP_CODEX_HOME" codex plugin list
CODEX_HOME="$TMP_CODEX_HOME" codex plugin add boris-claude-skills@boris-claude-skills-marketplace
rm -rf "$TMP_CODEX_HOME"
```

> **補足：** `agy plugin validate . --strict` は **警告 0 件 / エラー 0 件** で通過し、Codex も隔離環境 `CODEX_HOME` で正常にインストールされます。`claude plugin validate` はプラグイン名に `claude` が含まれる旨の想定内の警告 1 件のみで終了コード `0` で通過します。

---

## セキュリティについて

- `templates/mcp/mcp-stack.example.json` には **`${ENV_VAR}` プレースホルダーのみ** を記載しており、実際のトークンや認証情報は一切含まれていません。
- いずれのスキルも、セキュリティ制御・権限チェック・CI ガードレールを迂回する指示を含みません。

---

## 出典および免責事項

- **元スレッド：** Boris Cherny（`@bcherny`）、2026 年 12 月 23 日 — [x.com/bcherny/status/2135821781680509089](https://x.com/bcherny/status/2135821781680509089)
- **自動コードレビュー & Stewarding 参考記事：** [t.co/qozYphSZ5k](https://t.co/qozYphSZ5k)
- 本プロジェクトは学習および開発生産性向上を目的とした**非公式コミュニティプラグイン**であり、Anthropic、Google、OpenAI、Boris Cherny とは公式な関係はありません。

## コントリビューション

改善提案、Issue、追加の E2E 検証テンプレートの Pull Request を歓迎します！

## ライセンス

[MIT License](LICENSE) © 2026 [JAICHANGPARK](https://github.com/JAICHANGPARK)
