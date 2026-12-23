---
name: mcp-context
description: >-
  Audit missing operational context and design safe MCP integrations under Boris Cherny's Principle 7 (Give Claude Your Tools and MCPs).
  Use when the agent makes poor judgments or misses the big picture, when setting up GitHub/Datadog/Slack/BigQuery/Google Docs MCP servers,
  or when scaffolding `.mcp.json` / `mcp_config.json` with environment-variable placeholders.
---

# MCP & Context Integration (Principle 7: Give Claude Your Tools and MCPs)

Whenever the agent makes a bad judgment call or misses the big picture, the root cause is usually **missing context**, not lack of intelligence. Ask one diagnostic question every time:

> **"What context did the agent need to do this better?"**

Connect the same everyday work tools you look at—**GitHub, Datadog, Slack, BigQuery, Google Docs** (and team equivalents)—so the agent operates with the same big picture you see.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## Core MCP Stack Mapping

| Context Domain | Canonical Tool (Boris's Stack) | Common Alternatives | Questions It Unlocks |
| --- | --- | --- | --- |
| **Source, PRs & CI** | **GitHub** | GitLab, Buildkite | Why did CI fail? Which tests flake? What did reviewers ask? |
| **Observability & Errors** | **Datadog** | Sentry, Grafana, OpenTelemetry | Is this error real in prod? Where is latency spent? Did the deploy regress p95? |
| **Team Discussions** | **Slack** | Teams, Discord, Linear comments | Why was this trade-off made? Are users complaining about a regression? |
| **Product & Usage Data** | **BigQuery** | Snowflake, Postgres, ClickHouse | How many users hit this path? Did the experiment win? What's the real traffic shape? |
| **Specs & Design Docs** | **Google Docs** | Notion, Confluence | What are the product goals, launch criteria, and stakeholder constraints? |

## Safety Rule

- **Never** hardcode tokens, API keys, or service-account contents into `.mcp.json`, `mcp_config.json`, or repository docs.
- Always reference `${ENV_VAR}` placeholders and keep local secrets in ignored `.env` files or OS keychains/secret managers.

## Workflow

1. **Run the Context-Gap Audit:**
   - Ask about (or inspect from recent failures/PRs) what information the agent lacked.
   - Inspect existing `.mcp.json`, `mcp_config.json`, `.github/workflows/`, `docs/`, and dependency manifests to see which tools the team already uses.
2. **Map gaps to concrete MCP servers:**
   - Recommend only the high-signal MCP servers that close real blind spots—prefer read-only/least-privilege scopes first.
3. **Scaffold configuration safely:**
   - Reference `templates/mcp/mcp-stack.example.json` (`${CLAUDE_PLUGIN_ROOT}/templates/mcp/mcp-stack.example.json` in Claude Code, or `../../templates/mcp/mcp-stack.example.json` relative to this skill in Antigravity).
   - Adapt server entries to **`.mcp.json`** (Claude Code), **`mcp_config.json`** (Antigravity), or **`codex mcp` / `.codex/config.toml`** (OpenAI Codex) using `${ENV_VAR}` placeholders only.
4. **Log a Context-Gap Postmortem (optional):**
   - For recurring misses, append a crisp 3-line entry to `docs/CONTEXT-GAPS.md` (if desired): *Symptom → Missing Context → Tool/MCP or Doc Added*.
   - Also check whether missing context actually belongs in code as `docs/PRODUCT.md`, `docs/DESIGN.md`, or `docs/SECURITY.md` (`principles-docs`).
