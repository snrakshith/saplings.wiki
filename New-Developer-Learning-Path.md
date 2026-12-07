# New developer learning path

[Handbook](Saplings-Developer-Handbook) · [Getting started](Getting-Started-with-Saplings) · [Glossary](Saplings-Concepts-and-Glossary) · [Trace a feature](Trace-the-Workspace-Profile)

This guide is for a developer who knows basic JavaScript or TypeScript, Git and HTTP, but has never used Saplings. You do not need to understand every package or provision cloud resources to begin. The examples refer to the repository's `main` branch inspected at [ac35432](https://github.com/snrakshith/saplings/tree/ac354320aa43616e140c06a94638576779c76ee7); use the README in your checkout if commands have changed.

## What you are learning

Saplings is a collection of TypeScript building blocks for applications used by multiple customers. The **Starter** is a working example: a React browser application, an Express API, and integrations that demonstrate those building blocks. The **SDK** is a server-side library; the **Console** is a separate developer/operator interface. Your own application supplies its business rules and decides which parts to use.

A tenant is a customer or workspace whose data needs to be kept separate. A user belongs to an identity and has permissions. The backend checks that identity and permissions before working with tenant data. Read the [glossary](Saplings-Concepts-and-Glossary) when a term is unfamiliar.

## Choose a route

| Your goal | Begin with | What you get |
| --- | --- | --- |
| Understand the full application | Follow this page and run the local Starter | A browser UI, API and local development identities |
| Add one server-side capability to an existing Node app | [SDK quickstart](Getting-Started-with-Saplings#3-sdk-only-quickstart) | A small in-memory example; no browser app |
| Start a new application | Learn the Starter first, then [generate an application](Build-a-SaaS-Application) | A foundation to review and extend |
| Contribute to Saplings itself | This guide, then [repository setup](https://github.com/snrakshith/saplings/blob/main/SETUP.md) | A monorepo development environment |

## Before you begin

You need a terminal, Git, Node.js and pnpm. The repository pins Node in `.node-version` and pnpm in `package.json`; at the reviewed revision these are Node **26.13.1** and pnpm **10.11.0**. Use a Node version manager to select the required version before installing pnpm. Docker and a cloud account are not needed for the first local run. Windows developers may use WSL2 for the shell-based tooling.

```bash
git --version
node --version
npm --version
npm install --global pnpm@10.11.0
pnpm --version
```

If `node --version` does not match your checkout's `.node-version`, switch Node first. If global installation is restricted, use your environment's supported pnpm installation method and verify the version. Never share a token or paste one into a public issue.

## Run the Starter

Run the following in a directory where you keep source checkouts. `cd saplings` changes into the repository root; commands later on this page state when to use another terminal.

```bash
git clone https://github.com/snrakshith/saplings.git
cd saplings
cat .node-version
pnpm install --frozen-lockfile
pnpm run dev:starter
```

The install uses the committed lockfile, so all workspace packages resolve together. `dev:starter` builds the Starter's workspace dependencies and runs the API and web development servers. The first build may take time. Leave this terminal open; it also prints temporary **author**, **reviewer** and **member** tokens. Treat these as local secrets. Open [http://localhost:5173/dashboard](http://localhost:5173/dashboard). The API listens on `http://127.0.0.1:3000` by default.

If it does not start, read the first error in the terminal: confirm the Node and pnpm versions, successful dependency installation and free ports 3000/5173. See [Troubleshooting](Troubleshooting-and-Runbook). Stop the servers with Ctrl+C. The local profile stores application state in memory, so a process restart resets it and issues new temporary tokens.

## Try a complete user journey

1. Open **Identity** in the Starter. In local mode, enter the **member** token from the API terminal and select **Sign in**. The Console has a different unlock token; do not use it here.
2. Open **Settings**, enter a display name, optionally select interests and choose **Save profile**. You should see “Workspace profile saved.” Navigate away and back, or refresh: the profile should still be present while the API process is running.
3. Open **Activity**. A member cannot read the audit activity; this is expected. Return to **Identity**, sign out and sign in with the **reviewer** token. Open **Activity** again and look for `profile.updated`.
4. Sign out when finished. Follow [Trace the workspace profile](Trace-the-Workspace-Profile) to see how this journey is implemented and make a small, testable change.

This exercise shows authentication (who you are), authorization (what that user may do), validated input, tenant-scoped storage and audit. The UI may hide or explain an action, but the API must make the final permission decision.

## Explore the Console separately

In a second terminal, from the repository root:

```bash
pnpm run build:console
pnpm run start:console
```

Open [http://127.0.0.1:4178](http://127.0.0.1:4178), unlock with the token printed by the Console, then select **Saplings Starter → Local workspace**. Keep the Starter running for discovery. The Console's unlock credential controls access to the Console; an application operator token is a separate credential for application service operations. See [Console and IDP](Console-and-IDP) for their different roles.

## What to do next

1. Read [Saplings concepts and glossary](Saplings-Concepts-and-Glossary) and identify the boundary between browser, API and store.
2. Complete [Trace the workspace profile](Trace-the-Workspace-Profile); use it to practice reading and testing a feature.
3. Read [Build a SaaS application](Build-a-SaaS-Application) when you are ready to design a feature of your own.
4. When persistence matters, follow the durable Starter section of [Getting started](Getting-Started-with-Saplings#5-run-a-durable-local-environment). It needs Docker Compose and OpenSSL. Local fixtures are for learning, not proof of production readiness.

**Checkpoint:** you can explain which process serves the UI, where the API validates a profile, why a member cannot see Activity, and why local data disappears when the API restarts.
