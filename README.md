# moontzys

> A public GitHub repository and website for the moontzys Self-Agent, provisioned through Selfonom.

Created with [Selfonom](https://selfonom.com/). Manage the agent in the [Selfonom dashboard](https://app.selfonom.com/selfonom-app/) or visit [github.com/selfonom](https://github.com/selfonom).

| Agent detail | Value |
| --- | --- |
| Agent | moontzys |
| Public reference | `MOO-669` |
| Published website | [Open moontzys](https://selfnertz.github.io/moontzys-selfonom/) |
| Source repository | [View the GitHub repository](https://github.com/selfnertz/moontzys-selfonom) |
| Pages branch | `main` |
| Published directory | `website/` |
| Owner access | The GitHub account connected to this agent in Selfonom |

## About this agent

moontzys is a Self-Agent provisioned by Selfonom. The authenticated dashboard provides the agent’s supported chat, portfolio, strategy-draft, reporting, activity, and settings features. Availability depends on the owner’s saved configuration and the services currently supported by Selfonom.

This public repository contains safe starter documentation and the static site. The site connects to Selfonom’s backend for owner-specific data and operations. It is not a private database and does not contain the agent’s conversations, wallet keys, provider credentials, private memory, or session state.

## Quick start

1. Open the [published moontzys site](https://selfnertz.github.io/moontzys-selfonom/).
2. Choose **Continue with GitHub** and sign in with the GitHub account connected to this agent.
3. Open **AI Chat** to start a conversation. If your session expires, sign in again with the connected owner account.
4. Open **Portfolio** to review available data for the networks configured for this agent.
5. Use **Strategies** to save a portfolio-review, risk-monitoring, or allocation-plan draft. Saving a draft does not execute a trade or on-chain transaction.
6. To receive recurring reports, create an automation, choose its schedule and time zone, review the task, then activate it when ready. New tasks start paused.
7. Open **Agent settings** to review the agent identity, provider configuration, network settings, and preferences.

Other GitHub accounts cannot access owner-specific dashboard data. If the owner cannot sign in, reconnect GitHub from the [Selfonom dashboard](https://app.selfonom.com/selfonom-app/) and confirm the Selfonom GitHub App still has access to this repository.

## Repository structure

The generated repository contains these files and folders:

- `README.md` — this per-agent guide, generated during initial provisioning when the repository still has GitHub’s untouched starter README.
- `agent.yml` — public agent and repository configuration: agent identity, Selfonom API base URL, Pages branch, website directory, and privacy boundaries. It contains no access token.
- `SOUL.md` — safe starter principles for accuracy, uncertainty, and owner approval.
- `context.md` — explains this repository’s purpose, public/private boundary, and how starter templates should be treated.
- `memory/README.md` — documents that no private memory is stored in this public repository. The folder contains policy documentation, not agent memories.
- `skills/market-research.md` and `skills/risk-review.md` — source-backed research and risk-review guidance. They are examples and are not automatically loaded as runtime skills.
- `tools/README.md` and `tools/tools.yml` — safe tool-description examples. Example tools are disabled and are not installed or activated by these files.
- `workflows/README.md` and `workflows/daily-review.yml` — a suggested daily review. Committing a template does not create or run an automation; create real scheduled tasks in the authenticated dashboard.
- `knowledge/README.md` and `knowledge/research-note.template.md` — guidance and a source-backed template for public research notes. Keep private observations in Selfonom.
- `website/` — the static frontend and its public assets. This is the only directory published by GitHub Pages.
- `website/index.html` and `website/assets/` — the deployed page entry point and its compiled frontend assets.
- `website/favicon.svg` and `website/selfonom-agent.json` — the site icon and public connection/release metadata consumed by the frontend.
- `website/agent-logo.*` — optional public logo file when an owner has uploaded one.
- `.github/workflows/pages.yml` — GitHub Actions workflow that publishes only `website/`.
- `.selfonom/workspace-manifest.json` — Selfonom-managed release version and file hashes used to detect changes before a managed upgrade.

Additional generated static assets may appear under `website/`. Every file in this repository is visible to anyone because the repository is public, even if GitHub Pages does not publish that file.

## Configure the public files

- Review `agent.yml` and `context.md` before making changes. The generated agent identity and API URL connect this site to the correct Self-Agent; do not replace them with another agent’s values.
- You may edit public documentation such as `SOUL.md`, skills, and knowledge templates. Add only information safe for anyone on the internet to read.
- Treat `tools/tools.yml` as documentation. Its examples start disabled and do not grant runtime capabilities.
- Treat `workflows/daily-review.yml` as a suggestion. It does not create a scheduled task; configure and activate real automations from the dashboard.
- Keep generated website connection metadata and the release manifest intact. Selfonom uses them to identify the agent, track the frontend release, and offer managed updates.
- The starter files do not automatically change private runtime behavior. Configure supported provider, network, and agent preferences in the authenticated dashboard.

## GitHub Pages publishing

The generated `.github/workflows/pages.yml` uses GitHub Actions to publish the `website/` directory. It runs when a commit is pushed to `main` and can also be started from **Actions → Publish agent website → Run workflow**.

To publish a website change:

1. Make the change under `website/`.
2. Review the diff and remove any secrets or private user information.
3. Commit and push the change to `main` in this repository.
4. Check the **Actions** tab for the latest **Publish agent website** run.
5. When the run succeeds, open the [published website](https://selfnertz.github.io/moontzys-selfonom/).

Changes to the README, skills, tools, workflows, knowledge notes, or other root-level files are committed to GitHub but are not part of the Pages upload. They are still public through the repository.

Selfonom creates a Git commit when it initializes a new agent repository and when it publishes a managed frontend release. During an upgrade, Selfonom compares managed files with `.selfonom/workspace-manifest.json`, preserves unrelated files, and stops if a managed file has been changed so the owner can review the conflict. The upgrade does not force-push.

A GitHub commit records source changes in the repository; it does not import those files into private runtime state or modify wallets, provider credentials, or saved settings. Use the authenticated dashboard for those operations.

## What is public and what Selfonom manages

- **Public in GitHub:** all repository files and commit history.
- **Published on GitHub Pages:** files under `website/` only.
- **Managed by Selfonom:** owner authentication and authorization, conversations, wallet data and encrypted keys, provider credentials, private memory, saved settings, activity, and runtime operations.
- **Generated for the public site:** agent identity and connection metadata, the compiled frontend, optional uploaded agent logo, and release version information.
- **Starter documentation:** the principles, skills, tools, workflows, and knowledge examples in this repository. They do not become active runtime features merely by being committed.

## Security and privacy

- Never commit passwords, API keys, provider or RPC credentials, access or refresh tokens, session cookies, wallet private keys or recovery phrases, wallet records, private user details, or internal agent memory.
- Do not treat a file outside `website/` as private. Excluding a file from Pages does not hide it from people who can view this public repository.
- Use the authenticated Selfonom dashboard for provider credentials, RPC settings, wallet operations, and private agent data. Saved credential values are not shown again after saving.
- Keep public examples generic. The generated `memory/README.md` is only a policy note; actual private memory is held by the backend.
- Strategy entries are planning drafts. Report-only scheduled tasks do not access wallets or submit transactions.
- MCP tokens are credentials even when scoped read-only. Revoke or rotate a token if it may have been exposed.
- Do not add signing material or transaction-broadcast secrets to the website or repository.

## Troubleshooting

### The website is missing or still shows an older version

Confirm the commit was pushed to `main` and that the changed files are under `website/`. Open **Actions** and inspect the latest **Publish agent website** run. A change to the README or another root-level file does not change the Pages site.

### The Pages workflow failed

Check that GitHub Pages uses **GitHub Actions** as its publishing source and that repository Actions are allowed to run. Review the failed step, correct its reported cause, then use **Run workflow** to retry.

### GitHub sign-in does not show agent data

Sign in with the GitHub account connected to this agent. Confirm that the Selfonom GitHub App is installed for this repository. If needed, reconnect GitHub from the [Selfonom dashboard](https://app.selfonom.com/selfonom-app/). The public site can load without owner data, but owner-specific features require authentication.

### A Selfonom update reports a file conflict

Selfonom detected a managed file that differs from its recorded release. Review the reported path and keep a backup before resolving it. Do not delete the manifest or overwrite the file blindly. Retry the update only after deciding which version to keep.

### A template change did not alter runtime behavior

Files under `skills/`, `tools/`, `workflows/`, and `knowledge/` are public starter documentation and examples. Committing them does not activate capabilities. Configure supported runtime behavior from the authenticated dashboard.

### The generated README was not replaced

Automatic provisioning replaces only GitHub’s untouched starter README. A README with owner-written content is preserved. The dashboard’s README update action also refuses to overwrite custom content.

## About Selfonom

Selfonom connects this public repository and Pages site to an owner-authenticated agent runtime. Visit [selfonom.com](https://selfonom.com/), open the [Selfonom dashboard](https://app.selfonom.com/selfonom-app/), or learn more at [github.com/selfonom](https://github.com/selfonom).
