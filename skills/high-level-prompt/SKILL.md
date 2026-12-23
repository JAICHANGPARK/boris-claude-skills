---
name: high-level-prompt
description: >-
  Rewrite micromanaging, step-by-step prompts into concise, outcome-driven peer-level prompts under Boris Cherny's Principle 6
  (Say What You Want, Don't Micromanage). Use when the user asks to improve a prompt, wants to stop over-specifying agent steps,
  or shares a rigid checklist prompt that could achieve much better results at a higher level of abstraction.
---

# High-Level Prompting (Principle 6: Don't Micromanage)

With older models, you had to spell out every single step and supervise progress closely. Modern frontier models work best when you talk to them **like a capable teammate**: state the **outcome, data source, quality bar, and cadence**, and let the agent choose the best execution strategy.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## Canonical Contrast (From Boris Cherny's Thread)

**Micromanaging (Avoid):**
> "Audit every unit test in `tests/unit/` and run them 5 times to find flaky tests. Write the results to `results.txt`. Then start a new agent to verify each result. Then give me the list so I can confirm and tell you which tests to fix."

**Outcome-Driven (Prefer):**
> "Fix the root cause of all our flakes. Use CI data to find flakes. Be thorough. Do this every week."

Notice what improved:
- Dropped arbitrary plumbing (`5 times`, `results.txt`, manual subagent handoff).
- Pointed at **real data** (`CI data`) instead of guessing a small local sample (`tests/unit/`).
- Removed an unnecessary human bottleneck (`tell you which tests to fix`).
- Focused on **root cause** and **thoroughness**, plus **recurring cadence** (`every week`).

## Diagnostic Anti-Patterns

When reviewing a user's prompt, flag these micromanagement signals:

1. **Prescribed scratch files / intermediate formats** (e.g., *"save to `results.txt`, then parse it"*).
2. **Hardcoded arbitrary loops/thresholds** (e.g., *"run 5 times"*, *"check only the first 10 files"*) when the real source of truth is broader (CI history, full test suite, production telemetry).
3. **Rigid agent plumbing** (e.g., *"spawn agent A, then agent B to check agent A"*) instead of trusting the orchestrator to decompose work.
4. **Unnecessary mid-flight approval gates** for reversible or clearly desirable actions.
5. **Narrow scope bias** (fixing one symptom instead of the underlying class of problem—see `ambitious-scope`).

## Rewrite Workflow

1. **Extract the true goal:** What outcome does the user actually care about when this succeeds?
2. **Strip tactical scaffolding:** Remove brittle step-by-step instructions that constrain better strategies.
3. **Preserve real constraints:** Keep genuine non-negotiables (security invariants, public API stability, target SLA, budget, specific data sources/MCPs, E2E verification requirement).
4. **Return 3 concise sections:**
   - **What was micromanaged:** Bullet list of anti-patterns found in the draft.
   - **High-level rewrite:** Crisp, copy-paste-ready Boris-style prompt (1–4 sentences).
   - **Optional upscoped version:** An even bigger version using Principle 12 (`ambitious-scope`)—e.g., making it recurring (`routines`) or expanding from a single case to the entire system with an explicit human architecture gate.
