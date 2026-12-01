# ServiceNow App Template

[![CI](https://github.com/h13/servicenow-app-template/actions/workflows/ci.yml/badge.svg)](https://github.com/h13/servicenow-app-template/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/h13/servicenow-app-template/blob/main/LICENSE)
[![Toolchain: mise](https://img.shields.io/badge/toolchain-mise-green.svg)](https://mise.jdx.dev/)
[![Node.js](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fh13%2Fservicenow-app-template%2Fmain%2F.mise.toml&query=%24.tools.node&label=node&logo=nodedotjs&color=green)](https://nodejs.org/)
[![pnpm](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fh13%2Fservicenow-app-template%2Fmain%2F.mise.toml&query=%24.tools.pnpm&label=pnpm&logo=pnpm&color=green)](https://pnpm.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-blue.svg)](https://www.typescriptlang.org/)
[![ServiceNow SDK](https://img.shields.io/badge/ServiceNow%20SDK-Fluent-4285F4.svg)](https://servicenow.github.io/sdk/)

[日本語](README.ja.md)

**Source-driven ServiceNow app development with modern tooling.**

Create a repo from this template, authenticate to your instance, and you get a fully configured development environment — linting, type checking, testing, build validation on PRs, and automatic deployment on merge. No manual pipeline setup required.

**[→ Quick Start](#quick-start)** · [What's Included](#whats-included) · [Deployment Strategy](#deployment-strategy) · [FAQ](#faq)

## The Problem

ServiceNow apps built in the browser lack what developers take for granted everywhere else:

- **No version control** — changes are tracked in update sets, not Git commits
- **No code review** — no pull requests, no peer review before production
- **No automated testing** — manual verification on the instance
- **No reproducible builds** — "it works on my instance" is the only guarantee
- **No collaboration tooling** — no branch strategy, no CI/CD, no dependency management

When you have one app, this is manageable. When you have five, it's a maintenance burden. When someone makes a bad change to production, there's no easy rollback.

## The Solution

This template brings ServiceNow app development into the same workflow you use for everything else:

- **Git-based source control** — every change is a commit, every feature is a branch
- **Pull request workflow** — code review before anything reaches the instance
- **CI/CD pipeline** — automated build validation + deployment
- **Modern tooling** — TypeScript, Oxlint, Oxfmt, Vitest

The [ServiceNow SDK](https://servicenow.github.io/sdk/) makes this possible by letting you author app metadata as code (Fluent DSL) and server-side scripts as TypeScript, then compile and deploy via CLI.

## What's Included

| Category      | Tools                                                |
| ------------- | ---------------------------------------------------- |
| Language      | TypeScript (strict mode)                             |
| SDK           | ServiceNow SDK (Fluent DSL + server scripts)         |
| Linting       | Oxlint                                               |
| Formatting    | Oxfmt                                                |
| Testing       | Vitest                                               |
| Type checking | `tsc --noEmit`                                       |
| CI/CD         | GitHub Actions (build validation + auto-deploy)      |
| Dependencies  | Renovate (auto-update via h13/renovate-config)       |
| Template sync | Weekly upstream sync (tooling updates auto-PR)       |
| Example code  | CI-verified business rule + unit tests (`examples/`) |

## Prerequisites

| Tool                           | Version                              | Purpose                                            |
| ------------------------------ | ------------------------------------ | -------------------------------------------------- |
| [mise](https://mise.jdx.dev/)  | Latest                               | Runtime version management (auto-installs Node.js) |
| [Node.js](https://nodejs.org/) | Pinned in [`.mise.toml`](.mise.toml) | Runtime (managed automatically by mise)            |
| [pnpm](https://pnpm.io/)       | Pinned in [`.mise.toml`](.mise.toml) | Package manager (managed automatically by mise)    |

### Installation

```bash
# 1. Install mise (if not already installed)
brew install mise
mise trust   # Trust this repo's .mise.toml

# 2. Node.js and pnpm are managed by mise (.mise.toml pins the exact versions)
mise install

# 3. Enable pnpm via corepack
corepack enable

# 4. Install dependencies
pnpm install
```

> [!NOTE]
> If you don't use `mise`, manually install the Node.js and pnpm versions pinned in [`.mise.toml`](.mise.toml).

## Quick Start

### 1. Create a repo from this template

Click **"Use this template"** on GitHub.

### 2. Install dependencies

```bash
pnpm install
```

### 3. Configure your app

Edit `now.config.json`:

```json
{
  "scope": "x_yourcompany_yourapp",
  "name": "Your App Name",
  "tsconfigPath": "./src/server/tsconfig.json"
}
```

### 4. Authenticate

```bash
npx @servicenow/sdk auth --add https://<your-instance>.service-now.com
```

A browser window will open for SSO login (including MFA). After completing authentication, the SDK authorization screen will appear — click **Allow** to grant access. When prompted for an alias, enter a short name for the instance (e.g., `mydev`).

> [!NOTE]
> OAuth authentication requires the ServiceNow IDE OAuth configuration on the instance side.
> You can verify configured credentials with `npx @servicenow/sdk auth --list`.

### 5. Pull an existing app

```bash
# Get sys_id from sys_app.list on your instance
npx @servicenow/sdk init --from <sys_id>

# Convert XML metadata to Fluent TypeScript
npx @servicenow/sdk transform --from .

# Download platform type definitions
npx @servicenow/sdk dependencies

# Verify
pnpm run build
```

### 6. Configure CI/CD secrets

CI deploys with the OAuth 2.0 `client_credentials` grant — no user password
ever leaves your secret store, and rotating means rotating a client secret
instead of a password.

Set up the instance side first:

1. On the instance: **System OAuth → Application Registry → New → Create an
   OAuth API endpoint for external clients**. Set _Public Client_ to `false`,
   map an _OAuth Application User_ (a dedicated `sys_user` with roles
   sufficient to install apps), and enable the _Client Credentials_ grant type.
2. Set the system property
   `glide.oauth.inbound.client.credential.grant_type.enabled` to `true`
   (create it in `sys_properties` if missing — see ServiceNow KB1645212).

Then create a `dev` environment in repo Settings → Environments with:

| Secret / Variable            | Type     | Description           |
| ---------------------------- | -------- | --------------------- |
| `SN_SDK_INSTANCE_URL`        | Variable | Your dev instance URL |
| `SN_SDK_OAUTH_CLIENT_ID`     | Variable | OAuth Client ID       |
| `SN_SDK_OAUTH_CLIENT_SECRET` | Secret   | OAuth Client Secret   |

Only the client secret is a secret. The instance URL and client ID are
identifiers, and making them secrets just turns them into `***` in logs.

**Service account hygiene:** use a dedicated service account, not a personal
one — it makes auditing, rotation, and narrowing roles straightforward.
Installing an app requires admin-level rights on the target instance, so scope
the account to the dev instance only. Mark it `web_service_access_only` so it
cannot log in interactively (on some license models this also keeps it out of
per-user billing).

> [!NOTE]
> **Why `deploy.yml` fetches the token itself instead of using
> `SN_SDK_AUTH_TYPE`.** The SDK's built-in `basic` and `oauth` flows both POST
> `/angular.do` to convert the credentials into a UI session, which fails with
> 401 for `web_service_access_only` users (`oauth` gets as far as the token).
> `deploy.yml` therefore requests the token from `oauth_token.do` directly and
> passes it via `SN_SDK_SESSION_BEARER_TOKEN`, which the SDK's
> `getCiCredentials()` picks up first — skipping the login flow and calling the
> Table API with the Bearer header as-is. No UI session, no _Identity Type_
> constraint on the OAuth Application User.

## Development Workflow

Most-used commands at a glance:

```bash
pnpm run check            # lint + typecheck + test (run before committing)
pnpm run build            # ServiceNow SDK build
pnpm run deploy           # build + install to instance (one command)
```

See the full [Commands](#commands) table below for all available scripts.

```bash
# Edit Fluent code or server scripts
vim src/fluent/business-rules/my-rule.now.ts

# Run all checks
pnpm run check          # lint + typecheck + test

# Build
pnpm run build

# Test on instance (optional, local iteration)
pnpm run install:instance

# Commit, push, create PR
git add -A && git commit -m "feat: add approval rule"
git push -u origin feature/approval-rule
```

### The Inner Loop

```
Edit → check → build → install:instance → verify on instance → repeat
```

Local `install:instance` is for rapid iteration. CI handles the canonical deployment.

## Deployment Strategy

| Environment   | Method                     | Trigger              |
| ------------- | -------------------------- | -------------------- |
| Dev instance  | `now-sdk install` via CI   | Merge to `main`      |
| Prod instance | App Repo (Install/Upgrade) | Manual after Publish |

### Why not CI-deploy to production?

ServiceNow's platform expects production deployments to go through the [App Repo](https://www.servicenow.com/docs/r/application-development/share-an-application/application-repository.html) — this gives you:

- Platform-native version management
- Rollback to previous versions
- Change Management integration
- Dependency validation

CI deploys to dev. Production promotion is a deliberate, auditable act.

### Promoting to production

Once a `main` build has been verified on the dev instance:

1. **Publish** — on the dev instance, open **All → System Applications →
   My Company Applications** (or Studio/App Manager), select the app, bump
   the version number, and click **Publish to Application Repository**.
2. **Install / Upgrade** — on the prod instance, open **Application Manager**,
   find the app, and install or upgrade to the published version. Tie this
   step to your Change Management process.
3. **Rollback** — if something goes wrong, install the previous version from
   the App Repo the same way.

Tag the corresponding commit (`git tag v1.2.0 && git push --tags`) so the Git
history and the App Repo version line up.

### Release Flow

```
feature branch → PR (CI validates) → merge to main
                                        ↓
                              CI: build + install → dev instance
                                        ↓
                              Verify on dev instance
                                        ↓
                              Publish → App Repo
                                        ↓
                              Prod: Install/Upgrade
```

## CI/CD Pipeline

```
Push / PR  →  Shared CI (ci-node.yml)  →  Frozen Keys Check
               ├── Lint                      └── now-sdk build --frozenKeys
               ├── Typecheck
               ├── Test
               └── Build

Merge to main  →  Deploy
                    └── now-sdk build + install → dev instance
```

| Trigger         | Pipeline         | Behavior                                     |
| --------------- | ---------------- | -------------------------------------------- |
| Any push / PR   | CI + frozen keys | lint → typecheck → test → build → frozenKeys |
| Merge to `main` | Deploy           | build → install to dev instance              |

### Why `--frozenKeys`?

`keys.ts` maps Fluent identifiers (`Now.ID['my-rule']`) to ServiceNow `sys_id` values. If a developer adds a new identifier without committing the regenerated `keys.ts`:

- Each machine generates a different `sys_id` for the same logical record
- Updates become inserts — duplicate records on the instance
- Subsequent merges propagate wrong IDs

`--frozenKeys` catches this in CI before merge.

## Commands

| Command                     | Description                                     |
| --------------------------- | ----------------------------------------------- |
| `pnpm run check`            | Lint + typecheck + test (run before committing) |
| `pnpm run build`            | ServiceNow SDK build                            |
| `pnpm run build:ci`         | Build with `--frozenKeys` validation            |
| `pnpm run lint`             | Oxlint with auto-fix                            |
| `pnpm run typecheck`        | TypeScript type checking                        |
| `pnpm run test`             | Run tests with Vitest                           |
| `pnpm run format`           | Format with Oxfmt                               |
| `pnpm run install:instance` | Deploy to authenticated instance                |
| `pnpm run deploy`           | Build + install (one command)                   |
| `pnpm run transform`        | Convert XML metadata to Fluent                  |
| `pnpm run download`         | Sync metadata from instance                     |
| `pnpm run dependencies`     | Download platform type definitions              |

## Project Structure

```
your-app/
├── src/
│   ├── fluent/
│   │   ├── index.now.ts           # Fluent entry point
│   │   ├── business-rules/        # Business rules (.now.ts)
│   │   ├── client-scripts/        # Client scripts (.now.ts)
│   │   └── generated/
│   │       └── keys.ts            # Record ID mapping (must be committed)
│   └── server/
│       ├── tsconfig.json          # Server-side TypeScript config
│       └── scripts/               # Server-side scripts
├── examples/                      # CI-verified sample code (not deployed)
├── test/                          # Vitest tests
├── metadata/                      # XML metadata (Fluent-unsupported)
├── .github/workflows/
│   ├── ci.yml                     # CI: shared workflow + frozenKeys
│   ├── deploy.yml                 # CD: deploy on merge to main
│   └── sync-template.yml         # Weekly template sync
├── now.config.json                # App scope & metadata
├── package.json
├── tsconfig.json
├── .oxlintrc.json
├── .oxfmtrc.json
└── renovate.json
```

### Example code

[`examples/`](examples/) contains a working business rule that demonstrates
the recommended layering: pure logic (`utils/`, unit-tested with Vitest, no
Glide APIs) → a thin Glide-facing wrapper (`business-rules/`, tested against
a stub record) → Fluent wiring (`fluent/`, the `BusinessRule` declaration).

The examples are type-checked, linted, and tested by CI on every push, but
live outside `src/` so they are never built into or deployed with your app.
See [`examples/README.md`](examples/README.md) for how to adopt (or delete)
them.

## Keeping Repos in Sync

### Template Sync

The `sync-template.yml` workflow checks for upstream template updates weekly. When updates are found, a PR with the `template-sync` label is created automatically.

`.templatesyncignore` uses a whitelist format — only listed files (tooling configs, `examples/`, and meta files) are synced. Your source code, tests, `now.config.json`, `.gitignore`, and `README.md` are never overwritten.

CI/CD workflow files are not synced: GitHub rejects workflow pushes from the default Actions token. Version bumps inside them (action SHAs) arrive via Renovate; changes to the CI logic itself are adopted per repo deliberately.

### Renovate

Configured via [`h13/renovate-config:node`](https://github.com/h13/renovate-config):

- Minor/patch: automerged
- Major: PR for manual review (labeled `breaking`)
- DevDependencies: grouped and automerged
- 7-day stability buffer
- Runs weekly on Sunday

Repositories created from this template need the [Renovate app](https://github.com/apps/renovate) installed — see the [installation guide](https://docs.renovatebot.com/getting-started/installing-onboarding/).

## FAQ

### Can I use this for a new app (greenfield)?

Yes. Skip step 5 (pull existing app) and use `npx @servicenow/sdk init` with `--appName`, `--scopeName`, and `--template` flags to scaffold from scratch.

### What if my app has artifacts that Fluent doesn't support yet?

They remain as XML in `metadata/` and deploy as-is alongside Fluent artifacts. As Fluent coverage expands, you can incrementally convert them with `transform`.

### Do I need the ServiceNow IDE or VS Code extension?

No. The SDK CLI is all you need. Use any editor you like.

### Can multiple developers work on the same app?

Yes — that's the point. Branch, PR, merge. `keys.ts` ensures everyone's `sys_id` mappings stay consistent.

### Is Vitest enough? What about ATF?

They cover different layers. Vitest tests pure logic locally — fast, no
instance needed (see [`examples/`](examples/) for the pattern). Behavior that
only exists on the platform — ACLs, business rule execution order, forms,
REST endpoints — belongs in the [Automated Test Framework](https://www.servicenow.com/docs/r/application-development/automated-test-framework.html).
The SDK's Fluent `Test()` API lets you define ATF tests as code in
`src/fluent/`, so they are versioned and reviewed like everything else. Keep
the pyramid: many fast Vitest units for logic, fewer ATF tests for platform
behavior.

## License

[MIT](LICENSE)
