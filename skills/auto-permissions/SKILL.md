---
name: auto-permissions
description: >-
  Configure Auto Mode and least-privilege command permissions under Boris Cherny's Principle 3 (Use Auto Mode for Everything).
  Use when the user is tired of approving "yes, yes, yes" prompts, wants to tune `/permissions`,
  audit repository scripts for false-positive permission blocks, or design safe `.claude/settings.json` allow/deny rules.
---

# Auto Permissions (Principle 3: Auto Mode for Everything)

Clicking *"yes, yes, yes"* on every command approval drains focus and halts autonomous progress. **Auto Mode** uses a second Claude reviewer to judge whether each tool call should be allowed—it is **free and included on all plans**. Over time it learns your patterns; whenever it blocks something safe that you *would* allow, run `/permissions` and allow it **once** or **always**.

> **Language rule:** Always respond in the user's language (English, Korean, Chinese, Japanese, etc.).

## Safety Guardrail

- **Never** recommend bypassing security controls, disabling safety checks blindly, or granting broad destructive wildcards (such as blanket `rm -rf` or unrestricted credential/network exfiltration rules).
- Always keep permission rules **least-privilege** and scoped to real, auditable commands needed by this repository.

## Workflow

1. **Explain the Auto Mode feedback loop clearly (brief):**
   - Enable Auto Mode so routine safe tool calls run uninterrupted.
   - When Auto Mode blocks a safe command it should have permitted, run `/permissions` and choose **allow this once** or **always allow** so future sessions get smarter.
   - Reserve explicit `deny` rules for genuinely dangerous or irreversible operations (e.g., force-pushing to `main`, deleting production data, reading secrets files directly).
2. **Audit repository commands:**
   - Inspect `package.json`, `Makefile`, `pyproject.toml`, `justfile`, `Cargo.toml`, `go.mod`, CI workflows, and `.claude/settings.json` (if present).
   - Categorize commands into three tiers:
     - **Safe Read / Check (always-allow candidates):** tests, lint, typecheck, build, `git status`, `git diff`, `git log`, read-only schema/docs checks.
     - **Scoped Write / Dev Loop (context-dependent):** package installs, code generators, local Docker compose up/down, creating feature branches/draft PRs.
     - **High-Risk / Ask or Deny:** force push, prod deploys, destructive DB drops/migrations, secret printing, `curl | sh`, modifying `.env` or credential stores.
3. **Spot false-positive triggers in scripts:**
   - Flag opaque shell one-liners or wrapper scripts that mix safe checks with risky side effects (making it hard for Auto Mode's reviewer to approve cleanly).
   - Recommend splitting clean read/test/verify commands into explicit named scripts (e.g., `npm run verify`, `make test-e2e`).
4. **Propose a least-privilege `.claude/settings.json` snippet:**
   - Provide a ready-to-review JSON snippet tailored to the detected repo stack, highlighting exactly what is allowed and what remains guarded.
   - Do **not** overwrite existing `.claude/settings.json` without showing the diff and getting user confirmation if it contains custom policies.

## Example `.claude/settings.json` Structure

Adapt strictly to the project's actual toolchain:

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff:*)",
      "Bash(git log:*)",
      "Bash(npm test:*)",
      "Bash(npm run lint:*)",
      "Bash(npm run typecheck:*)",
      "Bash(npm run build:*)"
    ],
    "deny": [
      "Bash(git push --force:*)",
      "Bash(git push -f:*)",
      "Read(.env)",
      "Read(.env.*)"
    ]
  }
}
```

## Multi-Platform Note

- On **Claude Code**, Auto Mode + `/permissions` directly implements this learning loop.
- On **OpenAI Codex**, use `codex --approve-for-me` (automatic review within the `workspace-write` sandbox) and configure scoped policies in `.codex/config.toml`.
- On **Antigravity**, apply the same least-privilege command split and explicit script naming so workspace policy and auto-approval rules stay clean and predictable.
