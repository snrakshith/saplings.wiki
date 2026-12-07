# CLI and MCP development

[Handbook](Saplings-Developer-Handbook) · [Application tutorial](Build-a-SaaS-Application)

## 1. CLI install and discovery

```bash
npm install --save-dev @saplings/cli
npm exec -- sapling --help
npm exec -- sapling catalog
npm exec -- sapling doctor
npm exec -- sapling templates list
npm exec -- sapling quality list
```

From a built Saplings checkout use `node packages/cli/dist/index.js` with the same arguments. Discovery is read-only. `sapling create --path ./my-service --name my-service` creates a minimal Node service, not the mature SaaS foundation.

## 2. Choose a template

| Template | Intended use | Boundary |
|---|---|---|
| `internal-enterprise-tools` | Requests and approvals | Mature web foundation by default; app-specific approval rules required |
| `api-as-a-service` | Metered API product and machine credentials | Mature runtime by default; qualify real keys, quotas and webhooks |
| `mobile-saas` | Bare React Native UI and local workspace | Local-first, not production authentication or billing |

```bash
sapling create --template api-as-a-service --path ./metered-api --name metered-api --confirm
cd metered-api
pnpm install
pnpm test
pnpm build
```

Use `--foundation local` only when deliberately choosing the lightweight reference where supported. Read the generated README and verify the actual scripts. The mobile template uses `pnpm quickstart --install-only`, `pnpm --filter './apps/mobile' dev`, then `pnpm --filter './apps/mobile' android` or `ios` with native prerequisites. Its 27-screen local workspace is not a real authenticated backend.

## 3. Configure MCP

Build the repository first with `pnpm run build` or install the compatible CLI release. Example stdio client configuration:

```json
{
  "mcpServers": {
    "saplings": {
      "command": "node",
      "args": ["/absolute/path/to/saplings/packages/cli/dist/index.js", "mcp"]
    }
  }
}
```

Use the host's actual configuration schema (VS Code uses `servers`). Stdout is JSON-RPC; logs belong on stderr. Start with `list_scaffolds`, `create_application` (`react`, `node`, or `project-management`), or `create_category_application` for a category profile. Inspect tool schema and exact package versions. Optional reference bundles (`observability`, `quality`, `platform`, `aws`, `kubernetes`, `helm`) are previews, not provisioned infrastructure.

Example tool request arguments after discovering the schema: `{"name":"requests-app","profile":"project-management"}` for `create_application`. For category generation use the discovered category tool and its schema rather than assuming interchangeable arguments.

```mermaid
sequenceDiagram
  participant D as Developer
  participant M as MCP server
  participant C as Catalog / generator
  participant L as Local CLI
  D->>M: Discover supported profiles
  M->>C: Read bounded source-backed catalog
  C-->>M: Profiles and versions
  D->>M: Request scaffold preview
  M-->>D: Plan JSON, files, commands
  D->>D: Review contents and versions
  D->>L: Explicit apply with confirmation
  L-->>D: New directory; no commands executed
  D->>D: Install, test, build and review
```

Save the returned plan JSON (not a conversational summary) as `plan.json`. Inspect every file and proposed command before running:

```bash
sapling mcp apply plan.json ./new-app --confirm
```

The CLI rejects existing destinations and unsafe paths, and does not execute proposed commands. Use a trusted existing parent and inspect partial output if a filesystem write fails.

## 4. Security and quality

Default MCP grants no arbitrary file reads, writes, execution or deployment. Opt-in scanning uses a single trusted checkout: `sapling mcp --scan-root /absolute/path/to/project` (stdio). HTTP mode `sapling mcp --http` is loopback-only, bearer authenticated with a random 32-character or longer `SAPLINGS_MCP_TOKEN`, default port 8765. Never expose it publicly without a separately reviewed gateway and authorization adapter.

```bash
sapling init --path sapling.config.mjs
sapling scan --path ./src --format sarif
sapling quality doctor
sapling quality run --config sapling.config.mjs --profile pr --dry-run
```

Review the generated quality config, install prerequisites, start the authorized target, and run without `--dry-run` for actual evidence. Treat skipped suites as incomplete. See [CLI](https://github.com/snrakshith/saplings/blob/main/packages/cli/README.md), [MCP](https://github.com/snrakshith/saplings/blob/main/packages/mcp/README.md), and [quality guide](Quality-and-Release-Gates).
