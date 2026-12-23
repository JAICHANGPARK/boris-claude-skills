---
name: principles-docs
description: >-
  Generate, audit, or update `docs/PRODUCT.md`, `docs/DESIGN.md`, and `docs/SECURITY.md` (including an explicit Threat Model)
  under Boris Cherny's Principle 8 (Document Product Principles, Design Principles, and Threat Models in Code).
  Use when codifying how a product should behave, aligning agents and teammates on design bar, or preventing overly conservative
  security assumptions by documenting what threats actually matter.
---

# Product, Design & Security Principles Docs (Principle 8)

Agents make far better decisions when your team's principles live **in the repository alongside the code**, rather than forcing the model to guess how your product should behave.

A written **threat model** (`docs/SECURITY.md`) is especially valuable: without one, agents assume the worst case everywhere and become overly conservative. Clearly documenting what matters—and what is explicitly out of scope or acceptable risk—unlocks faster, sharper engineering judgment.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.). Note: generate docs in the repo's existing documentation language (default English unless the repo uses another language or the user specifies one).

## The Three Canonical Files

| File | Core Purpose | Blueprint Template |
| --- | --- | --- |
| `docs/PRODUCT.md` | Product vision, target users, core promises, non-goals, decision heuristics when trade-offs collide | `templates/docs/PRODUCT.md` |
| `docs/DESIGN.md` | UX/UI/API design principles, interaction & visual bar, accessibility/i18n rules, patterns to avoid | `templates/docs/DESIGN.md` |
| `docs/SECURITY.md` | **Threat Model**: assets, trust boundaries, attacker profiles, top security priorities, AND explicit acceptable / out-of-scope risks | `templates/docs/SECURITY.md` |

*(Resolve templates from `${CLAUDE_PLUGIN_ROOT}/templates/docs/` in Claude Code, or `../../templates/docs/` relative to this skill in Antigravity.)*

## Workflow

1. **Inspect existing docs and codebase truth:**
   - Read `README*`, `CLAUDE.md`, `AGENTS.md`, existing `docs/*.md`, auth/middleware code, API routes, UI theme/design tokens, and config files.
   - Ground every principle in what the repo actually is—never invent fake compliance claims or generic boilerplate.
2. **Generate or update the 3 docs:**
   - For each missing doc, draft it using the corresponding template in `templates/docs/`.
   - For each existing doc, identify gaps, contradictions with the codebase, or vague statements—especially checking whether `docs/SECURITY.md` has an explicit **Acceptable Risk / Non-Goals** section to prevent over-conservative agent blocks.
   - Clearly mark any assumptions needing human sign-off with `[TBD: confirm with team]`.
3. **Wire automatic discovery:**
   - Add a brief pointer block in `CLAUDE.md` and/or `AGENTS.md` (creating neither destructively—append cleanly or propose the diff) telling agents to read `docs/PRODUCT.md`, `docs/DESIGN.md`, and `docs/SECURITY.md` before making product, UX, or security decisions.
4. **Keep docs living:**
   - Remind the user to include these 3 files in the weekly documentation Routine (`routines` #7) so principles stay accurate as the product evolves.
