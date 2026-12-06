# Rasmi Studio — SpecKernel Platform

Rasmi Studio is the home of **SpecKernel**, a spec-driven platform for designing, managing, and running products. You describe a product as a set of specs. The studios edit those specs, the panels manage identity, workspaces, and shared data, and the exec runtime renders the specs as a running app.

This folder holds the platform's repositories side by side. Each sub-folder is its own Git repository under the [`Rasmi-Studio`](https://github.com/Rasmi-Studio) GitHub organization.

---

## Architecture at a glance

```
                          ┌──────────────────────────────┐
  core.speckernel.com     │ kernel-iam  workspace-panel  │  identity, workspaces,
                          │ workspace-iam  base-entity…  │  admin panels
                          └──────────────┬───────────────┘
                                         │ SSO (kernel.sso / workspace.sso)
                          ┌──────────────┴───────────────┐
  dev.speckernel.com      │ spec-studio  data-studio     │  authoring studios
                          │ workflow-studio              │
                          └──────────────┬───────────────┘
                                         │ specs (Postgres: idp_specs)
                          ┌──────────────┴───────────────┐
  preview.speckernel.com  │ spec-kernel-exec (API + UI)  │  runtime / renderer
                          └──────────────────────────────┘

  mcp-server ── wraps the HTTP APIs for AI agents (Cursor, Hermes)
```

- **Panels** are Next.js apps (pages router, TypeScript, Tailwind) backed by **PostgreSQL** and **Redis**. Most of them host **plugins** through the plugin dock.
- **Plugins** (`kernel.*`, `workspace.*`) are npm packages published under the `@speckernel` scope. Each one ships a `plugin.manifest.json` and frontend and/or backend entrypoints.
- **Kernel** apps work at the platform level. **Workspace** apps are scoped to a single workspace, and their runtime settings are configured in Workspace Panel.

---

## Repository index

### Platform foundations

| Repo | Description |
|---|---|
| [`base-plugin`](./base-plugin) | Plugin platform monorepo (pnpm). `plugin-engine` provides contracts, SDKs, the builder, and the CLI. `plugin-dock` provides the runtime host (core, backend, frontend, renderer, client). |
| [`panel-ui`](./panel-ui) | `@speckernel/panel-ui`: shared React layout, navigation, UI components, styles, and locale helpers used by every panel. |
| [`guided-tour`](./guided-tour) | `@speckernel/guided-tour`: spotlight and tooltip onboarding tours, with Persian (fa) labels. |
| [`base-panel`](./base-panel) | Template panel shell with plugin hosting. The other panels are derived from it. |

### Kernel (platform-level)

| Repo | Type | Description |
|---|---|---|
| [`kernel-iam`](./kernel-iam) | Next.js app | Central IAM: login, profile, invitations, and the admin console. Served at `/iam`. |
| [`kernel-panel`](./kernel-panel) | Next.js app | Kernel admin panel. Hosts the `kernel.specs`, `kernel.workspaces`, `kernel.workspace-users`, and `kernel.sso-client` plugins. |
| [`base-entity-panel`](./base-entity-panel) | Next.js app | Admin for shared base entities, such as persons. Served at `/base-entity`. |
| [`kernel.iam`](./kernel.iam) | Plugin (fullstack) | Login, users, teams, profile, 2FA, and SSO clients. |
| [`kernel.sso`](./kernel.sso) | Plugin (backend) | Central IAM SSO bridge for satellite panels. |
| [`kernel.sso-client`](./kernel.sso-client) | Plugin (backend) | SSO client routes for the IAM login URL and session exchange. |
| [`kernel.base-entity`](./kernel.base-entity) | Plugin (fullstack) | Base entity layer: persons and shared entity data. |
| [`kernel.specs`](./kernel.specs) | Plugin (fullstack) | Spec management in the kernel panel. |
| [`kernel.workspaces`](./kernel.workspaces) | Plugin (fullstack) | Workspace management. |
| [`kernel.workspace-users`](./kernel.workspace-users) | Plugin (fullstack) | Assigning users to workspaces. |

### Workspace (workspace-scoped)

| Repo | Type | Description |
|---|---|---|
| [`workspace-panel`](./workspace-panel) | Next.js app | Main workspace panel: workspace features, runtime settings, and Supabase connections. Served at `/workspace`. |
| [`workspace-iam`](./workspace-iam) | Next.js app | Workspace IAM: product users, product roles, role assignments, and spec access. Served at `/workspace-iam`. |
| [`workspace-base-entity`](./workspace-base-entity) | Next.js app | Workspace-scoped base-entity panel. Served at `/workspace-base-entity`. |
| [`workspace.sso`](./workspace.sso) | Plugin (backend) | SSO bridge from Workspace IAM to central IAM (`/sso/login-url`, `/sso/exchange`). |
| [`workspace.sso-client`](./workspace.sso-client) | Plugin (backend) | SSO client routes for workspace panels. |
| [`workspace.users`](./workspace.users) | Plugin (fullstack) | Workspace IAM users and spec access. |
| [`workspace.workspace-users`](./workspace.workspace-users) | Plugin (fullstack) | User access management in the workspace panel. |
| [`workspace.specs`](./workspace.specs) | Plugin (fullstack) | Workspace-scoped spec management. |

### Studios and runtime

| Repo | Type | Description |
|---|---|---|
| [`spec-editor`](./spec-editor) | Next.js app | **Spec Studio**: the main spec authoring environment (Monaco, MUI, React Flow, Mastra). Served at `/spec-studio`. |
| [`data-studio`](./data-studio) | Next.js app | Data model and data spec editor. Served at `/data-studio`. |
| [`workflow-studio`](./workflow-studio) | Next.js app | Visual workflow spec editor. Served at `/workflow-studio`. |
| [`spec-kernel-exec`](./spec-kernel-exec) | Express + Vite React | Production runtime. The backend serves `/api/v1/idp-spec-kernel-exec` and the frontend renders specs loaded from the `idp_specs` database. |
| [`mcp-server`](./mcp-server) | Express (MCP) | Remote MCP server for Cursor and Hermes Agent. It wraps the SpecKernel APIs to create workspaces, build products, and validate and write specs. |

### Operations

| Repo | Description |
|---|---|
| [`ghcr-server-deploy`](./ghcr-server-deploy) | Docker Compose bundle that pulls the prebuilt images from GHCR and runs them behind nginx, with Postgres, environment templates, and helper scripts. |
| [`demo-repository`](./demo-repository) | GitHub's sample organization repository. Not part of the platform. |

---

## Getting started

### Prerequisites

- **Node.js 22+**, plus **npm**, and **pnpm 10+** for `base-plugin`
- **PostgreSQL** and **Redis** for the panels
- Access to the private npm registry used for `@speckernel/*` packages:

  ```ini
  # .npmrc
  @speckernel:registry=https://registry.speckernel.com/
  ```

### Clone everything

```bash
mkdir Rasmi-Studio && cd Rasmi-Studio
for r in base-plugin panel-ui guided-tour base-panel \
         kernel-iam kernel-panel base-entity-panel \
         kernel.iam kernel.sso kernel.sso-client kernel.base-entity \
         kernel.specs kernel.workspaces kernel.workspace-users \
         workspace-panel workspace-iam workspace-base-entity \
         workspace.sso workspace.sso-client workspace.users \
         workspace.workspace-users workspace.specs \
         spec-editor data-studio workflow-studio spec-kernel-exec \
         mcp-server ghcr-server-deploy; do
  git clone "https://github.com/Rasmi-Studio/$r.git"
done
```

### Build order

1. **`base-plugin`**: `pnpm run install && pnpm run build`. Publish with `pnpm run publish:local`.
2. **`panel-ui`** and **`guided-tour`**: `npm install && npm run build`.
3. **Plugins** (`kernel.*`, `workspace.*`): `npm install && npm run build`. Publish with `npm run publish:local`.
4. **Panels and studios**: see below.

### Running a panel locally

```bash
cd kernel-panel
cp .env.example .env      # set the Postgres and Redis URLs and the SSO settings
npm install
npm run link-plugins      # link local plugin builds (optional)
npm run dev               # runs verify-plugins first
```

Default dev ports:

| App | Port |
|---|---|
| base-panel, kernel-iam | 3001 |
| kernel-panel | 3002 |
| spec-editor, data-studio, workflow-studio | 3003 |
| workspace-iam | 3004 |
| workspace-panel | 3005 |
| base-entity-panel | 3006 |
| mcp-server | 3010 |

Set `PORT` to override any of these. Some of the defaults overlap, so give each app its own port when you run several at once.

Common panel scripts: `dev`, `build`, `start`, `type-check`, `link-plugins`, `verify-plugins`, and `dump`. Plugins provide `build`, `typecheck`, `pack`, and `publish:local`.

---

## Deployment

Each app has a `Dockerfile` and a `ci-docker.yml` GitHub Actions workflow. The workflow builds the image and pushes it to `ghcr.io/speckernel/<app>:master`. Servers pull these images through [`ghcr-server-deploy`](./ghcr-server-deploy):

```bash
cd ghcr-server-deploy
./scripts/init.sh     # create .env and env/*.env, generate the encryption key
./scripts/check.sh    # fails while any REPLACE_ME_* placeholder remains
./scripts/pull.sh
./scripts/up.sh
```

Public hostnames and routes:

| Host | Routes |
|---|---|
| `core.speckernel.com` | `/iam`, `/workspace`, `/workspace-iam`, `/workspace-base-entity`, `/base-entity` |
| `dev.speckernel.com` | `/spec-studio`, `/data-studio`, `/workflow-studio` |
| `preview.speckernel.com` | `/` (exec frontend), `/api/` (exec backend) |

For TLS, the server layout, and database schema sync, see [`ghcr-server-deploy/README.md`](./ghcr-server-deploy/README.md) and `SERVER-DEPLOY.md`.

---

## Conventions

- **Package scope:** `@speckernel/*`
- **Plugin naming:** `kernel.<feature>` for platform plugins and `workspace.<feature>` for workspace-scoped plugins
- **Plugin manifest:** each plugin has a `plugin.manifest.json` with `id`, `kind` (`fullstack` or `backend`), `entrypoints`, `capabilities`, and `compatibility`
- **Secrets:** never commit `.env` files. Copy `.env.example` instead. Keep `SUPABASE_TOKEN_ENCRYPTION_KEY` the same in every app that shares it.
