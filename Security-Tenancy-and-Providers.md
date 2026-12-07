# Security, tenancy and provider integrations

[Handbook](Saplings-Developer-Handbook) · [Architecture](Ecosystem-Architecture)

## 1. Configure trusted identity and authorization

Use Kingsman or a verified external OIDC identity integration. The app validates issuer, audience, signature, expiry and session state, then maps identity to a server-owned tenant membership. Tenant selection is a server decision; never accept a request header as proof. Public OIDC clients use authorization code + S256 PKCE; configure exact redirects and trusted TLS. Use stable signing keys, persistent identity storage and appropriate password hashing. Verify revocation, role changes and frozen tenant behavior.

```mermaid
flowchart TD
  A[Incoming request] --> B[Harbor / Defender preflight]
  B --> C[Bounded parsing]
  C --> D{Credential and tenant valid?}
  D -->|No| X[Reject]
  D -->|Yes| E[Server-derived ActorContext]
  E --> F{Resource permission and policy?}
  F -->|No| X
  F -->|Yes| G[Domain validation and operation]
  G --> H[(Tenant-scoped transaction)]
  H --> I[Redacted audit and response]
```

The SDK documents `sdk.defender.preflight()` before parsing and `sdk.middleware()` after parsing. Webhook signatures need raw bytes. Set `providers.authentication` or `hooks.resolveRequestContext` to your verified host integration. Translate `req.sapling.userId` into `ActorContext.actorId` as documented. Apply `sdk.authorize` for application actions; never expose raw SDK capabilities or the store as arbitrary HTTP endpoints. Configure and test actual service authorization rather than depending on defaults.

## 2. Configure durable storage and tenant boundaries

Use `DrizzleStore` with PostgreSQL, apply migrations using a dedicated role, and run application queries under a restricted non-owner role. Verify RLS and tenant isolation with two real tenant identities and actual database roles. Use transactions for tenant state changes, idempotency, audit and outbox. Separate tenant data from public configuration. For multi-replica rate limits use a shared Valkey-compatible state adapter, and configure shared broker needs for realtime separately.

```mermaid
flowchart LR
  A[Tenant A verified actor] --> API[Application and SDK]
  B[Tenant B verified actor] --> API
  API --> DB[(PostgreSQL with tenant isolation)]
  DB --> TA[Tenant A records]
  DB --> TB[Tenant B records]
  API --> V[(Shared rate state)]
  M[Dedicated migration principal] -->|Schema only, separately authorized| DB
```

Tenant offboarding requires explicit authorized lifecycle and independent approval, retention/legal-hold checks, job fencing, external cleanup and verifiable evidence. Do not bypass frozen tenant controls to inspect business data. Use separately authorized operational access for recovery and evidence.

## 3. Integrate providers in stages

| Capability | Reference implementation | Acceptance checks |
|---|---|---|
| Durable records | DrizzleStore | RLS, rollback, pool isolation, restore |
| Rate limits | ValkeyRateState | Shared caps, TTL, denial, outage behavior |
| Object storage | S3StorageAdapter / S3PresignAdapter | Tenant prefix, ownership, size limits, signed URL expiry, deletion |
| Email/SMS | AWS notification adapters | Sandbox delivery, consent, deduplication, receipt |
| Payments | Cashfree/Razorpay/Stripe references | Server order mapping, verified callback, replay, reconciliation |
| Identity | Kingsman / OIDC adapters | Issuer/audience, expiry, key rotation, revocation |
| Telemetry | OTLP adapter and observability | Redaction, bounded cardinality, actual alert routing |
| Infrastructure | Host-bound Kubernetes/GitHub adapters | Fixed target, least privilege, dry-run, rollout and recovery |

Install only needed packages and consult the exact exports and typed configuration. Use sandbox accounts first, then independently authorize live access. Use environment-specific secret references, never embed credentials in generated plans, browser bundles or Wiki. See [adapters](https://github.com/snrakshith/saplings/blob/main/packages/adapters/README.md) and [provider guide](https://github.com/snrakshith/saplings/blob/main/docs/sites/sdk/providers.mdx).

## 4. Payment and webhook flow

```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  participant P as Provider
  participant D as Store
  U->>A: Create order with idempotency key
  A->>D: Persist trusted order / tenant mapping
  A->>P: Request sandbox checkout
  P-->>U: Provider checkout
  P->>A: Signed callback with original body
  A->>A: Verify signature and mapping
  A->>D: Atomic deduplication and state update
  A-->>P: Acknowledge accepted receipt
```

Never trust browser-reported payment success. Validate amount, currency, tenant and order against server records, and reconcile ambiguous provider outcomes before retrying. Keep card data with hosted provider collection. Record safe receipts; do not log secrets or raw sensitive payloads.

## 5. Security checklist

- Test anonymous, unauthorized, cross-tenant, revoked, frozen and malformed requests.
- Apply rate limits, origin and CSRF policy, size limits, verified proxy IP handling and TLS.
- Verify least-privilege DB/cloud roles, secret rotation, logging redaction and incident response.
- Require review for external side effects and deployment operations; use bounded, scoped providers.
- Run secret scan, SAST, dependency/container/IaC checks and authorized DAST. A scan report is evidence, not a guarantee.

See [runtime security](https://github.com/snrakshith/saplings/blob/main/docs/technical-specifications/RUNTIME_SECURITY.md) and [configuration guide](https://github.com/snrakshith/saplings/blob/main/docs/sites/sdk/configuration.mdx).
