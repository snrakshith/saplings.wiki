# Saplings concepts and glossary

[Learning path](New-Developer-Learning-Path) · [Architecture](Ecosystem-Architecture) · [Trace a feature](Trace-the-Workspace-Profile)

Use this page as a reference while exploring. The [repository README](https://github.com/snrakshith/saplings/blob/main/README.md) and package READMEs describe the current interfaces.

## A request in plain language

Imagine a user saves a profile in the Starter. The browser collects a display name and interests and sends an HTTP request to the application API. The API resolves the signed-in identity, checks access, validates the submitted fields, and writes a profile under the verified tenant and user. It records an audit event alongside the write and returns a response. The browser displays the result. Follow the actual files in [Trace the workspace profile](Trace-the-Workspace-Profile).

Each boundary matters: browser input can be changed by the user, a session identifies a caller, and a storage lookup needs a tenant as well as a record identifier. A browser form is convenient validation, but does not protect an API from direct requests.

## The ecosystem

| Term | Meaning | Where to look |
| --- | --- | --- |
| Repository / monorepo | One Git checkout containing many related packages and applications, managed as a pnpm workspace. | [Repository map](Ecosystem-Architecture#5-repository-and-architecture-ownership) |
| Package | A reusable module, often published under `@saplings/`. You can adopt packages individually; a package name alone does not guarantee a feature is ready for your deployment. | [Package directory](https://github.com/snrakshith/saplings#package-directory) |
| SDK | Server-side `@saplings/sdk`, which exposes tenant-aware operations and configurable services. The calling application provides trusted context and policies. | [SDK README](https://github.com/snrakshith/saplings/blob/main/packages/sdk/README.md) |
| Starter | The runnable React/Express integration reference in `templates/starter/`. Local mode uses temporary identities and in-memory state; the durable stack adds PostgreSQL and Kingsman. | [Starter README](https://github.com/snrakshith/saplings/blob/main/templates/starter/README.md) |
| Template / scaffold | Source and configuration used to generate a starting application. Generated code is a starting point to inspect and maintain, not a finished product. | [Build an application](Build-a-SaaS-Application) |
| CLI | Command-line tools for discovery, generation and quality workflows. | [CLI and MCP](CLI-and-MCP-Development) |
| MCP | Model Context Protocol integration that exposes tools to a compatible client; the CLI's MCP server communicates over standard input/output. | [CLI and MCP](CLI-and-MCP-Development) |
| Developer Console | A separate local interface for project discovery, configuration drafts and operations. Its unlock credential and application operator credential serve different purposes. | [Console and IDP](Console-and-IDP) |
| Harbor | Ingress/gateway building block for routing and policy. The conceptual architecture does not require every application to deploy the same topology. | [Harbor README](https://github.com/snrakshith/saplings/blob/main/packages/harbor/README.md) |
| Kingsman | Identity building block for users, sessions and OAuth/OIDC flows. Local Starter tokens are a development convenience; the durable profile exercises Kingsman sign-in. | [Kingsman README](https://github.com/snrakshith/saplings/blob/main/packages/kingsman/README.md) |

## Identity and data

| Term | Practical meaning |
| --- | --- |
| Tenant | A customer/workspace boundary for data and policy. A record ID on its own is not a tenant authorization decision. |
| Actor / `ActorContext` | Server-trusted identity and tenant context passed to SDK operations. Derive it from verified credentials and server policy; never trust permissions submitted by a browser. |
| Authentication | Verifying who is making a request, for example by validating a session. |
| Authorization | Deciding whether that verified actor can perform a specific action on a particular resource. Authentication alone does not grant access. |
| Session | Server-recognized signed-in state. Its lifetime, cookies and revocation depend on the configured identity integration. |
| Store / adapter | The store interface persists data; an adapter connects an interface to a concrete implementation. In-memory local data disappears on restart; durable storage requires configuration and migrations. |
| Transaction | A group of database operations that succeed or fail together when the selected store supports the required transaction. The profile write and audit record share one in the Starter. |
| Audit event | A record of a meaningful operation. It is not a replacement for authorization, monitoring or a backup. |
| Provider | An integration with a system such as object storage or email. Local fixtures simulate behavior; credentials, limits, callbacks and failure handling still need verification in the real environment. |
| Idempotency | A way to recognize a repeated request and avoid repeating an effect. Support and semantics depend on the specific operation; do not assume all SDK methods accept an idempotency key. |
| Worker / outbox | A worker processes background work; an outbox can record delivery intent with a business transaction. Retries and external effects need explicit handling. |

## Where should a change go?

- **A business rule** belongs in your application's backend domain/service layer, with tests for allowed and denied actions.
- **A form or page** belongs in the frontend; keep authoritative validation and access checks on the server.
- **A reusable library change** belongs in the relevant `packages/` workspace, with its package tests and documentation.
- **Environment settings and credentials** belong in the host application's configuration and secret management, not committed source.
- **A generated application** has its own layout and README. Inspect those files rather than assuming it matches `templates/starter/`.

A useful diagnostic question is “Which process made this decision?” Follow the network request to the API, then the validated identity and tenant into the store. [Security, tenancy and providers](Security-Tenancy-and-Providers) explains the production boundaries in more detail.
