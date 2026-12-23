---
name: ambitious-scope
description: >-
  Expand underscoped tasks to match frontier model capabilities under Boris Cherny's Principle 12
  (Ask Claude to Do Things You Think Are Too Hard). Use when a user is asking for a tiny incremental fix that could be solved
  systemically, planning a full-system design-and-build with human-in-the-loop architecture gates, or logging hard tasks to retry
  1–2 months later as newer models ship.
---

# Ambitious Scope (Principle 12: Do Things You Think Are Too Hard)

The single biggest mistake people make is still prompting frontier models as if they were first-generation LLMs. Every few months a dramatically stronger model ships (the jump from Opus 4 to Opus 5.6 is night and day). **Ask for the bigger version of what you want**—and if the model cannot pull it off today, write it down and **retry in 1–2 months**. You will often be pleasantly surprised.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## Canonical Scope-Escalation Ladder (From Boris Cherny's Thread)

| Old Small Ask | Ambitious Frontier Ask |
| --- | --- |
| *"Fix this one failing test."* | *"Fix **all** our failing/flaky tests using CI data, and **keep them fixed** via a weekly Routine."* |
| *"Fix this one bug report."* | *"Monitor the **entire feedback queue**, reproduce, fix, and E2E-verify every bug."* |
| *"Build this one tiny slice."* | *"Design and build the **entire system**, keeping me in the loop for **key architectural decisions**."* |

## Workflow

1. **Audit the user's current ask for under-scoping:**
   - Identify whether the user is fixing one instance of a systemic problem, stopping short of E2E verification, or slicing a coherent system into fragile manual handoffs.
2. **Propose the Ambitious Delegation Plan:**
   - **Expanded End-to-End Scope:** What the full-system or zero-defect outcome looks like.
   - **Human-in-the-Loop Architecture Gates:** List the exact 2–5 high-leverage decisions where the agent *must* pause for human steering (data model boundaries, public API contracts, security/threat-model trade-offs, irreversible migrations, cost ceilings). Everything else runs autonomously.
   - **Verification Contract (Principle 4):** How the agent proves the whole system works E2E before declaring completion.
   - **Safety & Rollout Rails:** Feature flags, staged rollout, rollback plan, incremental reviewable PRs or checkpoints.
   - **Sustainment (Principle 5):** Optional weekly Routine to keep it healthy forever.
3. **Maintain a Frontier Retry Log (`docs/FRONTIER-RETRY-LOG.md`):**
   - When an ambitious task hits a genuine current-model ceiling, do **not** declare it permanently impossible.
   - Offer to append a crisp entry to `docs/FRONTIER-RETRY-LOG.md` with:
     - `Date Attempted` | `Model` | `Ambitious Goal` | `Exact Failure Mode / Ceiling` | `Retry Date (+1–2 months)` | `Eval / Verification Hook`
   - When revisiting later, re-run the exact same verification hook against the newer model to measure progress objectively.

## Output Format

1. **Your current ask vs. the ambitious version** (side-by-side table).
2. **Recommended Ambitious Prompt** (high-level, outcome-driven—pairing Principles 6 & 12).
3. **Human-in-the-Loop Architecture Gates** (what you steer vs. what the agent owns end-to-end).
4. **Safety & Verification Contract** (how we know it actually works).
5. **Frontier Retry Entry** (only if a task appears at the current model boundary).
