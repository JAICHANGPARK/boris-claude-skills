# Canonical Weekly Routine Catalog

Reference prompts and guardrails for all 7 recurring maintenance routines from Boris Cherny's Principle 5. Keep prompts concise and outcome-driven—do not micromanage step-by-step file plumbing.

---

## 1. Delete Dead Code

- **Recommended cadence:** Weekly (e.g., Monday morning)
- **Boris-style prompt:**
  > "Find and delete provably dead code, unused exports, unreachable files, and unused dependencies in this repo. Respect public API boundaries, verify everything end-to-end, and open a clean PR grouped safely. Do this every week."
- **Data sources:** Compiler/bundler diagnostics, static export analyzers (`knip`, `ts-prune`, `vulture`, `deadcode`, `cargo udeps`), git blame/reference search.
- **Verification & guardrails:** Confirm zero dynamic/reflection/string references before removing; exclude published library entrypoints unless deprecated; run full build, tests, and `verify`.

## 2. Fuzz the App to Find Crashes

- **Recommended cadence:** Weekly (e.g., Tuesday night)
- **Boris-style prompt:**
  > "Fuzz our core input handlers, parsers, API endpoints, and critical user flows to uncover crashes, unhandled exceptions, or panics. Fix the root cause of every reproducible crash, add regression tests, and verify end-to-end. Do this every week."
- **Data sources:** API schemas, CLI flags, parser entrypoints, existing fuzz harnesses (`fast-check`, `hypothesis`, `go test -fuzz`, `cargo-fuzz`, Playwright chaos/monkey tests).
- **Verification & guardrails:** Run strictly against local/staging/sandbox environments—never production; preserve minimized failing seed inputs as permanent regression tests.

## 3. Inline Shipped Experiments

- **Recommended cadence:** Weekly (e.g., Wednesday morning)
- **Boris-style prompt:**
  > "Find all shipped or permanently rolled-out experiments and stale feature flags. Inline the winning code path, remove the dead branch and obsolete tests/config, verify E2E, and summarize each flag cleaned up. Do this every week."
- **Data sources:** Feature-flag config files, LaunchDarkly/Statsig/GrowthBook/Firebase Remote Config exports (via MCP or repo JSON), flag constants in code.
- **Verification & guardrails:** Only inline flags confirmed 100% rolled out or retired (never guess live A/B experiments without checking flag state or asking); remove flag definitions only after code paths are gone.

## 4. Fix Flaky Tests

- **Recommended cadence:** Weekly (e.g., Thursday morning)
- **Boris-style prompt:**
  > "Fix the root cause of all our flaky tests. Use CI data to find flakes. Be thorough, verify stability, and keep them fixed. Do this every week."
- **Data sources:** CI run history / retry logs (GitHub Actions API/MCP, Buildkite, Datadog CI Visibility, JUnit XML).
- **Verification & guardrails:** Fix root causes (race conditions, fake timers, test isolation, non-deterministic ordering, network leakage)—do **not** simply add retries, sleeps, or `.skip()`.

## 5. Optimize CI Speed

- **Recommended cadence:** Weekly (e.g., Friday morning)
- **Boris-style prompt:**
  > "Optimize our 90th-percentile CI time toward under 5 minutes (or beat last week's p90 by a measurable margin). Profile slow jobs and steps, apply safe caching/parallelization/work reductions, verify nothing is skipped, and report before/after p90. Do this every week."
- **Data sources:** Recent 30–100 CI workflow runs (via GitHub/CI MCP or CLI), job timing breakdowns, cache hit rates.
- **Verification & guardrails:** Never weaken or drop required checks to game the number; verify full test coverage remains identical. Pair with `optimize-loop`.

## 6. Reduce Bundle Size

- **Recommended cadence:** Weekly (e.g., Monday afternoon)
- **Boris-style prompt:**
  > "Measure our production bundle/binary sizes, identify the biggest unnecessary weight or recent regressions, and safely reduce bundle size without sacrificing UX or functionality. Verify E2E and report exact before/after byte deltas. Do this every week."
- **Data sources:** Build analyzer stats (`vite-bundle-visualizer`, `@next/bundle-analyzer`, `source-map-explorer`, `webpack-bundle-analyzer`, `go tool size`, APK/IPA size reports).
- **Verification & guardrails:** Avoid breaking dynamic imports or lazy-load error states; verify critical UI flows and load performance end-to-end (`verify`).

## 7. Keep Documentation Up to Date

- **Recommended cadence:** Weekly (e.g., Friday afternoon)
- **Boris-style prompt:**
  > "Compare all changes merged this week against our README files, API docs, `docs/PRODUCT.md`, `docs/DESIGN.md`, and `docs/SECURITY.md`. Update drifted commands, links, screenshots, and architecture notes so docs match reality. Do this every week."
- **Data sources:** Recent git commits/PRs (`git log --since="7 days ago"`), CLI `--help` output, route/schema definitions, existing markdown docs.
- **Verification & guardrails:** Verify relative markdown links, code snippets, and referenced file paths exist; do not invent unverified product claims or overwrite intentional design rationale without flagging it.
