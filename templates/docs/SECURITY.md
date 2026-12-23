# Security Principles & Threat Model

> Living threat model read by humans and AI agents before implementing changes or reviewing PRs.
> **Why this file exists:** Without an explicit threat model, agents assume the worst case everywhere and act overly conservatively. Clear priorities help protect what actually matters while keeping velocity high.

## 1. Assets We Must Protect
1. `[TBD: e.g., user authentication credentials / session tokens]`
2. `[TBD: e.g., customer data / PII / tenant isolation boundaries]`
3. `[TBD: e.g., production infrastructure keys & billing integrity]`

## 2. Trust Boundaries
- **Untrusted inputs:** `[TBD: public HTTP requests, browser clients, webhooks, uploaded files, third-party APIs]`
- **Semi-trusted:** `[TBD: authenticated user actions within their own tenant scope]`
- **Trusted:** `[TBD: internal services behind authenticated mTLS / VPC, CI with protected secrets]`

## 3. Threat Model Matrix

| Threat / Attack Surface | Attacker Profile | Priority | Required Mitigation | Verification |
| --- | --- | --- | --- | --- |
| Auth bypass / broken tenant isolation | Authenticated or unauthenticated external user | **P0** | Server-side authz check on every mutation & read; never trust client IDs | Integration & negative auth tests |
| Injection (SQL / command / XSS / SSRF) | External user submitting crafted input | **P0** | Parameterized queries, strict escaping, allowlists, egress guards | Security tests / fuzzing Routine |
| Secret exposure (logs, git, client bundle) | Repo reader / log viewer / browser client | **P0** | Env/secret manager only; never log tokens or bundle server secrets | Secret scan + bundle check |
| Supply-chain / dependency CVEs | Malicious package update | **P1** | Lockfiles, automated dependency audits | CI scan |
| DoS / resource exhaustion | Unauthenticated scraper or abusive client | **P1** | Rate limits, payload size caps, timeouts | Load / boundary tests |

## 4. Explicit Non-Goals & Acceptable Risks *(Prevents Over-Engineering)*
Document what is **deliberately out of scope** so agents do not add unnecessary complexity or block safe changes:
- `[TBD: e.g., Local CLI tools only read user-specified local files on the user's own machine—do not treat the local machine owner as a hostile remote attacker.]`
- `[TBD: e.g., Public documentation endpoints are intentionally unauthenticated and cacheable.]`
- `[TBD: e.g., Theoretical timing side-channels in non-crypto UI formatting code are acceptable risk.]`

## 5. Escalation Triggers
Pause and ask a human security reviewer before merging changes that:
- Modify authentication, authorization, cryptography, or billing logic.
- Introduce a new public unauthenticated endpoint, outbound network destination, or elevated IAM scope.
- Change data retention, deletion, or PII logging behavior.
