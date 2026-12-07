# Trace the workspace profile

[Learning path](New-Developer-Learning-Path) · [Glossary](Saplings-Concepts-and-Glossary) · [Build an application](Build-a-SaaS-Application)

This guided code reading starts with the profile journey in the [learning path](New-Developer-Learning-Path#try-a-complete-user-journey). It refers to [source revision ac35432](https://github.com/snrakshith/saplings/tree/ac354320aa43616e140c06a94638576779c76ee7); check the files in your checkout when using a newer version. The example is a reference for learning, not a complete production authorization design.

## What happens when you save?

1. The React [WorkspaceProfile component](https://github.com/snrakshith/saplings/blob/ac354320aa43616e140c06a94638576779c76ee7/templates/starter/frontend/src/features/settings/WorkspaceProfile.tsx) loads `/api/starter/profile`, displays a form and submits `displayName` and `interests`.
2. The [frontend API helper](https://github.com/snrakshith/saplings/blob/ac354320aa43616e140c06a94638576779c76ee7/templates/starter/frontend/src/lib/api.ts) sends JSON. The component reports pending, success and error states, and updates its query cache only if the session generation is still current.
3. The [backend route](https://github.com/snrakshith/saplings/blob/ac354320aa43616e140c06a94638576779c76ee7/templates/starter/backend/src/features/workspace-profile.ts) resolves identity and requires authentication before serving the profile. GET uses the verified tenant and user to find the record.
4. POST validates a strict object: a trimmed, non-empty display name of at most 64 characters and up to eight interests chosen from `identity`, `observability` and `providers`. Unknown fields are rejected; duplicate interests are removed before saving.
5. The route writes the record and `profile.updated` audit event within one tenant transaction, then returns the profile. [server.ts](https://github.com/snrakshith/saplings/blob/ac354320aa43616e140c06a94638576779c76ee7/templates/starter/backend/src/server.ts) registers the route in both runtime profiles.
6. [Activity](https://github.com/snrakshith/saplings/blob/ac354320aa43616e140c06a94638576779c76ee7/templates/starter/backend/src/features/activity.ts) independently checks for `audit:read` and returns a limited projection of events. A member can save their profile without being allowed to read the audit log.

```text
Settings form -> POST /api/starter/profile -> verified session
              -> strict validation -> tenant transaction
              -> profile + audit event -> response -> UI
```

The profile route uses its store directly; not every feature follows a generic SDK resource pattern. Read the concrete implementation before changing it.

## See the request in your browser

While signed in as the member, open your browser's developer tools and select **Network**. Filter by `profile`, then save **River** with **Providers** checked. Select the **POST** request and inspect its JSON payload. For that example, the two submitted fields are:

```json
{"displayName": "River", "interests": ["providers"]}
```

Reload Settings and select the **GET** request to the same path. Its response contains the saved profile. Compare the two in the backend route above. The submitted fields describe the edit, while the verified session tells the route whose record to read or write. For a package-by-package explanation of this request, see [Choose a Saplings package](Choose-a-Saplings-Package).

## Inspect it yourself

From the repository root:

```bash
rg -n 'workspaceProfileRoutes|activityRoutes' templates/starter/backend/src/server.ts
rg -n 'profileInput|requireAuth|transaction|profile.updated' templates/starter/backend/src/features/workspace-profile.ts
rg -n 'endpoint|useMutation|Save profile' templates/starter/frontend/src/features/settings/WorkspaceProfile.tsx
rg -n 'profile.updated|Save profile|audit' templates/starter/frontend/test/starter-browser.mjs
```

`rg` is ripgrep, a source-search tool. If it is unavailable, open the named files in your editor. Find the endpoint in both the UI and API, then answer: where are allowed values defined, and where does the tenant ID originate? The request body supplies neither the user ID nor the tenant ID for this operation.

## A small first change

As an exercise, add a new **documentation** interest to your own checkout. The backend schema and frontend list are separate, so changing only the UI would submit an unsupported value and changing only the API would not expose it in the form.

All paths in steps 1–4 are relative to `templates/starter/`.

1. In `backend/src/features/workspace-profile.ts`, add `'documentation'` to the existing `z.enum` values. Keep the strict object and other bounds intact.
2. In `frontend/src/features/settings/WorkspaceProfile.tsx`, add `['documentation', 'Documentation']` to `areas`.
3. Add or extend an appropriate test to cover a successful save and reload with the new value and a rejected unsupported value. Preserve checks for authentication, tenant separation and the audit event. The browser journey in `frontend/test/starter-browser.mjs` is a useful starting point; inspect existing backend tests for route validation as well.
4. Restart the local Starter if needed. Sign in as the member, save the new interest, refresh and confirm it remains selected while the API runs. Sign in as a reviewer and confirm the audit event is visible. Sign out and check that protected access still requires authentication.
5. From the repository root run the relevant tests and, after installing the pinned Playwright Chromium, `pnpm run verify:starter`. Consult [SETUP.md](https://github.com/snrakshith/saplings/blob/main/SETUP.md) for the broader checks. Review `git diff` before committing.

The new label is an example exercise, not an existing supported option. The local profile resets when the API restarts; use the [durable walkthrough](Getting-Started-with-Saplings#5-run-a-durable-local-environment) to examine persistence. If the save fails, inspect the network response and API terminal without sharing tokens or request cookies.

## Practice questions

- What should the API do with an unknown field or interest? Why is a disabled browser control insufficient protection?
- What happens when the same user identifier appears in a different tenant? Which store arguments enforce the intended boundary?
- Why can the member update their own profile but not read Activity? Where is that checked on the server?
- What is the consequence of an audit write failing within the transaction? Verify this against the actual store implementation and tests used by your deployment.
- What changes when the process restarts in local versus durable mode?

Next, design a domain-specific feature with [Build a SaaS application](Build-a-SaaS-Application), including negative tests and the real policy requirements for your application.
