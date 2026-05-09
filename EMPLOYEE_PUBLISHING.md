# Employee app publishing

This doc covers how an internal employee submits a new app to the catalog.
There are two surfaces, both backed by the same `/publisher/*` API and the
same moderation queue.

## Who can publish

Any user with the `apps:publish` permission. As of the latest update, that
includes:

| Role            | Can submit | Lands as              | Goes live                                    |
|-----------------|------------|-----------------------|----------------------------------------------|
| `employee`      | Yes        | `moderationStatus: pending` | After a `store_admin` approves          |
| `publisher`     | Yes        | `moderationStatus: pending` | After a `store_admin` approves          |
| `store_admin`   | Yes        | `moderationStatus: pending` | After a `store_admin` approves          |
| `workspace_admin` | No       | —                     | —                                            |

Permission map: [packages/auth/src/index.ts:80](../packages/auth/src/index.ts#L80).

A `PublisherProfile` row is auto-provisioned on first contact — employees do
not need to be onboarded as publishers in advance.

## Surface 1: web wizard

Path: **`/publisher/new`** (a four-step wizard).

1. **Basic info** — name, slug, tagline, description, category, supported
   platforms, screenshots.
2. **Pricing** — pricing model, price/interval, demo toggle, optional trial.
3. **Runtime & models** — supported AI models, app manifest YAML upload,
   package upload (`.zip` / `.tar.gz` / `.html`), version + release notes.
4. **Review & submit** — confirms the inputs and POSTs to
   `/api/publisher/publish`.

Source:
- UI: [apps/web/app/publisher/new/PublisherPublishPage.tsx](../apps/web/app/publisher/new/PublisherPublishPage.tsx)
- Web handler: [apps/web/app/api/publisher/publish/handler.ts](../apps/web/app/api/publisher/publish/handler.ts)

The wizard accepts users with `apps:publish` permission. After submission,
the app lands in `moderationStatus: "pending"` and a `store_admin` reviews
it through the admin app's moderation queue.

## Surface 2: MCP server (Claude Code, etc.)

The repo ships an MCP server,
[`forgemarket-mcp`](../packages/forgemarket-mcp/), that exposes seven tools
to any MCP-aware client (Claude Code, Cursor, Continue, etc.). Use this when
you want to publish from your editor instead of the web wizard.

### One-time setup

1. **Issue a personal API key.**
   - Web: open `/account` → API keys, create a key with the `app:write` scope.
   - API: `POST /publisher/api-keys` with a session cookie.
   - The response returns `key` once — copy it; it starts with `fmk_`.

2. **Configure the MCP server.** In your client (e.g. `~/.claude/mcp.json`
   for Claude Code):

   ```json
   {
     "mcpServers": {
       "forgemarket": {
         "command": "node",
         "args": ["/path/to/aimarketplace/packages/forgemarket-mcp/dist/index.js"],
         "env": {
           "FORGEMARKET_API_KEY": "fmk_…",
           "FORGEMARKET_API_URL": "https://api.forgemarket.ai"
         }
       }
     }
   }
   ```

   For local development, set `FORGEMARKET_API_URL` to your local API host
   (e.g. `http://localhost:4001`).

3. **Build the MCP server** if you haven't:
   `corepack pnpm --filter forgemarket-mcp build`.

### Tools the MCP server exposes

| Tool                              | What it does |
|-----------------------------------|--------------|
| `forgemarket_validate_manifest`   | Validate a manifest JSON before submitting. Catches schema errors. |
| `forgemarket_list_apps`           | List apps you've drafted/published. |
| `forgemarket_lookup_app`          | Resolve a slug to its internal app ID. |
| `forgemarket_create_app`          | Create a new draft app row. |
| `forgemarket_create_version`      | Add a new version to an existing app. |
| `forgemarket_submit_for_review`   | Move the latest version into the moderation queue. |
| `forgemarket_get_status`          | Check current review status. |

Source: [packages/forgemarket-mcp/src/index.ts](../packages/forgemarket-mcp/src/index.ts).

### Typical conversation flow

```
You:  Publish my new app from ~/projects/my-tool. The manifest is at ./manifest.json.

LLM:  [calls forgemarket_validate_manifest]
      Manifest looks good. Should I create the app listing?

You:  Yes.

LLM:  [calls forgemarket_create_app]
      Created app id app_abc123 with slug "my-tool".
      [calls forgemarket_create_version with semver 1.0.0]
      [calls forgemarket_submit_for_review]
      Submitted for review. I'll check the status.
      [calls forgemarket_get_status]
      Status: pending. Average moderation turnaround is ~48h.
```

Tool calls map onto the `/publisher/*` endpoints — same gating as the web
wizard, same moderation queue.

## API endpoints (both surfaces)

All under the marketplace API ([apps/api/src/server.ts](../apps/api/src/server.ts)),
gated by the `apps:publish` permission via `requirePermission(...)`:

| Method | Path                                                | Used by         |
|--------|-----------------------------------------------------|-----------------|
| POST   | `/publisher/validate-manifest`                      | MCP             |
| GET    | `/publisher/apps`                                   | Both            |
| GET    | `/publisher/apps/by-slug/:slug`                     | MCP             |
| GET    | `/publisher/apps/:id`                               | Web             |
| POST   | `/publisher/apps`                                   | Both            |
| PUT    | `/publisher/apps/:id`                               | Web             |
| POST   | `/publisher/apps/:id/versions`                      | Both            |
| POST   | `/publisher/apps/:id/submit`                        | Both            |
| GET    | `/publisher/apps/:id/submission-status`             | MCP             |
| POST   | `/publisher/apps/:id/versions/:vid/release`         | Web (post-approval) |
| POST   | `/publisher/apps/:id/versions/:vid/rollback`        | Web (post-approval) |
| GET    | `/publisher/api-keys` / `POST` / `DELETE`           | MCP setup       |

`resolvePublisher` ([apps/api/src/server.ts:2507](../apps/api/src/server.ts#L2507))
authenticates via API key first, then falls back to the session cookie. It
auto-creates the `PublisherProfile` row on first contact, so an employee's
first call doesn't 404.

## Moderation flow

1. Employee submits via web or MCP.
2. New `AppVersion` row written with `moderationStatus: "pending"`.
3. `store_admin` reviews in the admin app (separate UI, different role).
4. Approval flips status to `approved`; the app version becomes
   `MarketplaceApp.runtimeMode`-discoverable in the catalog.
5. Workspace admins still need to approve the app for their workspace before
   their employees can launch it (existing per-workspace approval flow).

So an employee submitting an app does **not** make it available to anyone.
It needs:
- store_admin moderation approval, **then**
- workspace admin approval for any workspace where it should be launchable.

## What's intentionally not in this flow

- **No workspace-scoped publishing.** All employee submissions go to the
  global catalog. If you want apps that only ever exist inside one
  workspace's catalog (without store_admin review), that's a separate
  feature — it requires a `WorkspaceApp` table or a `scope` field on `App`,
  plus moderation routed to workspace_admin instead of store_admin.
- **No automatic grant to the publishing employee's own workspace.** After
  store_admin approval, the workspace admin still has to approve the app for
  their workspace's allow-list (when in `approved_only` mode).
- **No revenue split for employee publishers.** The wizard still shows
  "80% to you / 20% platform fee" — that copy assumes external publishers.
  For internal-only deployments where revenue split doesn't apply, hide that
  section in the wizard for `employee` role.

## Quick verification path

After a fresh seed:
1. Log in as an employee (e.g. `alice@forgemarket.ai`).
2. Open `/publisher/new` — the wizard should render (was previously blocked
   with "Only publisher accounts can publish apps from this workspace").
3. Walk through the wizard with a minimal manifest + screenshot + package.
4. Hit submit — receive the success screen.
5. Log in as a `store_admin` and inspect the moderation queue — the
   submission appears there.

Or via MCP, after configuring `FORGEMARKET_API_KEY`:
```
forgemarket_validate_manifest → forgemarket_create_app →
forgemarket_create_version → forgemarket_submit_for_review →
forgemarket_get_status
```

## See also

- [AGENTS.md](AGENTS.md) — operator's reference for the agent runtime, triggers, and memory model
- [TRIAL_PACKAGE.md](TRIAL_PACKAGE.md) — self-hosted install + update path
