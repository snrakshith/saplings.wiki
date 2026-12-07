# Getting started with Saplings

[Handbook](Saplings-Developer-Handbook) · [Architecture](Ecosystem-Architecture) · [Build an application](Build-a-SaaS-Application)

New to Saplings? The [new developer learning path](New-Developer-Learning-Path) explains the prerequisites, local sign-in and first feature in more detail. Keep the [glossary](Saplings-Concepts-and-Glossary) open as you read.

## 1. Choose your entry point

| Goal | Recommended path |
|---|---|
| Add a service to an existing Node application | Install the SDK or a focused package |
| Learn the integrated ecosystem | Run the canonical Starter checkout |
| Create a new full-stack internal tool or API product | Generate a category monorepo with CLI/MCP |
| Build a native mobile UI | `mobile-saas` bare React Native template |
| Manage a project or tenant | Developer Console |

```mermaid
flowchart TD
  A[Application idea] --> B{Existing application?}
  B -->|Yes| C[Adopt SDK / focused packages]
  B -->|No| D{Need a full-stack foundation?}
  D -->|Learn reference app| E[Run Starter]
  D -->|Generate app| F[CLI / MCP category]
  D -->|Native UI| G[Mobile template]
  C --> H[Implement domain feature]
  E --> H
  F --> H
  G --> H
  H --> I[Tests, security and staging]
```

## 2. Prerequisites

Install Git, Node.js 26.13.1 (match `.node-version` on your checkout), and pnpm 10.11.0. Docker Compose v2 and OpenSSL are needed for durable local Starter. Native builds need Android/iOS tools; iOS requires macOS/Xcode. Check registry access and avoid using stale globally installed CLI versions.

```bash
node --version
npm install --global pnpm@10.11.0
pnpm --version
git --version
```

## 3. SDK-only quickstart

In an independent directory:

```bash
mkdir saplings-demo
cd saplings-demo
npm init --yes
npm install @saplings/sdk
```

Save `quickstart.mts`:

```ts
import { createSapling, defineSaplingConfig, type ActorContext } from '@saplings/sdk';

const sdk = createSapling(defineSaplingConfig({
  app: { id: 'saplings-demo', environment: 'development' },
}));
const actor: ActorContext = {
  tenantId: 'demo-tenant',
  actorId: 'demo-user',
  permissions: ['projects:read', 'projects:write'],
};
const project = await sdk.projects.create(actor, { name: 'First project' });
console.log((await sdk.projects.get(actor, project.id))?.name);
console.log(await sdk.readiness());
```

```bash
node quickstart.mts
```

Expect `First project` and a readiness report. This trusted synthetic actor and in-memory store are suitable only for local learning. Production uses verified identity and durable state. If the package is unavailable at the expected version, use a reviewed local build/pack or released compatible versions rather than inventing a registry tag.

## 4. Run the integrated Starter

```bash
git clone https://github.com/snrakshith/saplings.git
cd saplings
pnpm install --frozen-lockfile
pnpm run build:all
pnpm run dev:starter
```

Open `http://localhost:5173/dashboard`; API runs at `http://127.0.0.1:3000`. Sign in through Identity using the temporary local credentials printed by the API. Save a workspace profile and inspect Activity. Local mode resets application state when the process restarts.

From a second repository-root terminal:

```bash
pnpm run build:console
pnpm run start:console
```

Open `http://127.0.0.1:4178`, unlock with the terminal token, and select Saplings Starter → Local workspace. See [Console and IDP](Console-and-IDP).

## 5. Run a durable local environment

From the repository root, after installing dependencies:

```bash
cd templates/starter
pnpm stack:prepare
pnpm stack:up
```

Open `https://localhost:8443`. Trust only the generated development certificate in your local environment. Read generated local accounts from `.starter/accounts.json`; never commit the file, keys or local credentials. Sign in, create a record and restart the API to confirm persistence; queue a report and verify worker processing. Stop with `pnpm stack:down` to preserve volumes. Optional `--providers --observability` overlays are local fixtures, not live provider approval.

## 6. Verify your baseline

From repository root:

```bash
pnpm run format:check
pnpm run lint
pnpm run typecheck
pnpm test
pnpm exec playwright install chromium
pnpm run verify:starter
```

Use [SETUP.md](https://github.com/snrakshith/saplings/blob/main/SETUP.md), [Starter README](https://github.com/snrakshith/saplings/blob/main/templates/starter/README.md), and [SDK README](https://github.com/snrakshith/saplings/blob/main/packages/sdk/README.md) for canonical command updates. Continue to the [application tutorial](Build-a-SaaS-Application).
