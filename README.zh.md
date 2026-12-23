<div align="center">

<img src="assets/logo.svg" alt="Boris Workflow Skills logo" width="96" height="96" />

# boris-claude-skills

**同时支持 Claude Code、Google Antigravity 与 OpenAI Codex 的插件与技能套件，完整实现 Boris Cherny（`@bcherny`）Claude Code 工作流的全部 12 条原则。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-orange.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin-4285F4.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![OpenAI Codex Plugin](https://img.shields.io/badge/OpenAI%20Codex-Plugin-10A37F.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![Unofficial Community Project](https://img.shields.io/badge/Status-Unofficial-lightgrey.svg)](#-来源与免责声明)

[English](README.md) · [한국어](README.ko.md) · **简体中文** · [日本語](README.ja.md)

</div>

---

> **非官方社区插件：** 本仓库与 Anthropic、Google、OpenAI 或 Boris Cherny 没有任何官方关联、背书或维护关系。它是一个开源社区实现，灵感来自 Boris Cherny（`@bcherny`）于 2026 年 12 月 23 日发布的 Claude Code 使用方法长推。

---

## 为什么构建这个仓库？

许多开发者仍像一年前那样使用前沿编程智能体：在多个终端标签页间切换不同检出、用繁琐的步骤清单进行微管理、在每次命令确认时不停点击 *"是、是、是"*，并且跳过端到端（E2E）验证。

`boris-claude-skills` 将 **Boris Cherny 的全部 12 条原则（零遗漏）** 封装为即装即用的 **Skills（技能）**、**Subagents（子智能体）**、**常驻规则（Rules）** 和 **开箱即用模板（Templates）**，同时原生支持 **Claude Code**、**Google Antigravity** 和 **OpenAI Codex**。

- **12/12 原则全覆盖：** 从 Projects/Tag 分工与云端执行，到嵌套 `verify` 技能、全部 7 项每周 Routines、威胁模型文档、PR Stewarding、指标驱动优化循环、讲解型产物/视频以及 Frontier Retry Log。
- **三平台原生兼容：** 同时提供 `.claude-plugin/`（Claude Code 插件与市场目录）、根目录 `plugin.json` + `rules/AGENTS.md`（Antigravity 原生插件）以及 `.codex-plugin/plugin.json` + `.agents/plugins/marketplace.json`（OpenAI Codex 插件与市场目录），100% 共享全部 13 个 `skills/`、2 个 `agents/` 和 `templates/`。
- **多语言友好：** 所有技能默认使用用户的提问语言回复，并提供英文、韩文、简体中文和日文 4 份完整文档。

---

## 安装指南

### 1. Claude Code（插件与市场）

```bash
# 方式 A：在 Claude Code 中通过插件市场安装
/plugin marketplace add JAICHANGPARK/boris-claude-skills
/plugin install boris-claude-skills@boris-claude-skills-marketplace

# 方式 B：克隆仓库后本地加载测试
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
claude --plugin-dir ./boris-claude-skills
```

### 2. Google Antigravity（原生插件）

```bash
# 方式 A：全局安装（在所有工作区可用）
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git \
  ~/.gemini/config/plugins/boris-claude-skills

# 方式 B：工作区级安装（通过 Git 与团队共享）
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git \
  .agents/plugins/boris-claude-skills

# 方式 C：克隆后通过 agy CLI 安装
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
agy plugin install ./boris-claude-skills
```

你可以在 Antigravity 的 **Customizations / Plugins** 界面中管理开关，或使用以下命令：

```bash
agy plugin enable boris-claude-skills
agy plugin disable boris-claude-skills
```

### 3. OpenAI Codex（插件与技能）

```bash
# 方式 A：通过 Codex Plugin Marketplace CLI 安装（推荐）
codex plugin marketplace add JAICHANGPARK/boris-claude-skills --ref main
codex plugin add boris-claude-skills@boris-claude-skills-marketplace

# 方式 B：单独复制技能供 Codex 使用（全局或仓库级）
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
cp -R boris-claude-skills/skills/* ~/.agents/skills/
# （若仅用于单个仓库，请复制到 ./.agents/skills/）
```

在 Codex 中使用 `$` 前缀调用技能（例如 `$boris-audit`、`$verify`、`$routines`、`$principles-docs`、`$code-review-steward`、`$optimize-loop`），或在 Codex Desktop 的 Plugins Directory 中浏览安装。

### 4. 通用 Skills CLI（`npx skills`）

如果只想在其他兼容工具中单独添加 `skills/`：

```bash
npx skills add JAICHANGPARK/boris-claude-skills
```

### 更新方式

- **Claude Code：** `/plugin update boris-claude-skills`
- **Antigravity（Git 克隆）：** `git -C ~/.gemini/config/plugins/boris-claude-skills pull`（或在 `.agents/plugins/boris-claude-skills` 目录执行 `git pull`）
- **OpenAI Codex：** `codex plugin marketplace upgrade boris-claude-skills-marketplace`

---

## 12 条原则完整映射

| # | Boris Cherny 原则 | 技能（`skills/`） | 配套组件与模板 |
| --- | --- | --- | --- |
| **1** | **95% Projects，5% Tag**（CLI 可选） | [`project-delegation`](skills/project-delegation/SKILL.md) | Project 任务简报与并行冲突检查 |
| **2** | **一切任务放到云端运行**（小时/天/周） | [`cloud-readiness`](skills/cloud-readiness/SKILL.md) | 云端迁移清单与本地例外指南 |
| **3** | **一切使用 Auto mode**（`/permissions` 反馈循环） | [`auto-permissions`](skills/auto-permissions/SKILL.md) | 最小权限 `.claude/settings.json` 指南 |
| **4** | **赋予端到端自检能力**（嵌套 `verify`） | [`verify`](skills/verify/SKILL.md) | [`web-chrome`](templates/verify/web-chrome-verify.md)、[`ios-simulator`](templates/verify/ios-simulator-verify.md)、[`docker-service`](templates/verify/docker-service-verify.md) |
| **5** | **高频使用 Routines**（全部 7 项每周维护） | [`routines`](skills/routines/SKILL.md) | [`routine-catalog.md`](skills/routines/references/routine-catalog.md)、[`routine-runner`](agents/routine-runner.md) |
| **6** | **说明目标，不要微管理** | [`high-level-prompt`](skills/high-level-prompt/SKILL.md) | 反模式诊断与高层提示词重写 |
| **7** | **接入常用工具与 MCP** | [`mcp-context`](skills/mcp-context/SKILL.md) | [`mcp-stack.example.json`](templates/mcp/mcp-stack.example.json)（GitHub、Datadog、Slack、BigQuery、Google Docs） |
| **8** | **在代码中文档化产品、设计原则与威胁模型** | [`principles-docs`](skills/principles-docs/SKILL.md) | [`PRODUCT.md`](templates/docs/PRODUCT.md)、[`DESIGN.md`](templates/docs/DESIGN.md)、[`SECURITY.md`](templates/docs/SECURITY.md) |
| **9** | **自动化代码审查、Stewarding 与批准** | [`code-review-steward`](skills/code-review-steward/SKILL.md) | [`pr-steward`](agents/pr-steward.md)、[`claude-code-review.yml`](templates/ci/claude-code-review.yml) |
| **10** | **用 Claude 优化一切**（CI、包体积、延迟） | [`optimize-loop`](skills/optimize-loop/SKILL.md) | [`routine-runner`](agents/routine-runner.md)，配合 `verify`（#4） |
| **11** | **常要讲解视频与交互式产物** | [`explain-artifact`](skills/explain-artifact/SKILL.md) | 单文件交互式 HTML 架构浏览器与视频分镜脚本 |
| **12** | **大胆布置你以为“太难”的任务** | [`ambitious-scope`](skills/ambitious-scope/SKILL.md) | 范围升级阶梯与 `docs/FRONTIER-RETRY-LOG.md` 模式 |

**内置审计技能与常驻规则：**
- **审计技能（三平台通用）：** [`skills/boris-audit/SKILL.md`](skills/boris-audit/SKILL.md) — 按 12 条原则评估当前仓库成熟度（`✅ Ready` / `⚠️ Partial` / `❌ Missing`），并给出最值得先做的 3 件事。可在 Claude Code 用 `/boris-claude-skills:boris-audit`、在 Codex 用 `$boris-audit`、在 Antigravity 直接用自然语言调用。
- **常驻规则（Antigravity）：** [`rules/AGENTS.md`](rules/AGENTS.md) — 固化优先阅读原则文档、端到端验证、根因修复、MCP 上下文排查与量化优化等工作习惯。

---

## 快速上手与使用示例

### 1. 按 12 条原则审计当前仓库

**Claude Code：**
```text
/boris-claude-skills:boris-audit
```

**OpenAI Codex：**
```text
$boris-audit
```

**Antigravity（或通用自然语言）：**
```text
请按 Boris Cherny 的 12 条工作流原则审计这个仓库。
```

### 2. 配置嵌套 E2E `verify` 技能（#4）

```text
请为我们的 Web 前端（Chrome 流程）、iOS 应用（模拟器）和后端服务（Docker Compose）
生成嵌套的 .claude/skills/verify/SKILL.md 文件。
```

### 3. 生成 `PRODUCT.md`、`DESIGN.md` 与威胁模型 `SECURITY.md`（#8）

```text
请基于当前仓库生成 docs/PRODUCT.md、docs/DESIGN.md 和 docs/SECURITY.md（包含明确的
威胁模型和可接受风险章节），并在 CLAUDE.md 中添加引用。
```

### 4. 设计全部 7 项每周维护 Routines（#5）

`routines` 技能完整内置原帖提到的 7 项例行维护：
1. 删除死代码
2. 模糊测试（Fuzzing）查找崩溃
3. 内联已全量上线的实验 / 功能开关
4. 修复不稳定测试（基于 CI 数据）
5. 优化 CI 速度
6. 减小构建包体积
7. 保持文档最新

提示词示例：
```text
请结合当前仓库情况，为适用的维护任务设计错峰的每周 Routine 计划，
并附上 Boris 风格的高层提示词和 E2E verify 验证条件。
```

### 5. 分级代码审查与自动 PR Stewarding（#9）

```text
请结合 docs/SECURITY.md 对 PR #42 执行 /code-review high，
并持续 stewarding 直到所有 CI 检查和审查意见处理完毕。
```

### 6. 指标驱动优化循环（#10）

```text
请将我们的 p90 CI 时间优化到 5 分钟以内，确保不跳过任何检查。
持续测量、修改、验证直至达标，并建议如何转为每周 Routine。
```

### 7. 重写微管理提示词并升级任务范围（#6 & #12）

```text
请把下面的提示词改写为高层结果导向版本，并给出包含人工架构决策门的完整系统级版本：
"检查 tests/unit/ 下所有单元测试，运行 5 次，结果写入 results.txt……"
```

---

## 仓库结构

```text
boris-claude-skills/
├── plugin.json                              # Antigravity 原生插件清单
├── .claude-plugin/
│   ├── plugin.json                          # Claude Code 插件清单
│   └── marketplace.json                     # Claude Code 插件市场目录
├── .codex-plugin/
│   └── plugin.json                          # OpenAI Codex 插件覆盖清单
├── .agents/
│   └── plugins/
│       └── marketplace.json                 # OpenAI Codex 插件市场目录
├── assets/
│   └── logo.svg                             # 插件图标（兼容亮色/暗色主题）
├── rules/
│   └── AGENTS.md                            # Antigravity 常驻操作规则
├── agents/
│   ├── pr-steward.md                        # 自动 PR steward 子智能体 (#9)
│   └── routine-runner.md                    # 维护与优化执行子智能体 (#5, #10)
├── skills/
│   ├── boris-audit/SKILL.md                 # 12 原则仓库审计与入门技能
│   ├── project-delegation/SKILL.md          # #1  95% Projects, 5% Tag
│   ├── cloud-readiness/SKILL.md             # #2  云端运行就绪审计
│   ├── auto-permissions/SKILL.md            # #3  Auto mode & /permissions
│   ├── verify/SKILL.md                      # #4  嵌套 E2E 验证
│   ├── routines/
│   │   ├── SKILL.md                         # #5  每周 Routines
│   │   └── references/routine-catalog.md    #     7 项标准维护目录
│   ├── high-level-prompt/SKILL.md           # #6  结果导向提示词
│   ├── mcp-context/SKILL.md                 # #7  工具与 MCP 上下文
│   ├── principles-docs/SKILL.md             # #8  PRODUCT / DESIGN / SECURITY 文档
│   ├── code-review-steward/SKILL.md         # #9  审查、Stewarding 与批准
│   ├── optimize-loop/SKILL.md               # #10 量化优化循环
│   ├── explain-artifact/SKILL.md            # #11 讲解视频与交互式产物
│   └── ambitious-scope/SKILL.md             # #12 大胆范围与重试日志
├── templates/
│   ├── docs/                                # PRODUCT.md, DESIGN.md, SECURITY.md
│   ├── verify/                              # web-chrome, ios-simulator, docker-service
│   ├── mcp/mcp-stack.example.json           # 仅含占位符的 MCP 配置 (${ENV_VAR})
│   └── ci/claude-code-review.yml            # GitHub Actions 审查工作流
├── README.md                                # 英文文档
├── README.ko.md                             # 韩文文档
├── README.zh.md                             # 简体中文文档
├── README.ja.md                             # 日文文档
└── LICENSE                                  # MIT 许可证
```

---

## 本地校验

修改后可使用以下命令校验三平台配置：

```bash
# JSON 语法校验
jq . plugin.json .claude-plugin/plugin.json .claude-plugin/marketplace.json .codex-plugin/plugin.json .agents/plugins/marketplace.json templates/mcp/mcp-stack.example.json > /dev/null

# Claude Code 插件与市场校验
claude plugin validate .
claude plugin validate .claude-plugin/plugin.json
claude plugin validate .claude-plugin/marketplace.json

# Antigravity 原生插件校验（strict — 零警告零错误）
agy plugin validate . --strict

# OpenAI Codex 校验（使用隔离的临时 CODEX_HOME）
TMP_CODEX_HOME=$(mktemp -d)
CODEX_HOME="$TMP_CODEX_HOME" codex plugin marketplace add "$(pwd)"
CODEX_HOME="$TMP_CODEX_HOME" codex plugin list
CODEX_HOME="$TMP_CODEX_HOME" codex plugin add boris-claude-skills@boris-claude-skills-marketplace
rm -rf "$TMP_CODEX_HOME"
```

> **说明：** `agy plugin validate . --strict` 以 **0 警告 / 0 错误**通过，Codex 也能在隔离的 `CODEX_HOME` 中正常安装；`claude plugin validate` 以退出码 `0` 通过，仅提示 1 条预期警告（插件名中包含 `claude`）。

---

## 安全说明

- `templates/mcp/mcp-stack.example.json` 仅包含 **`${ENV_VAR}` 占位符**，不含任何真实密钥或令牌。
- 所有技能均不会建议绕过安全控制、权限检查或 CI 保护机制。

---

## 来源与免责声明

- **原帖来源：** Boris Cherny（`@bcherny`），2026 年 12 月 23 日 — [x.com/bcherny/status/2135821781680509089](https://x.com/bcherny/status/2135821781680509089)
- **自动代码审查与 Stewarding 参考文章：** [t.co/qozYphSZ5k](https://t.co/qozYphSZ5k)
- 本项目为用于学习与效率提升的**非官方社区插件**，与 Anthropic、Google、OpenAI 或 Boris Cherny 无任何官方关系。

## 参与贡献

欢迎提交 Issue 或 Pull Request，共同完善技能指令、文档与更多 E2E 验证模板！

## 许可证

[MIT License](LICENSE) © 2026 [JAICHANGPARK](https://github.com/JAICHANGPARK)
