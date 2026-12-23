# Design Principles

> Living document guiding UI/UX, interaction quality, copywriting, and API ergonomics for both humans and AI agents.

## 1. Design Bar & Aesthetic Direction
- **Tone & personality:** `[TBD: e.g., calm, dense-but-readable, fast, developer-first]`
- **Visual hierarchy:** `[TBD: primary action emphasis, typography scale, spacing rhythm]`
- **Performance feel:** `[TBD: e.g., key interactions respond within < 500ms; optimistic UI where safe]`

## 2. Core Interaction Principles
1. **Progressive disclosure:** Show the common path cleanly; tuck advanced controls behind intentional reveals.
2. **Clear empty, loading, and error states:** Every data-driven screen must handle all three explicitly—never blank white screens or silent failures.
3. **Zero dead ends:** Errors explain what happened and the next concrete action the user can take.
4. **Consistency over novelty:** Reuse existing design tokens, components, and copy patterns before inventing new ones.

## 3. Accessibility & Localization
- Keyboard navigation, visible focus states, semantic labels, and WCAG AA contrast ratios.
- Externalize user-facing strings if multi-language support is active; avoid hardcoded text truncation assumptions.

## 4. API / Developer Experience Principles *(if applicable)*
- Predictable naming, explicit error codes/messages, sensible defaults, and strict input validation at boundaries.

## 5. Patterns to Avoid
- `[TBD: anti-pattern 1 — e.g., modal overload, mystery-meat icon buttons]`
- `[TBD: anti-pattern 2]`
