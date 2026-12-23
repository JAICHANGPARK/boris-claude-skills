---
name: optimize-loop
description: >-
  Run iterative, measurement-driven optimization loops for CI time, bundle size, and runtime performance under Boris Cherny's Principle 10
  (Optimize Everything with Claude). Always pairs with E2E verification (Principle 4) and concrete target SLAs such as
  "p90 CI under 5 minutes" or "button click loads page in under 500ms".
---

# Optimization Loop (Principle 10: Optimize Everything with Claude)

Starting with Opus 4.8 and newer frontier models, agents excel at systematic optimization—cutting CI duration, shrinking bundles, and accelerating product UX. The critical multiplier is pairing this skill with **Principle 4 (`verify`)** so the agent can **profile and test end-to-end** on every single iteration.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## Canonical Benchmark Patterns (From Boris Cherny's Thread)

- **CI speed:** *"Optimize 90th-percentile CI time to under 5 minutes, and keep tuning weekly."*
- **Product latency:** *"Make clicking the blue button load the page in under 500ms. Keep iterating and testing until the target is met."*
- **Bundle / memory / build:** Define a single crisp numeric target (e.g., JS initial bundle `< 150KB gzip`, cold build `< 30s`).

## Mandatory Optimization Loop

Never guess or declare victory from code inspection alone. Repeat this disciplined cycle:

1. **Define the metric & target SLA:**
   - Lock down the exact metric (`p90 CI duration`, `bundle bytes gzip`, `click-to-render ms`, `query p95`), how it is measured, and the stopping target.
   - Confirm an E2E verifier exists (nearest `.claude/skills/verify/SKILL.md`). If none exists, create a minimal reproducible benchmark + `verify` hook first.
2. **Capture a reproducible baseline:**
   - Run multiple samples when measuring latency/timing (report median / p90, not a lucky single run) and record exact command + environment.
3. **Profile the real bottleneck:**
   - Use actual profilers/traces/logs (CI step timings, bundle analyzer, browser DevTools trace, flamegraph, `EXPLAIN ANALYZE`, compiler diagnostics). Target the **#1 bottleneck**, not micro-optimizations.
4. **Apply one focused, safe optimization:**
   - Keep changes clean, understandable, and reversible.
   - Never drop required tests, weaken correctness, or trade away UX/security invariants from `docs/PRODUCT.md` or `docs/SECURITY.md`.
5. **Re-measure & verify E2E:**
   - Re-run the exact same benchmark command **and** the E2E `verify` suite.
   - **If strictly better AND verified:** keep the change and log the delta in a results table.
   - **If flat, noisy, or regressed (or breaks E2E):** revert immediately and try the next hypothesis.
6. **Iterate until target is met** (or diminishing returns / architectural ceiling is reached—then report the ceiling and options to the user).
7. **Lock in gains & schedule weekly tuning:**
   - Propose adding a regression guard/budget check in CI and converting the target into a recurring **weekly Routine (Principle 5)** so performance never silently rots.

## Progress Table Format

```markdown
| Iteration | Hypothesis / Change | Before | After | Delta | E2E Verify | Kept? |
| --- | --- | --- | --- | --- | --- | --- |
| Baseline | Current main | 8m 42s (p90) | — | — | ✅ | — |
| 1 | Cache deps + split test shards | 8m 42s | 5m 55s | -32% | ✅ | Yes |
```
