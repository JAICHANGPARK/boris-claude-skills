<div align="center">

<img src="assets/logo.svg" alt="Boris Workflow Skills logo" width="96" height="96" />

# boris-claude-skills

**Dual-platform plugin & skills suite for Claude Code and Google Antigravity implementing all 12 principles from Boris Cherny's (`@bcherny`) Claude Code workflow.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-orange.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin-4285F4.svg)](https://github.com/JAICHANGPARK/boris-claude-skills)
[![Unofficial Community Project](https://img.shields.io/badge/Status-Unofficial-lightgrey.svg)](#-attribution--disclaimer)

**English** · [한국어](README.ko.md) · [简体中文](README.zh.md) · [日本語](README.ja.md)

</div>

---

> **Unofficial Community Plugin:** This repository is **not** affiliated with, endorsed by, or maintained by Anthropic, Google, or Boris Cherny. It is an open-source community implementation inspired by Boris Cherny's (`@bcherny`) December 23, 2026 thread on how he uses Claude Code.

---

## Why This Repo?

Most developers still prompt frontier coding agents the way they did a year ago—one terminal tab per checkout, micromanaging step-by-step checklists, clicking *"yes, yes, yes"* on every command, and skipping end-to-end verification.

`boris-claude-skills` turns **every single one of Boris Cherny's 12 principles** into ready-to-use **skills**, **subagents**, **audit commands**, **always-on operating rules**, and **drop-in templates** that work seamlessly in both **Claude Code** and **Google Antigravity**.

- **12/12 Principle Coverage:** Zero omitted techniques—from Projects/Tag delegation and cloud execution to nested `verify` skills, all 7 weekly Routines, threat-model docs, PR stewarding, metric-driven optimization loops, explainer artifacts, and the Frontier Retry Log.
- **Dual-Platform Native:** Ships both `.claude-plugin/` (Claude Code plugin + marketplace) and root `plugin.json` + `rules/AGENTS.md` (Antigravity native plugin) sharing the exact same `skills/`, `agents/`, and `templates/`.
- **Multilingual by Design:** All skills respond in the user's language, with full documentation in English, Korean, Simplified Chinese, and Japanese.

---

## Installation

### 1. Claude Code (Plugin & Marketplace)

```bash
# Option A: Install via the built-in plugin marketplace commands inside Claude Code
/plugin marketplace add JAICHANGPARK/boris-claude-skills
/plugin install boris-claude-skills@boris-claude-skills-marketplace

# Option B: Load locally from a cloned repository
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
claude --plugin-dir ./boris-claude-skills
```

### 2. Google Antigravity (Native Plugin)

```bash
# Option A: Global plugin install (available in all workspaces)
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git \
  ~/.gemini/config/plugins/boris-claude-skills

# Option B: Workspace-scoped plugin install (share with your team via Git)
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git \
  .agents/plugins/boris-claude-skills

# Option C: Install from a local clone via the agy CLI
git clone https://github.com/JAICHANGPARK/boris-claude-skills.git
agy plugin install ./boris-claude-skills
```

You can enable, disable, or inspect the plugin anytime in Antigravity's **Customizations / Plugins** UI or via:

```bash
agy plugin enable boris-claude-skills
agy plugin disable boris-claude-skills
```

### 3. Universal Skills CLI (`npx skills`)

If you only want the standalone `skills/` across compatible agent tools:

```bash
npx skills add JAICHANGPARK/boris-claude-skills
```

### Updating

- **Claude Code:** `/plugin update boris-claude-skills`
- **Antigravity (Git clone):** `git -C ~/.gemini/config/plugins/boris-claude-skills pull` (or inside `.agents/plugins/boris-claude-skills`)

---

## Complete 12-Principle Mapping

| # | Boris Cherny Principle | Skill (`skills/`) | Companion Assets |
| --- | --- | --- | --- |
| **1** | **95% Projects, 5% Tag** (minimal CLI) | [`project-delegation`](skills/project-delegation/SKILL.md) | Project brief & parallel collision check |
| **2** | **Run Everything in the Cloud** (hours/days/weeks) | [`cloud-readiness`](skills/cloud-readiness/SKILL.md) | Cloud migration checklist & local exception guide |
| **3** | **Use Auto Mode for Everything** (`/permissions` loop) | [`auto-permissions`](skills/auto-permissions/SKILL.md) | Least-privilege `.claude/settings.json` guide |
| **4** | **Give Claude a Way to Verify Work E2E** (nested `verify`) | [`verify`](skills/verify/SKILL.md) | [`web-chrome`](templates/verify/web-chrome-verify.md), [`ios-simulator`](templates/verify/ios-simulator-verify.md), [`docker-service`](templates/verify/docker-service-verify.md) |
| **5** | **Use Routines Heavily** (all 7 weekly chores) | [`routines`](skills/routines/SKILL.md) | [`routine-catalog.md`](skills/routines/references/routine-catalog.md), [`routine-runner`](agents/routine-runner.md) |
| **6** | **Say What You Want, Don't Micromanage** | [`high-level-prompt`](skills/high-level-prompt/SKILL.md) | Anti-pattern audit & canonical rewrite |
| **7** | **Give Claude Your Tools & MCPs** | [`mcp-context`](skills/mcp-context/SKILL.md) | [`mcp-stack.example.json`](templates/mcp/mcp-stack.example.json) (GitHub, Datadog, Slack, BigQuery, Google Docs) |
| **8** | **Document Product, Design & Threat Model in Code** | [`principles-docs`](skills/principles-docs/SKILL.md) | [`PRODUCT.md`](templates/docs/PRODUCT.md), [`DESIGN.md`](templates/docs/DESIGN.md), [`SECURITY.md`](templates/docs/SECURITY.md) |
| **9** | **Automate Code Review, Stewarding & Approval** | [`code-review-steward`](skills/code-review-steward/SKILL.md) | [`pr-steward`](agents/pr-steward.md), [`claude-code-review.yml`](templates/ci/claude-code-review.yml) |
| **10** | **Optimize Everything with Claude** (CI, bundle, latency) | [`optimize-loop`](skills/optimize-loop/SKILL.md) | [`routine-runner`](agents/routine-runner.md), paired with `verify` (#4) |
| **11** | **Ask for Explainer Videos & Artifacts Often** | [`explain-artifact`](skills/explain-artifact/SKILL.md) | Interactive single-file HTML explorer & video storyboard |
| **12** | **Ask for Things You Think Are Too Hard** | [`ambitious-scope`](skills/ambitious-scope/SKILL.md) | Scope-escalation ladder & `docs/FRONTIER-RETRY-LOG.md` pattern |

**Included Command & Always-On Rules:**
- **Command:** [`commands/boris-audit.md`](commands/boris-audit.md) — Scores any repository against all 12 principles (`✅ Ready` / `⚠️ Partial` / `❌ Missing`) and highlights the top 3 immediate actions.
- **Operating Rules (Antigravity):** [`rules/AGENTS.md`](rules/AGENTS.md) — Concise always-on habits enforcing principle docs, E2E verification, root-cause fixes, MCP context checks, and measured optimizations.

---

## Quick Start & Usage Examples

### 1. Audit your repo against all 12 principles

In **Claude Code**:
```text
/boris-claude-skills:boris-audit
```

In **Antigravity** (or natural language in either tool):
```text
Audit this repository against all 12 Boris Cherny workflow principles.
```

### 2. Set up nested E2E `verify` skills (#4)

```text
Set up nested .claude/skills/verify/SKILL.md files for our web frontend (Chrome flow),
iOS app (Simulator), and API service (Docker Compose).
```

### 3. Generate `PRODUCT.md`, `DESIGN.md`, and Threat Model `SECURITY.md` (#8)

```text
Generate docs/PRODUCT.md, docs/DESIGN.md, and docs/SECURITY.md (with an explicit
threat model and acceptable-risk section) grounded in this repository, and link them in CLAUDE.md.
```

### 4. Schedule all 7 weekly maintenance Routines (#5)

The `routines` skill ships Boris's full catalog:
1. Delete dead code
2. Fuzz the app to find crashes
3. Inline shipped experiments
4. Fix flaky tests (using CI data)
5. Optimize CI speed
6. Reduce bundle size
7. Keep documentation up to date

Prompt example:
```text
Design a staggered weekly Routine schedule for this repo covering all applicable
maintenance chores, with high-level Boris-style prompts and E2E verification hooks.
```

### 5. Run effort-tiered review & PR stewarding (#9)

```text
Run /code-review high on PR #42 checking against docs/SECURITY.md,
then steward the PR until all CI checks and review comments are resolved.
```

### 6. Run a measured optimization loop (#10)

```text
Optimize our 90th-percentile CI time to under 5 minutes and verify nothing is skipped.
Iterate with measurements until we hit the target, then turn it into a weekly Routine.
```

### 7. Rewrite a micromanaging prompt & upscope it (#6 & #12)

```text
Rewrite this prompt to be high-level instead of micromanaging, and show me the
ambitious full-system version with human-in-the-loop architecture gates:
"Audit tests/unit/, run them 5 times, save to results.txt, ..."
```

---

## Repository Structure

```text
boris-claude-skills/
├── plugin.json                              # Antigravity native plugin manifest
├── .claude-plugin/
│   ├── plugin.json                          # Claude Code plugin manifest
│   └── marketplace.json                     # Claude Code marketplace catalog
├── assets/
│   └── logo.svg                             # Plugin icon (light/dark friendly)
├── rules/
│   └── AGENTS.md                            # Antigravity always-on operating rules
├── commands/
│   └── boris-audit.md                       # 12-principle repository audit command
├── agents/
│   ├── pr-steward.md                        # Autonomous PR steward subagent (#9)
│   └── routine-runner.md                    # Maintenance & optimization runner (#5, #10)
├── skills/
│   ├── project-delegation/SKILL.md          # #1  95% Projects, 5% Tag
│   ├── cloud-readiness/SKILL.md             # #2  Run Everything in the Cloud
│   ├── auto-permissions/SKILL.md            # #3  Auto Mode & /permissions
│   ├── verify/SKILL.md                      # #4  Nested E2E Verification
│   ├── routines/
│   │   ├── SKILL.md                         # #5  Weekly Routines
│   │   └── references/routine-catalog.md    #     All 7 canonical routines
│   ├── high-level-prompt/SKILL.md           # #6  Outcome-Driven Prompting
│   ├── mcp-context/SKILL.md                 # #7  Tools & MCP Context
│   ├── principles-docs/SKILL.md             # #8  PRODUCT / DESIGN / SECURITY Docs
│   ├── code-review-steward/SKILL.md         # #9  Review, Stewarding & Approval
│   ├── optimize-loop/SKILL.md               # #10 Measurement-Driven Optimization
│   ├── explain-artifact/SKILL.md            # #11 Explainer Videos & Artifacts
│   └── ambitious-scope/SKILL.md             # #12 Ambitious Scope & Retry Log
├── templates/
│   ├── docs/                                # PRODUCT.md, DESIGN.md, SECURITY.md
│   ├── verify/                              # web-chrome, ios-simulator, docker-service
│   ├── mcp/mcp-stack.example.json           # Placeholder-only MCP config (${ENV_VAR})
│   └── ci/claude-code-review.yml            # GitHub Actions review workflow
├── README.md                                # English documentation
├── README.ko.md                             # Korean documentation (한국어)
├── README.zh.md                             # Simplified Chinese documentation (简体中文)
├── README.ja.md                             # Japanese documentation (日本語)
└── LICENSE                                  # MIT License
```

---

## Local Validation

Validate both plugin manifests locally after editing:

```bash
# JSON syntax check
jq . plugin.json .claude-plugin/plugin.json .claude-plugin/marketplace.json templates/mcp/mcp-stack.example.json > /dev/null

# Claude Code plugin & marketplace validation
claude plugin validate .
claude plugin validate .claude-plugin/plugin.json
claude plugin validate .claude-plugin/marketplace.json

# Antigravity native plugin validation
agy plugin validate .
```

> **Note:** Both validators pass with exit code `0` and one expected dual-platform warning each: `claude plugin validate` notes that the plugin name contains `claude`, and `agy plugin validate` notes that `commands/` is ignored by Antigravity native plugins (`commands/boris-audit.md` is used by Claude Code; in Antigravity, ask to audit the repo or use the starter prompt).

---

## Security Notes

- `templates/mcp/mcp-stack.example.json` contains **placeholder `${ENV_VAR}` references only**—no real tokens or credentials.
- No skill instructs bypassing security controls, permission checks, or CI guardrails.

---

## Attribution & Disclaimer

- **Original Thread:** Boris Cherny (`@bcherny`), December 23, 2026 — [x.com/bcherny/status/2135821781680509089](https://x.com/bcherny/status/2135821781680509089)
- **Automated Code Review & Stewarding Reference:** [t.co/qozYphSZ5k](https://t.co/qozYphSZ5k)
- This is an **unofficial community plugin** created for educational and productivity purposes. It is not officially affiliated with Anthropic, Google, or Boris Cherny.

## Contributing

Contributions, refinements, and additional E2E verifier templates are welcome! Feel free to open an issue or pull request.

## License

[MIT License](LICENSE) © 2026 [JAICHANGPARK](https://github.com/JAICHANGPARK)
