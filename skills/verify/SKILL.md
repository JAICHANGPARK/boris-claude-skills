---
name: verify
description: >-
  Create, nest, and run end-to-end (E2E) verification skills under Boris Cherny's Principle 4 (Give Claude a Way to Verify Its Work).
  Use when setting up `.claude/skills/verify/SKILL.md` (including nested monorepo verifiers), verifying web apps with a browser/Chrome extension,
  mobile apps with iOS Simulator, backend services with Docker containers, or CLI/library packages end-to-end.
---

# E2E Verification (`verify` — Principle 4)

Giving the agent a real way to verify its own work **end-to-end** is one of the single highest-leverage practices in agentic engineering. When the agent can run the app, click through flows, inspect screenshots/logs, and assert real outputs, it catches bugs, edge cases, and visual discrepancies *before* handing work back—and unlocks both **optimization loops (Principle 10)** and **ambitious autonomous runs (Principles 1 & 12)**.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## Core Pattern: Nested `verify` Skills

Place a `verify` skill directly inside `.claude/skills/verify/SKILL.md` (Claude Code) or `.agents/skills/verify/SKILL.md` (OpenAI Codex & Antigravity) at the repo root **and** inside any sub-package/service that needs its own verification steps. You can create as many nested verifiers as needed—the agent automatically discovers the closest relevant one.

```text
repo/
├── .claude/skills/verify/SKILL.md          # Repo-wide smoke check / orchestration
├── apps/web/.claude/skills/verify/SKILL.md # Web E2E via Chrome extension / browser
├── apps/ios/.claude/skills/verify/SKILL.md # Mobile E2E via iOS Simulator
└── services/api/.claude/skills/verify/SKILL.md # Backend E2E via Docker Compose
```

## Choose the Right E2E Modality

| Project Type | Preferred Verification Method | Ready Template |
| --- | --- | --- |
| **Web / Frontend** | Claude Chrome extension or browser automation clicking through real user flows, checking console/network errors, and verifying visual layout | `templates/verify/web-chrome-verify.md` |
| **Mobile / iOS** | Built-in iOS Simulator in Claude Desktop: build, install, boot, drive key screens, inspect screenshots & crash logs | `templates/verify/ios-simulator-verify.md` |
| **Backend / Services** | Spin up Docker containers / Compose stack, wait for health checks, hit real HTTP/gRPC endpoints & DB state, tear down cleanly | `templates/verify/docker-service-verify.md` |
| **CLI / Libraries** | Run compiled CLI / imported library against real fixture inputs, assert stdout/stderr, exit codes, and edge cases | Inline minimal spec below |

*(When resolving templates, check `${CLAUDE_PLUGIN_ROOT}/templates/verify/` in Claude Code, or `../../templates/verify/` relative to this skill directory in Antigravity.)*

## Workflow A: Scaffold Nested `verify` Skills

1. **Discover verifiable surfaces:** Inspect the workspace layout (`apps/`, `packages/`, `services/`, `ios/`, `Dockerfile`, `docker-compose.yml`, `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`).
2. **Check existing verifiers:** Look for any existing `.claude/skills/verify/SKILL.md` or `.agents/skills/verify/SKILL.md` and preserve useful custom steps.
3. **Select templates per surface:** Map each app/service to Web, iOS, Docker, or CLI verification.
4. **Ground every command in the real repo:** Fill in exact build, start, healthcheck, port, test-account (placeholder/seed only—never real secrets!), key user journeys, and teardown commands from the actual codebase.
5. **Write nested `.claude/skills/verify/SKILL.md` files** with clear pass/fail criteria and visual/log inspection steps.
6. **Dry-run the verifier once** (when feasible in the current environment) to confirm it actually works end-to-end.

## Workflow B: Execute Verification

When verifying a change:
1. Locate the nearest `.claude/skills/verify/SKILL.md` for every modified package/service.
2. Start the target system cleanly (browser preview, simulator, Docker stack, or built CLI).
3. Exercise both the **happy path** and **changed edge cases** (empty states, error handling, boundary inputs, visual parity on UI changes).
4. Capture concrete evidence: exact commands run, HTTP/exit codes, console/log check results, or screenshot observations.
5. If anything fails, diagnose the root cause, fix it, and re-run verification until green.
6. Clean up temporary servers/containers spawned strictly for verification.
