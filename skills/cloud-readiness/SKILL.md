---
name: cloud-readiness
description: >-
  Audit a repository for unattended cloud agent execution under Boris Cherny's Principle 2 (Run Everything in the Cloud).
  Use when the user wants to move work off their laptop, eliminate multiple local checkouts/stale git worktrees/parallel build freezes,
  prepare a repo to run autonomously for hours, days, or weeks, or decide whether a task needs a local vs. cloud session.
---

# Cloud Readiness (Principle 2: Run Everything in the Cloud)

Local execution was exciting early on, but over time it creates real friction: keeping a laptop awake, juggling multiple local checkouts, cleaning up stale git worktrees, and watching parallel `tsc` or build processes freeze the machine. Move almost everything to the cloud so the agent can run unattended for **hours, days, or weeks**.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## Local vs. Cloud Routing Guide

| Run in Cloud (Default) | Keep Local (Rare Exceptions) |
| --- | --- |
| Feature development, refactors, migrations | Debugging slow local Wi-Fi or local network issues |
| Multi-hour / multi-day / multi-week autonomous tasks | Cleaning up or organizing the local hard drive |
| Parallel typechecks (`tsc`), heavy builds, test suites, fuzzing | Hardware-attached devices (USB, Bluetooth, physical sensors) |
| Scheduled maintenance Routines & PR stewarding | macOS/local-only GUI debugging that cannot run in a container or simulator |

## Audit Procedure

Inspect the current repository without making destructive changes first:

1. **Bootstrap & reproducibility:**
   - Check lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `uv.lock`, `go.sum`, `Cargo.lock`, etc.).
   - Check setup automation (`.devcontainer/`, `Dockerfile`, `docker-compose.yml`, `Makefile`, setup scripts, `.github/workflows/`).
   - Flag any step requiring manual GUI clicks, interactive prompts, or undocumented global installs.
2. **Environment variables & secrets hygiene:**
   - Check `.env.example`, config loaders, and CI secrets usage.
   - Flag missing documentation for required environment variables or code that crashes instead of failing clearly when a var is unset.
   - Never print or commit actual secret values.
3. **Hardcoded local-machine assumptions:**
   - Search for absolute home paths (`/Users/`, `/home/<user>/`, `C:\Users\`), hardcoded localhost ports bound outside the repo, or references to local-only tools/binaries.
   - Check if tests or builds assume a running GUI display, host clipboard, or developer laptop audio/camera.
4. **Headless build, test & E2E verification:**
   - Confirm lint, typecheck, unit tests, and E2E verification can run non-interactively (no watch mode, no interactive pagers, deterministic exit codes).
   - Check for stale git worktrees locally (`git worktree list`) if the user is migrating from a local multi-worktree setup and recommend safe cleanup commands only after confirming no uncommitted work.
5. **Resource & parallelism safety:**
   - Identify heavy commands (`tsc`, bundlers, Docker builds, test runners) that previously stalled laptops and confirm sensible worker/CI configuration in cloud containers.

## Output Format

Deliver a concise **Cloud Readiness Report**:

1. **Readiness Verdict:** Ready / Partially Ready / Needs Setup.
2. **Blockers & Fixes Table:** Columns for `Category`, `Finding (with file path)`, `Impact on Unattended Runs`, and `Recommended Fix`.
3. **Unattended Cloud Checklist:** Actionable items ordered from highest impact to lowest (e.g., add `.devcontainer/devcontainer.json` or setup script, document `.env.example`, remove hardcoded paths, add non-interactive `verify` command).
4. **Local-Only Exceptions (if any):** Explicitly list any tasks in this repo that genuinely belong in a local session.
5. **Offer to implement:** Offer to create/update the missing setup script, `.env.example`, or `.devcontainer/` config after the user confirms.

## Multi-Platform Cloud Execution

- **Claude Code:** Run long tasks in Claude Cloud sessions so your laptop doesn't need to stay awake.
- **OpenAI Codex:** Launch unattended remote tasks with **Codex Cloud** (`codex --cloud --env <ENV_ID>`).
- **Antigravity:** Use headless/CI containers and deterministic setup scripts so workspace tasks run identically in cloud environments.
