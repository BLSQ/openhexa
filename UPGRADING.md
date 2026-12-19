# Upgrading existing OpenHEXA installs

This document lists the manual steps required to move an **existing**
OpenHEXA installation from one version to the next: new environment
variables, breaking changes, and one-off migration commands.

## General upgrade procedure

> **Take a backup before every upgrade.** Database migrations (OpenHEXA and
> Forgejo) cannot be rolled back: if an upgrade goes wrong, restoring a backup
> is the only way to return to the previous version.

```bash
sudo systemctl stop openhexa
# Back up the database, workspace files, Forgejo data and .env:
sudo /usr/share/openhexa/openhexa.sh -g backup
sudo apt update && sudo apt install --only-upgrade openhexa
# Pull the new app/frontend images (and any new possible images):
sudo /usr/share/openhexa/openhexa.sh -g update
# Apply Django migrations and bootstrap any new services:
sudo /usr/share/openhexa/openhexa.sh -g prepare
sudo systemctl start openhexa
```

The package post-install hook runs `update` and `prepare` automatically on a
**fresh** install. On an **upgrade** you should re-run them explicitly to
apply the Django migrations introduced since your installed version.

### Checking for new environment variables

New releases sometimes add environment variables. `update` runs an automatic
check and warns you when your `.env` is missing keys that exist in `.env.dist`.
You can run the check on demand:

```bash
# Report keys present in .env.dist but missing from your .env:
sudo /usr/share/openhexa/openhexa.sh -g env-check
# Or check an env file at a non-standard location:
sudo /usr/share/openhexa/openhexa.sh -g env-check /path/to/.env
```

---

## 5.26.1

Covers upgrades from 5.23.0 (includes 5.23.1, 5.24.x, 5.25.0, 5.26.x changes).

### New environment variables

Append the variables you are missing to your `.env` (the defaults in this list
match `.env.dist`).

```bash
# Comma-separated email domains that cannot get an account, on top of the
# built-in list of disposable email providers. Subdomains are blocked too.
SIGNUP_BLOCKED_EMAIL_DOMAINS=euploading.com
# Comma-separated email domains that are the only ones allowed to get an
# account (empty: all). Subdomains are allowed too. Also applies to invitations.
SIGNUP_ALLOWED_EMAIL_DOMAINS=

# Force superusers to set up two-factor authentication (codes are sent by
# email). Set to false if no email server is configured.
SUPERUSER_TWO_FACTOR_REQUIRED=true
```

The following optional variables are commented out in `.env.dist` because a
sensible default covers the common case. Uncomment them only when needed:

- `ENCRYPTION_KEY_FALLBACKS`: retired encryption keys for key rotation
  (`reencrypt_secrets` management command)
- `GIT_SERVER_ADMIN_TOKEN`: optional Forgejo API token, faster than password
  authentication

### Breaking changes

- **Superuser 2FA required** (5.26.0): superusers must set up two-factor
  authentication. Codes are sent by email: instances without an email server
  must set `SUPERUSER_TWO_FACTOR_REQUIRED=false` or superusers will be locked
  out after the upgrade.
- **Password login disabled when SSO is configured** (5.24.0): when
  `OIDC_PROVIDERS` is set, password login is now off by default. Set
  `PASSWORD_LOGIN_ENABLED=true` in your `.env` to keep both sign-in methods.
- **GraphQL authentication** (5.26.0): every root GraphQL field now requires
  login unless explicitly marked `@public`. API clients that relied on
  unauthenticated access will get errors.
- **Disposable email blocking** (5.26.0): invitations and sign-ups with
  disposable email addresses are blocked. Existing accounts are not affected.

### Manual steps

Run `openhexa.sh prepare` after upgrading to apply the Django migrations
introduced across the 5.24–5.26 series (workspace AI toggle, Google SSO,
Forgejo token auth, security events, encryption key rotation, public datasets,
workspace duplication, superuser 2FA, email domain allowlist/blocklist, HTTP
range requests).

## 5.22.2

Covers upgrades from 5.20.2 (includes 5.21.x and 5.22.x changes).

### New environment variables

Append the variables you are missing to your `.env` (the defaults in this list
match `.env.dist`).

```bash
# Serve files from the "public" root folder of opted-in workspaces without
# authentication. Off by default so existing buckets with a top-level "public"
# folder are never exposed without an explicit opt-in.
PUBLIC_FILES_ENABLED=false
```

### Removed environment variables

`ASSISTANT_MONTHLY_LIMIT` is no longer read by OpenHEXA: the AI assistant
budget is now managed per organization in the application. You can delete it
from your `.env`; leaving it in place is harmless.

### Forgejo 15 (LTS)

The bundled Forgejo Git server moves from 14.0.5 (end of life) to 15.0.12
(LTS). Forgejo migrates its database on first start and **cannot be
downgraded** afterwards: going back means restoring `FORGEJO_STORAGE_LOCATION`
from a backup. Take one before upgrading, while OpenHEXA is stopped:

```bash
sudo systemctl stop openhexa
sudo /usr/share/openhexa/openhexa.sh -g backup
# or, without a configured backup location:
sudo cp -a "$FORGEJO_STORAGE_LOCATION" "$FORGEJO_STORAGE_LOCATION-pre-15"
```

No configuration change is needed. Anyone signed in to the Forgejo web UI
(port `FORGEJO_PORT`) has to sign in again.

### Manual steps

Run `openhexa.sh prepare` after upgrading to apply the Django migrations
introduced across the 5.21–5.22 series (dataset public slugs and visibility,
saved query parameters and public visibility, public workspace files, pipeline
profiling, invitation language, MCP organization connections).

## 5.20.2

Covers upgrades from 5.18.0 (includes 5.19.x and 5.20.x changes).

### New environment variables

None.

### Manual steps

Run `openhexa.sh prepare` after upgrading: besides the Django migrations
introduced across the 5.19–5.20 series (saved queries versioning, pipeline
DAG, workspace copier database copying, webapps scopes, MCP granular
permissions), it runs the new `backfill_saved_query_repositories` command,
which creates a git repository for each existing saved query and commits its
current SQL as the first version. The command is idempotent; queries it misses
get their repository on their next edit.

### New services

Two app containers now start by default, nothing to configure:

- `dataset_worker`: generates dataset file previews and column metadata. It
  was missing from this packaging, so previews stayed on "Processing". The
  backlog of earlier uploads is processed on first start.
- `workspace_copy_worker`: runs workspace copies queued from the Django admin
  (async since 5.20.0).

## 5.17.0

Covers upgrades from 5.12.0 (includes 5.13.x, 5.14.0, 5.15.0, 5.16.x changes).

### New environment variables

None.

### Manual steps

Run `openhexa.sh prepare` after upgrading to apply the Django migrations
introduced across the 5.13–5.17 series (Data Studio saved queries, query
logging, workspace tags, workspace identity tokens).

## 5.12.0

Covers upgrades from 5.10.1 (includes the 5.11.0 and 5.11.1 changes).

### New environment variables

Append the variables you are missing to your `.env` (the defaults in this list
match `.env.dist`).

```bash
# Git proxy (since 5.11.0): non-admin service account the proxy forwards git
# traffic as. Set the password yourself on upgrade (setup.sh only generates
# it on fresh installs); `prepare` syncs the Forgejo account to this value.
GIT_PROXY_USERNAME=openhexa-proxy
GIT_PROXY_PASSWORD=something-secure   # set this yourself on upgrade

# Public URL where git clients reach the git proxy; shown to users as the
# repository clone URL. Point it at this host's port 3200 (GIT_PROXY_PORT),
# or at your reverse proxy if you put one in front.
GIT_PUBLIC_URL=http://localhost:3200

# Enable object versioning on newly created buckets (gcp and s3 storage
# backends; ignored elsewhere).
WORKSPACE_BUCKET_VERSIONING_ENABLED=true

# Hard ceiling on the number of rows the executeSQL API query can return.
WORKSPACE_DATABASE_QUERY_MAX_ROWS=100000

# Keep false on local hostings: organizations configure their own AI
# provider, model and API key in the application.
ASSISTANT_MANAGED=false
```

### Breaking changes

- A new **`git_proxy` service** (image `nginx:alpine`) is part of the stack.
  It exposes the Forgejo Git server to git clients (clone, pull, push of
  static webapp repositories) on host port `3200` (override with
  `GIT_PROXY_PORT`), authenticating users against OpenHEXA OAuth. It starts
  automatically with the other services; make sure host port `3200` is free.

### Manual steps

Run `openhexa.sh prepare` after upgrading: besides the Django migrations
(Data Studio, workspace duplication, organization-level AI settings), it runs
the new `sync_git_repositories` command, which provisions the git proxy
service account in Forgejo (password synced to `GIT_PROXY_PASSWORD`) and
backfills branch protection and proxy write access on existing webapp
repositories.

## 5.x

OpenHEXA 5.x introduces Forgejo as a hard dependency (it backs the Static Webapps feature).

### New environment variables

Append the variables you are missing to your `.env` (the defaults in this list match
`.env.dist`).

```bash
# Forgejo Git server (required since 5.0.0, backs Static Webapps)
GIT_SERVER_ADMIN_USERNAME=openhexa-admin
GIT_SERVER_ADMIN_PASSWORD=something-secure   # set this yourself on upgrade

# Absolute path to the directory where Forgejo persists its data
# (SQLite metadata DB, git repositories, attachments, app.ini, ...).
FORGEJO_STORAGE_LOCATION=$FORGEJO_STORAGE_LOCATION

# Static Webapps
# Parent domain to serve webapps from a subdomain; leave empty to disable.
WEBAPPS_DOMAIN=
# Comma-separated custom domains attached to public webapps.
ADDITIONAL_ALLOWED_HOSTS=

# Workspace storage: new S3 backend (optional)
# IAM role to assume for short-lived notebook credentials.
WORKSPACE_STORAGE_BACKEND_AWS_ROLE_ARN=

# Datasets: max files snapshotted per dataset version (previews)
WORKSPACE_DATASETS_FILE_SNAPSHOT_SIZE=50

# Optional Pydantic Logfire integration for AI agent observability
LOGFIRE_SEND_TO_LOGFIRE=false

# OAuth2
OAUTH2_ACCESS_TOKEN_EXPIRE_SECONDS=3600
# Comma-separated hosts allowed as OAuth2 redirect URIs.
OAUTH2_ALLOWED_REDIRECT_URI_HOSTS=

# Allow users to sign up without an invitation
ALLOW_SELF_REGISTRATION=false
```

### Breaking changes

- **Forgejo Git server** is now required. The package ships a `forgejo`
  service (image `codeberg.org/forgejo/forgejo:14`) backed by the
  `forgejo_data` volume, listening on host port `3100`. The Django backend
  reaches it over the internal Docker network at `http://forgejo:3000` (set in
  `compose.yml`, no configuration needed).
- **App service command** changed from `manage runserver` to `start`
  (gunicorn + `UvicornWorkerNoLifespan`). Required for Server Sent Events.
  details and the AI agent loop.
- **Backup/restore layout** changed: data is split into
  `<LOCATION>/workspaces` and `<LOCATION>/forgejo`, and backups now also
  capture `FORGEJO_STORAGE_LOCATION` and a snapshot of `.env`. Pre-upgrade
  backups remain readable by pointing `duplicity restore` at the old path; new
  backups start a fresh full at the new sub-prefix. See the
  [Backup section in the README](./README.md#backup) for the legacy-restore
  procedure.

### Manual steps

Run `openhexa.sh prepare` after upgrading to apply the Django migrations
introduced across the 5.x series (custom webapp domains, AI agent tables,
scheduled-run version selection, read-only table protection) and to bootstrap
the Forgejo admin user.
