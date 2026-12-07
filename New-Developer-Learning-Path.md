# Run the Starter and save your first profile

You'll use the Starter the way two people in the same workspace would. First, a member saves their preferences. Then a reviewer reads the record of that change. In Saplings, a **tenant** is the customer or workspace that owns the data. A **role** determines what a person in that workspace can do.

## 1. Prepare your checkout

You'll need Git, a terminal and a browser. The commands below use a Bash-compatible shell (on Windows, WSL2 works). In a folder where you keep projects, run the following. If you already have a checkout, open a terminal at its root and begin with `cat .node-version`.

```bash
git clone https://github.com/snrakshith/saplings.git
cd saplings
cat .node-version
node --version
```

The two version numbers should match, apart from Node's leading `v`. For the revision used here, that is **26.13.1**. If they differ, use your Node version manager to select the version printed by the first command. Use **pnpm 10.11.0** with this checkout. If you need to install it, run `npm install --global pnpm@10.11.0`, then check with `pnpm --version`.

## 2. Start the application

In the same terminal at the repository root, run these commands in order.

```bash
pnpm install --frozen-lockfile
pnpm run dev:starter
```

The first command installs the versions recorded by the project. The second builds the dependencies and starts two processes. The web server serves the interface on port 5173. The API on port 3000 handles sign-in and stores your profile. Leave this terminal open.

**Ready to continue:** open the dashboard and check that the API terminal has printed lines labelled **Starter member token** and **Starter reviewer token**. You'll use their values in the browser. [Open the local dashboard](http://localhost:5173/dashboard)

## Try a complete user journey

### 3. Save as a member

1. In the Starter, open **Identity**. Copy the value after **Starter member token** from the terminal, paste it into the field with the same label, and select **Sign in**. You'll see **Sign out** once the session is active.
2. Open **Settings → Workspace profile**. Enter `River` for **Display name**, check **Providers** under **Areas of interest**, then choose **Save profile**. Look for **Workspace profile saved.**
3. Reload Settings. **River** and the checked box should still be there. Reloading asks the running API for the saved profile. In this local mode, restarting the API clears its memory and creates fresh sign-in tokens.

### 4. Read the activity as a reviewer

1. While still signed in as the member, open **Activity**. You'll see **Only workspace authors and reviewers can view activity.** Your save succeeded. Reading the workspace audit log requires a separate permission.
2. Open **Identity → Sign out**. In the same **Starter member token** field, paste the **reviewer** token from the terminal and sign in. The token selects the local identity even though the field label stays the same.
3. Open **Activity** again. Look for the action `profile.updated`. This is the audit entry the API wrote when River's profile changed. The reviewer is reading the workspace's activity, whereas Settings shows the signed-in person's own profile.

**Continue into the code:** follow the form, the route that checks the fields, and the transaction that writes the profile and audit entry. The exercise adds one interest of your own. [Trace the workspace profile →](Trace-the-Workspace-Profile)

## If a step looks different

| What you see | What to check |
| --- | --- |
| Installation stops with an engine or lockfile error | Check Node and pnpm against the checkout. Run the install from the folder containing the root `pnpm-lock.yaml`. |
| Dashboard won't open | Check the development terminal for a build or port error. Wait for the web server to start, then use the URL it prints. |
| The dashboard opens but sign-in fails | Use the token printed by the currently running Starter API. Restarting the API replaces the temporary tokens. |
| Settings remembers the profile on refresh but loses it after restart | This is expected in local mode. The durable Starter uses PostgreSQL when you need records to survive a restart. |
| Activity still denies access | Sign out of the member session and sign back in with the reviewer token from the same API process. |

## Explore when you're ready

- **Choose a package for your feature.** Start with the libraries involved in the profile you just saved. [Package guide](Choose-a-Saplings-Package)
- **Try the Developer Console.** While the Starter is running, open a second terminal in the repository root. Run `pnpm run build:console` followed by `pnpm run start:console`. Open `http://127.0.0.1:4178`, unlock it with the token from that second terminal, and select **Saplings Starter → Local workspace**. [Console guide](Console-and-IDP)
- **Keep data across restarts.** Follow the Docker Compose and PostgreSQL setup. [Durable local environment](Getting-Started-with-Saplings#5-run-a-durable-local-environment)

When you're done, sign out and press Ctrl+C in each terminal running a server. For the commands and browser journey used in this guide, see the [setup reference](https://github.com/snrakshith/saplings/blob/ac354320aa43616e140c06a94638576779c76ee7/SETUP.md) and [Starter browser test](https://github.com/snrakshith/saplings/blob/ac354320aa43616e140c06a94638576779c76ee7/templates/starter/frontend/test/starter-browser.mjs).
