# Saplings developer handbook

Build, extend, secure and operate a TypeScript SaaS application using Saplings. This handbook is based on the repository's `main` branch reviewed on 7 December 2026. It is a companion to the canonical [repository README](https://github.com/snrakshith/saplings/blob/main/README.md), [documentation site](https://snrakshith.github.io/saplings/) and package API references. Commands were inspected against source documentation; this handbook has not been executed end-to-end.

## Start here

New to the ecosystem? Follow the [new developer learning path](New-Developer-Learning-Path), use the [concepts and glossary](Saplings-Concepts-and-Glossary), and [trace a real feature](Trace-the-Workspace-Profile). These pages explain the basics before you move on to the reference guides below.

| Page | Outcome |
|---|---|
| [Package guide](Choose-a-Saplings-Package) | Identify the libraries behind the Starter profile and choose a package for your feature. |
| [01 — Ecosystem architecture](Ecosystem-Architecture) | Understand runtime, control plane, package ownership and trust boundaries. |
| [02 — Getting started](Getting-Started-with-Saplings) | Select a path, install tools, run a first SDK operation and start the Starter. |
| [03 — Build a SaaS application](Build-a-SaaS-Application) | Build an approval-oriented internal application, from scaffold to tested feature. |
| [04 — CLI and MCP](CLI-and-MCP-Development) | Discover, preview and materialize applications safely. |
| [05 — Console and IDP](Console-and-IDP) | Onboard projects, configure services, govern templates and operate applications. |
| [06 — Security, tenancy and providers](Security-Tenancy-and-Providers) | Wire verified identity, durable data and external integrations. |
| [07 — Deployment and operations](Deployment-and-Operations) | Promote a reviewed release through AWS/Kubernetes and operate it safely. |
| [08 — Quality and release gates](Quality-and-Release-Gates) | Verify unit, integration, browser, security and production acceptance. |
| [09 — Troubleshooting](Troubleshooting-and-Runbook) | Diagnose setup, runtime and pipeline failures without weakening controls. |

## What Saplings is (and is not)

Saplings is a modular toolkit, not a hosted SaaS product. It provides server SDKs, UI components, identity and ingress modules, service adapters, a developer console, generators and deployment references. Applications retain ownership of domain rules, infrastructure, credentials, consent, authorization and production acceptance. Local fixtures and generated skeletons are starting points, not certified live implementations.

## Your first hour

1. Follow the [new developer learning path](New-Developer-Learning-Path) and choose the SDK-only, Starter, or generated application route.
2. Match the repository's Node and pnpm versions. Run the local Starter or SDK example.
3. Open the Console and explore the local workspace; review drafts before applying configuration.
4. Add one tenant-scoped feature and its negative tests. Only then introduce durable infrastructure.

For the authoritative design documents see [PRD](https://github.com/snrakshith/saplings/blob/main/docs/PRD.md), [HLD](https://github.com/snrakshith/saplings/blob/main/docs/HLD.md) and [LLD](https://github.com/snrakshith/saplings/blob/main/docs/LLD.md).
