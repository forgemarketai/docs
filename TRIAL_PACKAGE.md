# Trial Package Guide

The ForgeMarket trial package is a self-hosted, Docker-ready copy of the full stack. Prospects request it from the `/trial` page, receive a time-limited download link by email, and run the included `setup.sh` on their own infrastructure.

This document explains what the package contains, how it is customized per organization, and every knob a trial user can turn.

## What a trial user receives

A single `forgemarket-enterprise.tar.gz` containing four files under `forgemarket-enterprise/`:

| File | Purpose |
|---|---|
| `docker-compose.yml` | Full stack: web, api, runtime, notifications worker, Postgres, Redis, MinIO |
| `.env.enterprise` | Environment template, pre-filled with the requester's company branding |
| `setup.sh` | Validates `.env`, pulls images, runs migrations, seeds apps, creates admin |
| `README.md` | Quick-start guide addressed to the requester |

The archive is generated on-demand by [apps/web/app/api/trial-package/route.ts](../apps/web/app/api/trial-package/route.ts) — there is no static artifact to keep in sync.

## Request → download flow

1. The user submits `{ name, email, company }` at `/trial`.
2. [apps/web/app/api/trial-package/request/route.ts](../apps/web/app/api/trial-package/request/route.ts) stores that record in Upstash Redis under `trial:download:<token>` with a 48-hour TTL and emails a one-time download URL via `sendEnterpriseDownloadEmail`.
3. The user opens the link. [apps/web/app/api/trial-package/route.ts](../apps/web/app/api/trial-package/route.ts) reads the record, deletes the key, generates the tar on the fly with the requester's `name`/`company` interpolated into `APP_NAME`, `SMTP_FROM`, `SUPPORT_EMAIL`, and the `README.md` greeting, then streams the gzipped archive. Links are single-use.

## Where users find the download

Two surfaces drive users to the download form:

- **`/install`** — the dedicated install page. Leads with the org-installable
  package, lists what the tarball contains, what's customized per org, and the
  five install steps (mirrors the in-tarball `README.md` so IT teams can review
  before requesting). Recommended primary entry point.
- **`/trial`** — the "evaluate in browser" page. Carries a smaller "Download for
  your infra" banner at the bottom that links to `/install`.

Both render the same `<DownloadLeadForm />` component, hit the same
`/api/trial-package/request` endpoint, and produce the same per-org tarball.

## What is customized per organization

These fields are pre-filled based on the request record:

| Template field | Pre-filled with |
|---|---|
| `APP_NAME` / `NEXT_PUBLIC_APP_NAME` | `<Company> AI App Store` |
| `SUPPORT_EMAIL` / `NEXT_PUBLIC_SUPPORT_EMAIL` | `support@<company-slug>.com` |
| `SMTP_FROM` | `<Company> <noreply@<company-slug>.com>` |
| `README.md` greeting | `Hi <Name>, …` and company-addressed body |
| `setup.sh` echoed banner | `<Company> AI App Store is live!` |

Everything else in `.env.enterprise` is either a safe default (ports, timeouts, volumes) or an empty field the user must fill.

## What the user must fill in

`setup.sh` refuses to run until every required value is present:

- `AUTH_SECRET`, `RUNTIME_REQUEST_SIGNING_SECRET`, `BYOK_ENCRYPTION_SECRET`, `CONTAINER_SHARED_SECRET` — 32-byte random hex (`openssl rand -hex 32`).
- `CONNECTOR_ENCRYPTION_KEY` — must be 64 hex chars (32 bytes).
- `CORS_ALLOWED_ORIGINS` — must include `NEXT_PUBLIC_APP_URL`.
- `POSTGRES_PASSWORD`, `REDIS_PASSWORD` — 16-byte random hex is fine (`openssl rand -hex 16`).
- `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` — used as MinIO root credentials.

Without any of these, `setup.sh` exits with a list of missing names. This mirrors the `validatePhase0Environment` guardrail the API service enforces at boot in production.

## Optional configuration knobs

These are useful to know about but have safe defaults:

### Image source and version

```bash
REGISTRY=ghcr.io/forgemarket    # default
VERSION=latest                  # pin to a semver tag in production
```

Change `REGISTRY` to pull from a private mirror. Images produced by the `Build & Push Docker Images` workflow live under `ghcr.io/<owner>/forgemarket/{web,api,runtime}` — see [.github/workflows/docker-build.yml](../.github/workflows/docker-build.yml).

### Ports

```bash
WEB_PORT=3000
API_PORT=4000
RUNTIME_PORT=4001
```

The container-side ports are fixed by the Dockerfiles (4000 / 4001). These variables change only the host-side mapping, so you can run multiple stacks on one host.

### AI providers

Set at least one. The runtime forwards whichever is configured to any sandboxed app that doesn't bring its own key.

```bash
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
# or Bedrock:
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_BEDROCK_REGION=us-east-1
```

Employees can override with their own BYOK credentials from **Account → AI Provider**; those are encrypted at rest with `BYOK_ENCRYPTION_SECRET`.

### Observability (Sentry)

Leave blank for a pure no-op. Setting `SENTRY_DSN` wires the full stack — web, api, runtime, notifications worker — to your Sentry project.

```bash
SENTRY_DSN=https://...
SENTRY_ENVIRONMENT=production
SENTRY_RELEASE=v1.2.3
SENTRY_TRACES_SAMPLE_RATE=0.1   # 0.1 = 10%
```

Only 5xx errors are forwarded from api/runtime, so the stack stays well under Sentry's free tier for most trials.

### Email

Leave blank to use the in-memory logger fallback (useful during evaluation — emails appear in `docker logs` with subject + body instead of being sent).

```bash
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_FROM="<Company> <noreply@...>"   # pre-filled
```

### Domain

Defaults assume everything runs on localhost:

```bash
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000
NEXT_PUBLIC_RUNTIME_BASE_URL=http://localhost:4001
CORS_ALLOWED_ORIGINS=http://localhost:3000
```

For a real deployment replace these with HTTPS URLs behind your reverse proxy and update `CORS_ALLOWED_ORIGINS` to match.

## What the package seeds and what users can publish

The package's `setup.sh` step runs the standard marketplace seed. After install,
the catalog has:

- **106 enterprise apps** across 11 categories (Sales, Finance, HR, Legal,
  Healthcare, Developer Tools, Operations, Productivity, Claude Code, Codex,
  Creative).
- **4 agent-mode apps** — Customer Success Copilot, Hiring Copilot,
  Compliance Audit Agent, and Incident Response Agent — demonstrating the
  agent runtime across Sales, Recruiting, Legal/Procurement, and SRE/Ops.
  Each is a real entry; admins can revoke any of them if they don't want
  them in scope.

Any employee with `apps:publish` permission (granted by default to the
`employee` role — see [packages/auth/src/index.ts:80](../packages/auth/src/index.ts#L80))
can submit new apps **and new agents** through:

- **Web wizard** at `/publisher/new` — has an `App` / `Agent` toggle at step 0.
  The Agent path is declarative: pick existing apps as tools, write a system
  prompt, set caps. The wizard synthesizes the manifest at submit time.
- **MCP server** (`forgemarket-mcp` package) — 7 tools that drive the same
  endpoints from Claude Code or any MCP-aware client.

All employee submissions land in `moderationStatus: "pending"` and require a
`store_admin` to approve before going live in the catalog. See
[EMPLOYEE_PUBLISHING.md](EMPLOYEE_PUBLISHING.md) for the full permission map and
endpoint list.

## How the trial package differs from production

The trial package is tuned for fast evaluation, not large-scale production. Known differences:

- **Storage**: ships with a bundled MinIO container for S3-compatible storage. Production should use a managed object store — swap by updating the `S3_*` values (no compose change needed).
- **Backups**: no pg_dump sidecar. See the **Backups and disaster recovery** section of [DEPLOYMENT.md](DEPLOYMENT.md) before going to production.
- **TLS**: no reverse proxy included. Put the web container behind Caddy / nginx / cloud LB before exposing publicly.
- **Admin app**: the separate [apps/admin](../apps/admin) console is not part of the trial compose file. Trial users administer via `/admin` routes on the main web app.
- **Scaling**: single replica per service. For multi-replica production, run the notifications worker in exactly one replica (the compose already does this).

## Operating the trial package server-side

Two environment variables are required on the ForgeMarket-hosted side for the download flow to work:

- `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` — download tokens live here for their 48-hour TTL. Without them both request and download endpoints return 503.
- `NEXT_PUBLIC_APP_URL` — used to build the absolute download URL that goes into the email.
- `SMTP_*` (or they will silently fall back to log-only, which is fine for dev).

Rate-limiting the request endpoint is handled by the shared web-middleware rate limiter, so abusive download-email spamming is bounded.

## See also

- [AGENTS.md](AGENTS.md) — operator's reference for the agent runtime, triggers, and memory model that ships in the package
- [EMPLOYEE_PUBLISHING.md](EMPLOYEE_PUBLISHING.md) — how employees publish new apps + agents into the catalog
- [DEPLOYMENT.md](DEPLOYMENT.md) — production deployment guide (the trial package is a starting point; production needs more)
