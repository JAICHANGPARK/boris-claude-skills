---
name: code-review-steward
description: >-
  Automate effort-tiered code review, autonomous PR stewarding, and merge-readiness approval checks under Boris Cherny's Principle 9
  (Automate Code Review, Stewarding, and Approval). Use when running `/code-review low|medium|high`, stewarding a PR to merge-ready
  (fixing CI/build/tests and resolving review comments), setting up CI-based Claude reviews, or evaluating PR approval criteria.
---

# Automated Code Review, Stewarding & Approval (Principle 9)

At Anthropic, most code review, **stewarding** (fixing failing tests/builds and resolving review comments so a PR can merge), and PR approval are automated with Claude. Beyond cutting human review load, thorough automated review raises reliability and quality—often catching more subtleties than rushed human skims.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## 1. Effort-Tiered Code Review

Choose the effort level that matches risk and cost:

| Tier | Trigger | Focus | Best For |
| --- | --- | --- | --- |
| **`low`** | `/code-review low` | Fast, low-cost sanity pass: obvious bugs, broken imports, lint/style slips, dead code, accidental debug logs | Small refactors, doc tweaks, rapid pre-push checks |
| **`medium`** *(default)* | `/code-review medium` | Thorough correctness pass: logic bugs, edge cases, error handling, test coverage, API compatibility, `PRODUCT.md`/`DESIGN.md` alignment | Normal feature & bugfix PRs |
| **`high`** | `/code-review high` | Deep adversarial pass: architecture, concurrency/races, data migrations, performance regressions, and `docs/SECURITY.md` threat-model audit | Auth/security, payments, core infrastructure, large rewrites |

**Review output format:** Group findings strictly by severity (**Critical / Must-Fix**, **Important**, **Minor / Nit**), cite exact file paths & lines, explain concrete failure modes, and verify findings against real code (no speculative noise).

## 2. Autonomous PR Stewarding

Taking a PR all the way from "open" to "merge-ready":

1. **Inspect PR state:** Check diff, CI check statuses, failing logs, merge conflicts, and all unresolved review comments (`gh pr view`, `gh pr checks`, `gh pr diff`, or platform tools).
2. **Fix CI / build / test failures at the root cause:** Reproduce locally, fix properly (no disabling tests or weakening assertions), and re-run affected suites.
3. **Address every review comment:**
   - Valid issue → implement clean fix + test.
   - Disagreement or intentional trade-off → reply with concrete evidence referencing code or `docs/PRODUCT.md` / `docs/DESIGN.md` / `docs/SECURITY.md`.
   - Out-of-scope suggestion → acknowledge clearly and suggest a follow-up issue/PR rather than bloating the diff.
4. **Re-run E2E verification (Principle 4):** Execute the nearest `.claude/skills/verify/SKILL.md` after final edits.
5. **Report merge readiness:** Summarize changes made, tests/checks passing, and any remaining human decision required.

*(Tip: delegate full PR steward loops to the bundled `pr-steward` subagent.)*

## 3. Approval Criteria & CI Automation

Before recommending approval, verify ALL gates:
- [ ] All required CI checks (lint, typecheck, build, unit/integration, E2E `verify`) are green.
- [ ] Diff aligns with `docs/PRODUCT.md`, `docs/DESIGN.md`, and `docs/SECURITY.md` threat model (no unaccepted security regressions).
- [ ] Zero unresolved critical/important review comments.
- [ ] Diff is minimal, clean, and has appropriate test coverage for new behavior.

**CI vs. In-Session:**
- Boris personally runs **all code reviews in CI**; others prefer running `/code-review` (Claude Code) or `codex review` (OpenAI Codex) inside the coding session. All approaches work—support whichever fits the team.
- Use `templates/ci/claude-code-review.yml` (`${CLAUDE_PLUGIN_ROOT}/templates/ci/claude-code-review.yml` in Claude Code, or `../../templates/ci/claude-code-review.yml` relative to this skill in Antigravity) as a starter GitHub Actions workflow.
- Reference write-up on Anthropic's automated review & stewarding approach: `https://t.co/qozYphSZ5k`
