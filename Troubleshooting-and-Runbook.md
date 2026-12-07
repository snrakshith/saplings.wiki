# Troubleshooting and runbook

[Handbook](Saplings-Developer-Handbook) · [Quality](Quality-and-Release-Gates)

## 1. Local development

| Symptom | Diagnose | Resolve |
|---|---|---|
| Engine or lockfile error | Compare `.node-version`, manifest and pnpm version | Install pinned tooling; preserve lockfile |
| Missing `dist` / package import | Check build order and package exports | Build relevant workspace packages or `build:all` |
| Console not discovering Starter | Check API process, loopback port, service target | Correct `SAPLINGS_STARTER_PORT` or trusted target |
| Unauthorized service operation | Distinguish Console token from app operator identity | Verify app tenant and role; do not bypass authorization |
| TLS error | Check origin and development certificate | Trust only local cert; never globally disable TLS validation |
| DB/Valkey unavailable | Check container status, port, role and configuration | Restore intended service; fail closed for security-critical controls |
| Browser missing | Check installed Playwright binary | `pnpm exec playwright install chromium` |
| Doc mirror stale | Compare source and generated docs | `pnpm run docs:site:sync` then `pnpm run docs:site:check` |

## 2. Investigate a failed CI run

```mermaid
flowchart TD
  A[Identify failing commit and run attempt] --> B[Inspect first failed step and exact logs]
  B --> C{Failure category}
  C --> D[Source regression]
  C --> E[Test fixture / contract mismatch]
  C --> F[Environment or dependency]
  D --> G[Fix behavior and add regression test]
  E --> H[Update fixture; retain assertions]
  F --> I[Restore reproducible prerequisites]
  G --> J[Run focused check and full gate]
  H --> J
  I --> J
  J --> K{All required checks green?}
  K -->|No| B
  K -->|Yes| L[Review exact commit and evidence]
```

Record the failed job name and full step; a failing aggregate job is usually a consequence rather than the root cause. Reproduce the exact command and compare its contract to current code. For example, a frozen tenant returning `TENANT_FROZEN` may be correct even when an outdated fixture expects a successful read. Verify the intended policy before modifying the test, preserve actual data integrity assertions and cross-tenant negatives. A change that cancels an older run does not prove the new commit passes. Inspect all later pipeline stages once an early blocker is removed.

## 3. Production incident first response

1. Identify affected service, tenant scope, environment, time window and change/digest. Record correlation IDs without secrets.
2. Contain impact: pause an affected deployment or worker through authorized procedures; protect evidence. Avoid mass deletion or blind retry of payments, webhooks and jobs.
3. Investigate health, logs, traces, DB and provider receipts. Distinguish rejected, pending and ambiguous outcomes.
4. Recover using approved rollback or reconciliation. Restore backups only into an authorized target and verify integrity before changing traffic.
5. Validate tenant isolation, readiness, data consistency and alert recovery. Document cause, evidence, preventive actions and owner.

## 4. Escalation and maintenance

Maintain application-specific contacts, severity definitions, SLOs and escalation policy. The repository does not substitute for an operator runbook covering your own credentials, cloud accounts, legal obligations and recovery objectives. Reference [SETUP](https://github.com/snrakshith/saplings/blob/main/SETUP.md), [release validation](https://github.com/snrakshith/saplings/blob/main/docs/RELEASE_VALIDATION.md) and [security design](https://github.com/snrakshith/saplings/blob/main/docs/SECURITY_DESIGN.md). Update this handbook when commands or public APIs change.
