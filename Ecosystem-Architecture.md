# Ecosystem architecture

[Handbook](Saplings-Developer-Handbook) · [Getting started](Getting-Started-with-Saplings)

## 1. System context

The arrows represent conceptual responsibilities and integration boundaries, not a mandatory network topology. Harbor and Kingsman can be embedded independently; the Starter demonstrates integrated use. Console, CLI and MCP are control-plane tools; application runtime and provider credentials remain under the application's control.

```mermaid
flowchart TB
  Dev[Developer or operator] --> CLI[CLI / MCP]
  Dev --> Console[Developer Console]
  CLI --> Catalog[Catalog and canonical templates]
  Console --> Catalog
  Catalog --> App[Application source and configuration]
  User[Browser or mobile] --> Edge[Harbor ingress or host gateway]
  Edge --> API[Application HTTP API]
  API --> IAM[Kingsman / verified identity]
  API --> SDK[Saplings SDK and domain packages]
  SDK --> DB[(Tenant-scoped store)]
  SDK --> Worker[Durable jobs and workers]
  SDK --> Adapters[Provider adapters]
  Worker --> Adapters
  Adapters --> External[Payments, object storage, email, external APIs]
  API --> Obs[Telemetry and audit]
  Console -->|Allowlisted scoped API| API
  App -->|Reviewed build and deployment| API
```

## 2. Package ownership map

All packages use the `@saplings/` scope. The following groups cover the 57 package directories observed in `main`; this is an ownership map, not a claim that every operation is production qualified.

| Layer | Packages | Responsibility |
|---|---|---|
| Platform runtime | sdk, harbor, kingsman, middleware, security, adapters, authorization, tenancy, entitlements | Trusted server context, ingress, identity, policies, persistence contracts and providers |
| SaaS domains | billing, notifications, storage, workflows, webhooks, governance, metering, support, reporting, data-exchange | Reusable domain contracts and operations; host supplies policies and integrations |
| Product services | remote-config, miner, growth, realtime, observability, collaboration, ai, plugins | Configuration, analytics, experiments, events, monitoring and optional extensibility |
| Client application | client, react, hooks, state, forms, validations, utils, i18n, search, documents, offline, branding | Typed clients, shared logic and application behavior |
| UI | ui-core, murphi-ui, murph-appui, icons-core, icons-web, icons-native, charts, data-grid | Web/native components and design foundations |
| Engineering | cli, mcp, catalog, infra, testing, backend-quality, frontend-quality, quality-core, quality-contracts, quality-node-diagnostics, quality-browser-runtime, types | Discovery, generation, infra planning, verification and contracts |

Consult the [package directory](https://github.com/snrakshith/saplings/tree/main/packages) for exports, README and requirements. Do not infer feature availability from the package name alone.

```mermaid
flowchart TD
  Web[React / React Native UI] --> Client[client, react, hooks, state]
  Web --> UI[murphi-ui / murph-appui / ui-core]
  Client --> HTTP[Application API contract]
  HTTP --> Platform[Harbor, Kingsman, middleware, Defender]
  Platform --> SDK[SDK orchestration]
  SDK --> Domains[Billing, storage, workflows, governance, other domains]
  SDK --> Product[Remote Config, Miner, growth, realtime]
  Domains --> Ports[Store and provider interfaces]
  Product --> Ports
  Ports --> Providers[Drizzle, AWS, payment and other adapters]
```

## 3. Request path and trust boundaries

```mermaid
sequenceDiagram
  participant U as Browser
  participant H as Gateway / host
  participant A as Application API
  participant K as Verified identity
  participant S as SDK
  participant D as Tenant store
  U->>H: Request with session / token
  H->>A: Allowed route and bounded request
  A->>K: Validate credential and derive actor
  K-->>A: Trusted identity and tenant
  A->>A: Validate input and authorize resource
  A->>S: Typed operation with ActorContext
  S->>D: Tenant-scoped transaction
  D-->>S: Result / audit / outbox
  S-->>A: Safe result or typed error
  A-->>U: Validated response
```

- Public input, cookies, request headers and URLs are untrusted. Never accept client-supplied permissions or a tenant override.
- Verify issuer, audience, expiry and session status; authorize the specific operation and resource. Browser UI permissions are presentation only.
- Use bounded parsing, trusted proxies, explicit origin/CSRF policy and shared rate limiting. Signed callbacks require original request bytes.
- Runtime database role should be non-owner with tenant isolation and transactions. Separate migrations and backups from application credentials.
- Console credentials unlock the control plane, not unrestricted application operations. Use separate application operator identity for service calls.

## 4. Durable jobs and failure boundaries

```mermaid
sequenceDiagram
  participant A as API
  participant D as Transactional store
  participant W as Worker
  participant P as External provider
  A->>D: Commit business change and outbox intent
  W->>D: Claim eligible work with lease
  W->>P: Bounded request with idempotency key
  alt Confirmed result
    P-->>W: Receipt
    W->>D: Persist result and audit
  else Timeout or ambiguous result
    W->>D: Record retry or uncertain state
    W->>P: Reconcile where supported
  end
```

This is a target integration pattern for transactional operations, not a guarantee that every provider implements exactly-once delivery. Workers must be idempotent, bounded and tenant-aware. Explicitly handle crash-after-effect and stale lease cases.

## 5. Repository and architecture ownership

| Path | Ownership |
|---|---|
| `packages/` | Reusable libraries, types and provider contracts |
| `templates/starter/` | Integrated React/Express application and durable deployment example |
| `templates/` | Starter, shared runtime and three category profiles |
| `console/` | Control plane, server APIs, operator and customer UI, tooling |
| `packages/infra/` | OpenTofu, Helm, workload and infrastructure lifecycle contracts |
| `docs/sites/` | Published documentation source |
| `tests/`, `scripts/`, `.github/workflows/` | Verification and delivery automation |

Read [HLD](https://github.com/snrakshith/saplings/blob/main/docs/HLD.md), [LLD](https://github.com/snrakshith/saplings/blob/main/docs/LLD.md), [security design](https://github.com/snrakshith/saplings/blob/main/docs/SECURITY_DESIGN.md) and [Console structure](https://github.com/snrakshith/saplings/blob/main/console/STRUCTURE.md) for detailed contracts and ownership.
