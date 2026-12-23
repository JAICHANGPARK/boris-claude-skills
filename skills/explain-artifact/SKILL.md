---
name: explain-artifact
description: >-
  Generate interactive HTML architecture artifacts and explainer video/demo storyboards under Boris Cherny's Principle 11
  (Ask for Explainer Videos and Artifacts Often). Use when onboarding to an unfamiliar codebase, understanding a complex system
  the agent just built, attaching visual walkthroughs to a PR, or preparing technical design reviews with trade-offs and Q&A.
---

# Explainer Artifacts & Videos (Principle 11)

When diving into an unfamiliar codebase or reviewing a complex system the agent just built, interactive artifacts and explainer walkthroughs feel like **pair programming at a whiteboard**. Follow-up questions let you unpack trade-offs, key decisions, and core invariants—and you can drop these artifacts straight into PRs or design discussions with teammates.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.). Match artifact UI text to the user's language unless requested otherwise.

## Deliverable Modes

Ask or infer which deliverable fits best (or generate both when requested):

### Mode A: Interactive HTML Architecture Explorer Artifact
Create a **self-contained single-file `.html` artifact** (zero external build step or CDN dependencies required so it opens offline in any browser):
- **Executive big picture:** 2–3 sentence summary of what the system does and why it is shaped this way.
- **Interactive architecture / data-flow diagram:** Clean SVG or HTML/CSS node graph where clicking any component highlights its connections and opens a detail panel (responsibilities, key files with paths, inputs/outputs, invariants).
- **Step-by-step trace / walkthrough toggle:** Interactive "Happy Path", "Error/Edge Path", or numbered request-flow stepper.
- **Key Decisions & Trade-offs table:** Decision, Chosen Approach, Alternatives Rejected, Why, Revisit Trigger.
- **Suggested Follow-up Questions:** Clickable prompt chips users can copy back into chat to explore deeper.
- **Visual craft:** Clean typography, responsive layout, light/dark theme toggle, accessible contrast.

### Mode B: Explainer Video / Demo Storyboard
Create a structured Markdown storyboard (e.g., `docs/explainers/<topic>-storyboard.md`) ready for screen recording, Loom, or programmatic video rendering (e.g., Remotion):
- **Target audience & duration** (e.g., 60–180s PR walkthrough or 5-min architecture onboarding).
- **Scene-by-scene table:** Timestamp range, Visual / Diagram / Code Highlight (exact file path & line range), Camera/Transition cue, Narration script (conversational, crisp), On-screen callout text.
- **Recording checklist:** Seed state/data to prepare, terminal/browser zoom level, key demo interactions to show.

## Workflow

1. **Read the real code first:** Trace actual entrypoints, modules, data stores, API boundaries, and control flow before drawing a single box. Never fabricate architecture that does not exist in the repo.
2. **Consult principles docs:** If `docs/PRODUCT.md`, `docs/DESIGN.md`, or `docs/SECURITY.md` exist, surface how the design reflects them.
3. **Generate the artifact or storyboard** in a clean path (e.g., `docs/explainers/<topic>.html` or conversation artifact directory—ask before cluttering repo root).
4. **Verify accuracy & rendering:** Check that every referenced file path and symbol exists, JS/HTML has no syntax issues, and diagrams accurately reflect the code.
5. **Invite whiteboard Q&A:** Close with 3–4 sharp follow-up questions covering trade-offs, failure modes, and what would change at 10× scale.
