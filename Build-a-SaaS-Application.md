# Build a SaaS application: request and approval workspace

[Handbook](Saplings-Developer-Handbook) · [Getting started](Getting-Started-with-Saplings) · [CLI and MCP](CLI-and-MCP-Development)

This walkthrough uses an internal enterprise requests application as the running example. The category generator supplies a reference foundation; your team must implement the actual request fields, business rules, approval policies and production integration. The illustrative code below is not a complete deployable API.

## 1. Write the application contract

Define users (requester, independent reviewer, tenant administrator), a tenant boundary, request fields (title, description, status), lifecycle (`submitted`, `approved`, `rejected`, `withdrawn`), and allowed actions. A requester can see their own requests; reviewers can see permitted pending requests but cannot approve their own. An administrator configures policy but should not bypass separation of duties. Reject unknown fields and immutable IDs. Store the transition and audit evidence atomically.

```mermaid
stateDiagram-v2
  [*] --> submitted: Create
  submitted --> approved: Independent reviewer
  submitted --> rejected: Independent reviewer
  submitted --> withdrawn: Request owner
  approved --> [*]
  rejected --> [*]
  withdrawn --> [*]
```

## 2. Generate and inspect the foundation

```bash
npm exec --package=@saplings/cli -- sapling templates list
npm exec --package=@saplings/cli -- sapling create --template internal-enterprise-tools --path ./requests-app --name requests-app --confirm
cd requests-app
pnpm install
pnpm test
pnpm build
pnpm dev
```

Use a CLI release that supports the listed commands, or a built repository CLI (`node /absolute/path/to/saplings/packages/cli/dist/index.js ...`). Destination must be new. Default mature web category uses the authenticated Starter foundation; `--foundation local` selects the lightweight variant. Review generated README, manifest, lockfile and available scripts before executing. For local foundation, set distinct random `DEMO_OWNER_TOKEN` and `DEMO_VIEWER_TOKEN` of at least 32 characters as described in the generated README. The mature foundation uses its own documented sign-in flow. Confirm ports and prerequisites in the generated output.

## 3. Understand the generated boundaries

The canonical Starter uses `backend/src/config`, `http`, `features`, `services`, `deployment`; `frontend/src/app`, `features`, `lib`, and `core`. Category monorepos may place generated API/web code under `apps/`; inspect generated files instead of assuming the checkout layout is identical. Locate the category route definition, frontend feature and test before changing them. Keep reusable Saplings packages outside application domain logic.

```mermaid
flowchart LR
  Page[Request list / form] --> Client[Typed API client]
  Client --> Route[Request routes]
  Route --> Policy[Verified actor, validation and review rules]
  Policy --> Domain[Request service]
  Domain --> Store[(Tenant records + audit)]
  Domain --> Outbox[Optional outbox]
  Outbox --> Worker[Notification worker]
```

## 4. Implement a vertical slice

1. Choose the application collection and define its schema. Use `@saplings/validations` or your chosen schema validator, and keep server validation authoritative.
2. Reuse the Starter's category route implementation as a reference (`templates/starter/backend/src/features/category.ts`). It already demonstrates verified browser session, owner scoping, idempotent creation and review transitions. Adapt the definition to requests, preserve its permission checks, and register the route using the application's router.
3. Derive `ActorContext` from authenticated session, not submitted JSON. Scope the request service to that tenant. Use `sdk.authorize` and enforce owner/reviewer rules inside the write transaction.
4. Persist the request with a stable idempotency key, audit the operation, return only approved public fields. On transition, compare current state/revision and reject stale or duplicate decisions according to the idempotency contract.
5. Add a React list, create form and review screen using existing routing and UI components. Keep loading, empty, error and unauthorized states distinct. Do not hide a button as the sole authorization mechanism.

Example SDK service slice (uses the existing `projects` resource for a small learning exercise; the real request collection belongs in your application):

```ts
import type { ActorContext, SaplingSDK } from '@saplings/sdk';

export async function createProject(
  sdk: SaplingSDK, actor: ActorContext, input: unknown, key: string,
) {
  if (!input || typeof input !== 'object' || Array.isArray(input) ||
      !('name' in input) || typeof input.name !== 'string' ||
      Object.keys(input).length !== 1 || !input.name.trim() ||
      input.name.trim().length > 100) throw new Error('Invalid name');
  if (!/^[A-Za-z0-9_-]{8,128}$/.test(key)) throw new Error('Invalid idempotency key');
  await sdk.authorize(actor, 'projects:write');
  const row = await sdk.projects.create(actor, { name: input.name.trim() }, key);
  return { id: row.id, name: row.name };
}
```

When a caller retries the same create request after a timeout, reuse its original key. The SDK checks access again before replaying a stored result. A fresh key identifies a new operation. The third argument to `projects.create` is optional at the reviewed revision. Check the types in your installed SDK when using another release. [ResourceService implementation](https://github.com/snrakshith/saplings/blob/ac354320aa43616e140c06a94638576779c76ee7/packages/sdk/src/tenancy/resources.ts)

## 5. Connect the frontend

A typed client endpoint validates returned JSON before displaying it. For example, if your API implements `GET /api/projects/:id`:

```ts
import { createClient, type Endpoint } from '@saplings/client';
type Project = { id: string };
const endpoint: Endpoint<string, Project> = {
  method: 'GET',
  path: (id) => `/api/projects/${encodeURIComponent(id)}`,
  parse(value) {
    if (!value || typeof value !== 'object' || !('id' in value) ||
        typeof value.id !== 'string') throw new Error('Invalid response');
    return { id: value.id };
  },
};
const client = createClient({ baseUrl: location.origin });
// Call only from a browser with an authorized session and a real project ID.
// const project = await client.request(endpoint, projectId);
```

Use `@saplings/react` hooks for presentation permissions/flags and `@saplings/murphi-ui` for web components. Configure secure cookies, CSRF and response validation; do not store a long-lived operator token in localStorage. Use `@saplings/murph-appui` for native UI, not web-only components.

## 6. Add optional SaaS services deliberately

- Remote Config: define public vs signed-in schemas, submit a draft, approve the exact revision with an independent reviewer, revalidate reads and clear signed-in data on logout.
- Miner: collect consented events and report aggregate results; avoid raw sensitive payloads. Use stable event names and validate conversions against exposure.
- Billing and entitlements: enforce limits on the server; connect verified provider callbacks using a sandbox first.
- Notifications: use registered handlers and an outbox for reliable delivery; handle retries, consent and duplicate provider receipts.
- Storage: scope object access by tenant and actor, validate upload size/type, use short-lived signed URLs and reconcile deletion.

See [Security and providers](Security-Tenancy-and-Providers) and the [Starter integration reference](https://github.com/snrakshith/saplings/blob/main/templates/starter/README.md).

## 7. Test the feature

| Scenario | Expected |
|---|---|
| Requester creates a valid request | Persisted, audited, safe response |
| Same idempotency key and same input | Same logical result |
| Same key but changed input | Conflict; no second record |
| Invalid field / unknown status | Rejected without mutation |
| Another tenant or unauthorized user | No record disclosure |
| Requester approves own request | Denied |
| Competing reviews | One valid transition; stale decision rejected |
| Frozen tenant | Access denied according to runtime policy |
| Worker timeout | Retry or uncertain state; no duplicate effect |

Run `pnpm test` and `pnpm build` in the generated application. Add integration tests against disposable PostgreSQL/Valkey and browser flows for requester/reviewer. Test the actual deployment, not just local mock behavior.

## 8. Prepare release

Register the application/team, review the exact generated artifact, configure real identity and durable providers, run CI and deploy only through authorized staging workflows. See [Console and IDP](Console-and-IDP), [Deployment](Deployment-and-Operations) and [Quality](Quality-and-Release-Gates).
