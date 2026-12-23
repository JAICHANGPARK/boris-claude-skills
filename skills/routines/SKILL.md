---
name: routines
description: >-
  Design, schedule, and run autonomous recurring maintenance Routines under Boris Cherny's Principle 5 (Use Routines Heavily).
  Use when setting up weekly automated chores—deleting dead code, fuzzing to find crashes, inlining shipped experiments,
  fixing flaky tests, optimizing CI speed, reducing bundle size, or keeping documentation up to date—or when launching a Routine via natural intent.
---

# Weekly Routines (Principle 5: Use Routines Heavily)

Routines let the agent do recurring maintenance on a schedule **without you having to check in**. You do not need to spend an hour crafting a "perfect prompt"—just state your intent naturally to Claude or Tag (or schedule it in Antigravity automations). The agent understands what you mean and turns it into steady repository hygiene.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## All 7 Canonical Maintenance Routines

Consult [references/routine-catalog.md](./references/routine-catalog.md) for full high-level prompts, data sources, verification hooks, and safety guardrails for every routine:

1. **Delete dead code** — Find and remove unused files, exports, dependencies, and unreachable branches safely.
2. **Fuzz the app to find crashes** — Generate edge-case/malformed/property-based inputs against parsers, APIs, and UI flows to uncover crashes and fix root causes.
3. **Inline shipped experiments** — Detect 100%-rolled-out or retired feature flags/experiments, inline the winning path, and remove obsolete control paths and tests.
4. **Fix flaky tests** — Pull CI flake history data, isolate root causes (timing, shared state, ordering), fix cleanly, and verify stability.
5. **Optimize CI speed** — Profile workflow durations (especially p90), eliminate bottlenecks, cache/parallelize safely, and track weekly deltas.
6. **Reduce bundle size** — Analyze build bundles/assets, catch regressions, tree-shake/lazy-load heavy dependencies, and verify E2E.
7. **Keep documentation up to date** — Compare recent merged PRs against `README*`, `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md`, and API references; update drifted docs.

## Workflow

1. **Inspect the repository** to determine which of the 7 routines apply right now:
   - Check CI workflows (`.github/workflows/`, Buildkite, etc.), test framework, feature-flag SDKs/patterns, bundler configs (`vite`, `webpack`, `next`, `esbuild`, etc.), fuzzing tools, and docs structure.
2. **Recommend a tailored weekly schedule** (staggered days/cadences so PRs are small, reviewable, and don't collide on the same files).
3. **Draft natural, high-level Boris-style prompts** (never micromanaged checklists—see `high-level-prompt`).
4. **Attach E2E verification (Principle 4) & PR guardrails** to every routine:
   - One focused draft PR or branch per routine run.
   - Must pass nearest `.claude/skills/verify/SKILL.md` (and existing tests/builds).
   - Never delete public APIs or risky runtime code without clear proof of zero references + tests passing.
5. **Deliver copy-paste triggers** for:
   - **Claude Code / Slack Tag:** Natural one-to-two sentence Routine instructions ready to schedule.
   - **OpenAI Codex:** Ready to trigger with `$routines` or schedule via Codex Automations.
   - **Antigravity:** Equivalent prompt ready for `/schedule` or the `routine-runner` subagent.
6. **Offer immediate first run:** Ask if the user wants to run one of the routines right now via `routine-runner` to establish a clean baseline.
