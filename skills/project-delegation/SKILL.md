---
name: project-delegation
description: >-
  Plan and structure autonomous work using Boris Cherny's Principle 1 (95% Projects, 5% Tag, minimal CLI).
  Use when the user asks how to delegate a large task, run parallel AI coding projects without terminal tab-switching fatigue,
  write a Project brief with subagent orchestration, or decide between Projects, Slack Tag, and CLI.
---

# Project Delegation (Principle 1: 95% Projects, 5% Tag)

Stop juggling multiple local checkouts across terminal tabs just to keep the agent unblocked. Attention fragmentation costs more than waiting. Delegate large initiatives to **Projects** where the agent coordinates subagents and only escalates when it actually needs a human decision.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## Channel Routing Framework

| Channel | Target Share | Best For | Why |
| --- | --- | --- | --- |
| **Projects** *(Claude Desktop Code tab or equivalent multi-agent workspace)* | **~95%** | Large, multi-step initiatives (e.g., *"Build a local egress proxy"*), refactors, full features, parallel independent workstreams | Orchestrates subagents autonomously, keeps work moving without constant babysitting, escalates only when blocked |
| **Tag (Slack)** | **~5%** | Quick async triggers, filing/kicking off maintenance tasks, starting a Routine on the fly, light follow-ups from team discussions | Zero context switch out of team communication |
| **CLI** | Optional | Personal preference, tight local loops, debugging environments directly | Still loved by many engineers; no one-size-fits-all rule |

## Workflow

1. **Classify the task.** Confirm whether the request belongs in a **Project**, a **Slack Tag** ping, or a **local CLI** session.
   - If the task takes more than ~20 minutes of agent work or spans multiple files/components, recommend a **Project**.
   - If it is a quick trigger or recurring check-in from a conversation thread, recommend **Tag**.
2. **Check parallel-Project collision risk.** If the user plans to run multiple Projects concurrently on the same repository:
   - Inspect active branches/PRs (`git branch -a`, `gh pr list` if available) and identify overlapping modules, shared schemas, lockfiles, or config files.
   - Partition work cleanly by directory/boundary or sequence dependent Projects so parallel agents do not fight over merge conflicts.
3. **Draft a Project Brief & Subagent Orchestration Plan.** Produce a copy-paste-ready brief using the template below. Keep the goal high-level (pair with `high-level-prompt` and `ambitious-scope`).
4. **Define clean escalation criteria.** Explicitly state when the agent *must* pause for human input (irreversible data changes, missing credentials, genuine product/architecture ambiguity) vs. when it should keep going autonomously.

## Project Brief Template

```markdown
# Project: <Outcome-oriented title>

## Goal
<High-level description of what "done" looks like—e.g., "Build a local egress proxy that enforces allowlisted domains and logs blocked requests with zero external dependencies.">

## Principles & Context
- Read `docs/PRODUCT.md`, `docs/DESIGN.md`, and `docs/SECURITY.md` before designing.
- Relevant MCP/tools: <GitHub / Datadog / Slack / BigQuery / Google Docs>

## Parallel Scope Boundary
- Owns: <directories, packages, or services>
- Avoids (owned by other active Projects): <paths or systems>

## Subagent Coordination
- Coordinate subagents as needed for exploration, implementation, testing, and code review.
- Keep main progress visible; do not stop for minor tactical check-ins.

## Verification Contract (Principle 4)
- Must pass end-to-end verification before claiming completion: <nearest `.claude/skills/verify/SKILL.md`, simulator, Chrome flow, Docker stack, or CLI test>.

## Escalation Criteria (Only interrupt human when...)
- A key architectural decision has irreversible trade-offs not covered by `docs/PRODUCT.md` or `docs/SECURITY.md`.
- Required external access, secrets, or infrastructure is unavailable.
- Verification reveals a product ambiguity that requires human judgment.
```

## Notes for Multi-Platform Users

- **Claude Code:** Create a new project in the **Code** tab of the Claude Desktop app for each major workstream, or trigger quick tasks with **Tag** in Slack.
- **Antigravity:** Run separate conversations or subagents/swarms scoped to independent modules so you stay out of manual tab-switching.
- **OpenAI Codex:** Use `codex agents`, Codex Desktop threads, or `--worktree` for isolated parallel workstreams instead of juggling manual local checkouts.
