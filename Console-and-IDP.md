# Console and internal developer platform

[Handbook](Saplings-Developer-Handbook) · [Architecture](Ecosystem-Architecture) · [Deployment](Deployment-and-Operations)

The Console is a control plane for project, tenant, configuration, catalog, evidence and operator workflows. Draft records, previewed artifacts and local mock providers are not live deployment proof. The application remains the authority for its runtime data and user access.

## 1. Start and connect

From the repository root, after installing dependencies:

```bash
pnpm run build:all
pnpm run dev:starter
```

In another terminal run `pnpm run start:console`. Open `http://127.0.0.1:4178`, unlock with the terminal token and choose Saplings Starter → Local workspace. Defaults: port 4178, local SQLite, random token on startup. `SAPLINGS_CONSOLE_PORT`, `SAPLINGS_CONSOLE_DB` and `SAPLINGS_CONSOLE_TOKEN` are host settings. Protect the token and database. Do not publish the loopback setup directly to the internet.

## 2. Onboard a new application

1. Create a project with a stable key and meaningful display name. Register the owning developer team before creating software releases.
2. Add a tenant onboarding draft. Supply the authorized issuer base or import existing Kingsman realm and Harbor gateway documents.
3. Set the OIDC client, exact redirect URIs and S256 PKCE; configure the actual identity provider independently.
4. Define Harbor upstream and route/method allowlists. Review trusted origins, TLS and ingress policy.
5. Complete the SDK onboarding checklist and save each revision. Resolve revision conflicts by reloading and comparing current state, not overwriting blindly.
6. Export reviewed `realm.json`, `gateway.json` and SDK settings. Inject deployment-specific dependencies and secret references on the host.
7. Connect an explicitly allowlisted application service target, verify identity and run staging checks. Do not assume a draft automatically provisions a runtime tenant.

```mermaid
flowchart LR
  A[Create project and owning team] --> B[Tenant draft]
  B --> C[Kingsman and Harbor settings]
  C --> D[SDK service drafts]
  D --> E[Review and export]
  E --> F[Application integration]
  F --> G[Staging verification]
  G --> H[Authorized runtime operations]
```

## 3. SDK onboarding areas

| Area | Configure and verify |
|---|---|
| Feature flags | Subject, rollout, stable assignment |
| Product analytics | Consent, event schema, aggregate queries |
| Notifications and webhooks | Channel, verified endpoint, signing reference, retry |
| Payments | Sandbox merchant, callback validation, order mapping |
| Billing and subscriptions | Plan, quota, entitlement policy |
| File storage and media | Tenant-scoped object access and limits |
| Project/workspace | Stable IDs and membership boundaries |
| Workflows/background jobs | Registered handler, retry, timeout, replay |
| Audit/activity | Scoped access, retention, redaction |
| Governance/data | Collection allowlist, retention, legal holds |
| Provider operations | Approved target, revision, idempotency and evidence |

## 4. Use configuration and product services

Remote Config and Miner use the selected application's API. For other apps set `SAPLINGS_SERVICE_TARGETS` to a trusted JSON array with origin, projectId and tenantId; use HTTPS or loopback HTTP. A Console token does not substitute for a verified application operator token.

In local Starter, open Remote Config, connect using the Starter author token, select `welcome`, edit JSON to `{"message":"Welcome to your project"}`, save and submit. Switch to a reviewer, approve the exact revision; open `/services` in the Starter to confirm read behavior. A rollback creates a new draft. In Miner, try the `starter-banner` flag and `onboarding` experiment; allow analytics explicitly, record an event, then inspect aggregate results. These workflows are local demonstrations.

```mermaid
sequenceDiagram
  participant E as Editor
  participant C as Console
  participant A as Application API
  participant R as Reviewer
  E->>C: Save / submit draft
  C->>A: Scoped operator action
  A-->>C: Revision and review state
  R->>C: Approve exact revision
  C->>A: Verify reviewer and revision
  A-->>C: Published state
  Note over A: Runtime owns data and enforcement
```

## 5. Govern templates, releases and operations

Discover the template, review immutable source and evidence, obtain required approval, download the exact artifact, and associate a release with a registered owning team. Record the source digest and version; do not equate preview with published release. Deployment changes require explicit authorized environment/namespace targets, approvals and observed runtime evidence. CI evidence should bind repository, run ID, commit SHA and attempt; artifact metadata alone does not verify contents.

For separate operator/customer experiences, enforce distinct credentials, tenant scope and least privilege. Customer UI must never receive control-plane tokens. See [Console README](https://github.com/snrakshith/saplings/blob/main/console/README.md), [structure](https://github.com/snrakshith/saplings/blob/main/console/STRUCTURE.md), [control plane](https://github.com/snrakshith/saplings/blob/main/docs/CONSOLE_CONTROL_PLANE.md) and [engineering checklist](https://github.com/snrakshith/saplings/blob/main/docs/CONSOLE_IDP_ENGINEERING_CHECKLIST.md). Check source and acceptance evidence for any operation before enabling live use.
