# Quality, CI and release gates

[Handbook](Saplings-Developer-Handbook) · [Troubleshooting](Troubleshooting-and-Runbook)

## 1. Test pyramid and evidence

```mermaid
flowchart TD
  A[Unit and contract tests] --> B[Integration: disposable PostgreSQL / Valkey]
  B --> C[Browser and generated application acceptance]
  C --> D[Package / security / infrastructure verification]
  D --> E[Authorized staging provider and recovery drills]
  E --> F[Reviewed release approval]
```

A green build is necessary but not sufficient for production readiness. A skipped, mocked or dry-run check is not live acceptance.

## 2. Repository verification

From the workspace root, use the pinned Node and pnpm versions:

```bash
pnpm install --frozen-lockfile
pnpm run build:all
pnpm run format:check
pnpm run lint
pnpm run typecheck
pnpm test
pnpm run test:coverage
pnpm run test:mcp
pnpm run docs:site:check
pnpm exec playwright install chromium
pnpm run verify:starter
```

For a generated application follow its own manifest and CI scripts. Build packages before tests that import `dist`. Avoid unrelated lockfile changes. For live integration, use dedicated disposable PostgreSQL and Valkey instances. Set test-only `TEST_ADMIN_DATABASE_URL` for `node scripts/setup-test-postgres.mjs` and `TEST_DATABASE_URL` plus `TEST_VALKEY_URL` for `pnpm run test:integration`. Never use a real customer or production database. Follow the [testing guide](https://github.com/snrakshith/saplings/blob/main/docs/sites/testing.mdx).

## 3. Application quality CLI

Create `sapling.config.mjs` in an application:

```js
export default {
  name: 'requests-app', environment: 'local',
  frontend: { baseUrl: 'http://127.0.0.1:5173', routes: ['/'], browsers: ['chromium'] },
  profiles: { pr: ['frontend:accessibility'] },
};
```

Start the authorized app and install required browsers/engines before actual execution:

```bash
npm exec -- sapling quality list
npm exec -- sapling quality doctor
npm exec -- sapling quality run --config sapling.config.mjs --profile pr --dry-run
npm exec -- sapling quality run --config sapling.config.mjs --profile pr
npm exec -- sapling scan --path ./src --format sarif
```

Review JSON, HTML, JUnit and SARIF outputs. Use bounded PR suites and slower scheduled profiles as appropriate. Preserve skipped/failure information rather than counting incomplete coverage as passing.

## 4. CI pipeline and gates

Check the actual workflow files on the target branch; CI policy and workflow names can change. The logical gate below describes required verification categories, not a guarantee about a particular run or branch protection configuration.

```mermaid
flowchart LR
  PR[Pull request] --> F[Format / lint / docs checks]
  PR --> T[Typecheck / build / tests]
  PR --> B[Browser and generated application checks]
  PR --> I[Infrastructure and Helm]
  PR --> S[Secret and security scans]
  F --> G{All required checks pass?}
  T --> G
  B --> G
  I --> G
  S --> G
  G -->|No| R[Fix and rerun]
  G -->|Yes| M[Eligible for review / merge]
```

Verify current [Actions](https://github.com/snrakshith/saplings/actions), [workflows](https://github.com/snrakshith/saplings/tree/main/.github/workflows) and [CI workflow policy](https://github.com/snrakshith/saplings/blob/main/docs/CI_WORKFLOW_POLICY.md). Check package tarballs, runtime imports, dependency audit, scanner findings and source-bound evidence. Do not disable mandatory gates or lower coverage to make a red pipeline green. Retain run ID, attempt, commit, environment and actual evidence artifacts.

## 5. Release acceptance matrix

| Gate | Required evidence |
|---|---|
| Functional | Positive, negative, tenant, role, concurrency and replay tests for enabled capabilities |
| Security | Runtime trust boundary review, secret/SAST/SCA/container/IaC checks, authorized DAST |
| Providers | Real authorized sandbox callbacks, timeout, replay and recovery |
| Reliability | Load and soak, worker fencing, graceful shutdown, DB contention |
| Recovery | Restored data, RPO/RTO evidence, key recovery and rollback drill |
| Deployment | Reviewed immutable image, migrations, readiness, alert routing |
| Governance | Exact release artifact, target, approval and independent review |

Run `pnpm run release:preflight` in the checkout and inspect actual missing prerequisites. It is not automatic production approval. Refer to [release blockers](https://github.com/snrakshith/saplings/blob/main/docs/technical-specifications/RELEASE_BLOCKERS.md) and [release validation](https://github.com/snrakshith/saplings/blob/main/docs/RELEASE_VALIDATION.md).
