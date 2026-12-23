---
name: verify
description: End-to-end web verification using the browser / Claude Chrome extension to click through real flows, inspect console errors, and verify visual layout.
---

# Web App E2E Verification (`verify`)

Adapt placeholders (`<...>`) to your web app's real scripts, ports, and critical user journeys. Save to `.claude/skills/verify/SKILL.md` (or nested `apps/web/.claude/skills/verify/SKILL.md`).

## 1. Start the App Cleanly
1. Build / install dependencies if needed: `<npm ci && npm run build>` (or framework equivalent).
2. Launch dev or production preview server in the background: `<npm run dev -- --port 3000>`.
3. Poll until `http://localhost:<3000>/<health-or-root>` responds with HTTP 200.

## 2. Exercise Critical User Flows (Chrome Extension / Browser)
1. Open `http://localhost:<3000>` in the browser (Claude Chrome extension or Playwright/DevTools).
2. Sign in with local seed/test account if auth is required (never use production credentials).
3. Click through the primary user journey affected by your change:
   - Happy path end-to-end (verify real UI state updates and persistence across reload).
   - Edge/error states (empty state, invalid form input, failed network/API response).
4. Inspect **Browser Console** and **Network** tab:
   - Zero uncaught exceptions or React/runtime hydration errors.
   - Zero unexpected 4xx/5xx requests.
5. Check **visual layout & responsiveness** (desktop + narrow/mobile viewport):
   - No clipped text, overlapping controls, broken images, or unreadable contrast.

## 3. Measure Performance (Optional — Pair with Principle 10)
- Record key interaction latency (e.g., navigation or button click to settled paint).

## 4. Clean Up & Report
1. Stop any background preview server started for verification.
2. Report: flows tested, console/network status, visual observations, and latency metrics (if measured).
