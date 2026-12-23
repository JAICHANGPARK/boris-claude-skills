---
name: verify
description: End-to-end iOS verification using the built-in iOS Simulator in Claude Desktop (build, install, launch, drive UI flows, inspect screenshots and crash logs).
---

# iOS App E2E Verification (`verify`)

Adapt placeholders (`<...>`) to your Xcode scheme, bundle ID, and simulator target. Save to `.claude/skills/verify/SKILL.md` (or nested `apps/ios/.claude/skills/verify/SKILL.md`).

## 1. Build for Simulator
1. List available simulators if needed: `xcrun simctl list devices available`.
2. Build app for simulator without code-signing friction:
   ```bash
   xcodebuild \
     -scheme <YourAppScheme> \
     -destination 'platform=iOS Simulator,name=<iPhone 16>' \
     -derivedDataPath build/DerivedData \
     build
   ```

## 2. Launch & Exercise Flows in iOS Simulator
1. Open the app inside the **Claude Desktop built-in iOS Simulator** (or `xcrun simctl boot` / `install` / `launch <com.example.yourapp>`).
2. Walk through the changed screens and primary user flows:
   - Launch cleanly with no immediate crash or blank screen.
   - Tap through navigation, forms, loading, empty, and error states.
   - Check Dynamic Type / safe-area insets / dark mode if UI layout changed.
3. Capture screenshots for visual verification of changed screens.

## 3. Inspect Logs & Crashes
- Check simulator runtime logs for unhandled exceptions, layout constraint warnings, or fatal errors.
- Confirm no new crash reports were generated for `<com.example.yourapp>`.

## 4. Report Evidence
- Report simulator device/OS version, build status, flows exercised, screenshot check summary, and any UI or log anomalies found and fixed.
