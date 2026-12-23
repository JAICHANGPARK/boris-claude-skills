---
name: verify
description: End-to-end backend/service verification by spinning up Docker Compose containers, checking health endpoints, running real integration calls, and tearing down cleanly.
---

# Docker Service E2E Verification (`verify`)

Adapt placeholders (`<...>`) to your service's compose file, ports, migrations, and endpoints. Save to `.claude/skills/verify/SKILL.md` (or nested `services/api/.claude/skills/verify/SKILL.md`).

## 1. Boot Stack Cleanly
1. Ensure Docker daemon is available.
2. Start the isolated stack and wait for health checks:
   ```bash
   docker compose -f <docker-compose.yml> up -d --build --wait
   ```
3. Run database migrations / seed fixtures if not automated on startup:
   ```bash
   <docker compose exec api npm run migrate && docker compose exec api npm run seed>
   ```

## 2. Exercise Real Endpoints & State
1. Verify health/readiness endpoint:
   ```bash
   curl -fsS http://localhost:<8080>/health
   ```
2. Run integration/E2E assertions covering the changed behavior:
   - Happy path create/read/update/delete against real DB/cache/queue.
   - Negative cases: invalid input (400), unauthorized access (401/403), missing resource (404).
   - Inspect container logs for unexpected stack traces or error spikes:
     ```bash
     docker compose -f <docker-compose.yml> logs --tail=100
     ```

## 3. Teardown Cleanly
```bash
docker compose -f <docker-compose.yml> down -v --remove-orphans
```

## 4. Report Evidence
- Report containers started, healthcheck status, exact endpoint/test assertions executed, log scan result, and confirmation that temporary containers/volumes were torn down.
