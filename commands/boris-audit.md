---
description: Audit the current repository against all 12 Boris Cherny workflow principles and produce a maturity scorecard with next steps.
argument-hint: "[optional focus area or directory]"
---

Audit the current repository against **all 12 principles** from Boris Cherny's (`@bcherny`) Claude Code workflow. If an argument (`$ARGUMENTS`) is provided, focus extra depth on that directory or principle area while still completing the 12-row overview.

Respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## Inspection Checklist

Inspect real files in the repository before scoring (do not guess):
- Root & instructions: `README*`, `CLAUDE.md`, `AGENTS.md`, `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md`, `docs/FRONTIER-RETRY-LOG.md`
- Verification skills: `.claude/skills/verify/SKILL.md`, `.agents/skills/verify/SKILL.md`, nested `**/verify/SKILL.md`
- Cloud / environment: `.devcontainer/`, `Dockerfile`, `docker-compose.yml`, `.env.example`, lockfiles, setup scripts, hardcoded local paths
- Permissions & MCP: `.claude/settings.json`, `.mcp.json`, `mcp_config.json` (never print secret values!)
- Automation & CI: `.github/workflows/`, test suites, flake/retry configs, bundle analyzers, feature-flag configs, docs freshness vs. recent `git log`

## Scorecard Output

Return a clean 12-row Markdown table with exact status badges (`✅ Ready`, `⚠️ Partial`, `❌ Missing`) and concrete file-path evidence:

| # | Principle | Status | Evidence Found | Highest-Leverage Next Step (Skill) |
| --- | --- | --- | --- | --- |
| 1 | 95% Projects, 5% Tag | | | `project-delegation` |
| 2 | Run Everything in the Cloud | | | `cloud-readiness` |
| 3 | Auto Mode & Permissions | | | `auto-permissions` |
| 4 | End-to-End Verification (`verify`) | | | `verify` |
| 5 | Weekly Maintenance Routines | | | `routines` |
| 6 | High-Level Prompting | | | `high-level-prompt` |
| 7 | Tools & MCP Context | | | `mcp-context` |
| 8 | Product / Design / Threat Model Docs | | | `principles-docs` |
| 9 | Automated Code Review & Stewarding | | | `code-review-steward` |
| 10 | Optimization Loops (CI / Bundle / Latency) | | | `optimize-loop` |
| 11 | Explainer Videos & Artifacts | | | `explain-artifact` |
| 12 | Ambitious Scope & Retry Log | | | `ambitious-scope` |

After the table, highlight the **Top 3 Immediate Actions** that will give the biggest boost to autonomy and quality in this repo, and offer to execute the top one right away.
