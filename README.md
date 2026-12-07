# Malan Authentication Service

Malan is a basic authentication service that you can drop into your microservice ecosystem, or even use as a base for a new Phoenix project.

## Use Malan

### API Documentation

API documentation is available in [`API_DOCUMENTATION.md`](./API_DOCUMENTATION.md) with a concise map in [`API.md`](./API.md).

To upgrade Swagger UI docs: bump `swagger-ui-dist` in `assets/package.json`, run `cd assets && npm install`, then `./scripts/sync-swagger-ui.sh` (or `mix assets.deploy`, which calls it), and start the app and visit `/docs`.

### Basic endpoints you'll use

If using Malan as an authentication service, the most common endpoints are:

1. Create a user: `POST /api/users`
1. Login (get an auth token): `POST /api/sessions`
1. Current user details: `GET /api/users/current`
1. Token status: `GET /api/users/whoami`

### Structuring your app with Malan

There are a couple of different ways to structure your application.  One way to structure your app around Malan is to outsource your user and session model to Malan.  Malan allows you to set an arbitrary JSON blob (called `custom_attrs`) on each user, so you can pack a decent amount of info in there.  The user's API token can be stored in session storage and you can easily use just the token to retrieve the relevant user from Malan.  If the token is expired, revoked, or otherwise invalid then no user will be returned so you can trigger a new login page.

Another common option is to maintain a minimal User table in your app that contains the user's malan ID.  If you have a number of things you want to store then this may be a better approach than jamming everything into `custom_attrs`.

## Run Malan

If you have a clone of this repo, you can start Malan easily using Docker Compose (this builds the image from the local source):

```bash
docker compose up
```

### Adding Malan service to an eco-system

If you are adding Malan to your current application, you can make use of [the example docker-compose file](./docker-compose-example.yml). You will need to add Malan and a Postgres service for Malan to use as its data store.

```yaml
version: "3.9"
services:
  postgres:
    # postgres:18+ images mount the volume at /var/lib/postgresql (the
    # cluster lives in <volume>/18/docker). A volume initialized by an
    # older major version cannot be reused.
    image: 'docker.io/postgres:18.3-alpine'
    volumes:
      - 'pgdata:/var/lib/postgresql'  # Use a docker volume for the database files
    environment:
      POSTGRES_USER: 'postgres'
      POSTGRES_PASSWORD: 'postgres'

  malan:
    image: 'docker.io/freedomben/malan:latest'
    ports:
      - "4000:4000"
    environment:
      DB_INIT: 'Yes'
      DB_USERNAME: 'postgres'
      DB_PASSWORD: 'postgres'
      DB_HOSTNAME: 'postgres'
      BIND_ADDR: '0.0.0.0'
    depends_on:
      - 'postgres'

volumes:
  pgdata:
```

### Setting up a local development environment

You'll need to:

#### 1. Install Elixir (and Erlang)

Setup instructions vary by platform.

Fedora, CentOS, or RHEL:

```bash
dnf install -y elixir
```

Ubuntu:

```bash
apt install -y elixir
```

macOS:

```bash
brew install elixir
```

#### 2. Bootstrap build tools

```bash
mix local.hex --force
mix local.rebar --force
# Optional: install the Phoenix project generator that matches mix.exs (phoenix ~> 1.8)
mix archive.install hex phx_new
```

#### 3. Clone this repo

```bash
git clone git@github.com:FreedomBen/malan.git
cd malan
```

#### 4. Start Postgres

Use `docker compose up postgres` or run `scripts/start-postgres.sh` for a quick local instance. The default creds are `postgres/postgres` on host `localhost` unless you override env vars.

#### 5. Install deps, migrate, and seed

```bash
mix setup
```

This alias runs `deps.get`, creates the DB, runs migrations, and seeds baseline data. Rerun it whenever dependencies change.

#### 6. Start the Phoenix server

```bash
mix phx.server
```

Use `iex -S mix phx.server` for an interactive shell or `mix phx.server --no-halt` inside containers.

### Basic development operations

- `mix setup` installs Mix deps and npm deps, creates the dev database, and seeds baseline data. Run it any time dependencies change.
- `mix phx.server` (or `iex -S mix phx.server` if you want an IEx shell) boots the Phoenix app locally on `http://localhost:4000`. Use `mix phx.server --no-halt` when running inside containers.
- `mix test` executes the full Elixir test suite. Target a single file with `mix test test/malan/accounts_test.exs` or a specific test using the `:line` option, e.g. `mix test test/malan/accounts_test.exs:42`.
- `mix credo --strict` enforces the formatting and lint rules used in CI; run it before opening a PR to catch style issues early.
- `mix assets.deploy` compiles and digests static assets when you need a production-ready build (the command outputs to `priv/static`).

## Malan API

The Malan API is a REST interface; see [`API_DOCUMENTATION.md`](./API_DOCUMENTATION.md) for full payloads and [`API.md`](./API.md) for a quick map of routes. Some deployments enforce Terms of Service and Privacy Policy acceptance (HTTP 461/462 if missing); you can opt in by setting `accept_tos` / `accept_privacy_policy` on the user record.

Malan supports TOTP-based (RFC 6238) multi-factor authentication. Users can enroll under `/api/users/:user_id/totp` (enroll → confirm with an authenticator code → receive ten single-use backup codes), after which `POST /api/sessions` requires a `totp_code` — either a current authenticator code or a backup code — and returns a machine-readable 403 (`mfa_required` / `invalid_mfa_code` body flags) otherwise. Every state-changing MFA endpoint re-requires the account password so a stolen bearer token cannot change MFA state, code guessing is rate limited per user (`TOTP_VERIFY_*`), and admins have a recovery path (`DELETE /api/admin/users/:id/totp`) for users who lose both their authenticator and backup codes. Session payloads and `whoami` carry an `authenticated_by` field (`password`, `password+totp`, or `password+backup_code`) recording whether each session's login passed MFA. TOTP secrets are encrypted at rest under a dedicated rotatable keyring supplied via `TOTP_ENCRYPTION_KEYS` (required in prod; see [TOTP encryption keys](#totp-encryption-keys)), and the authenticator-app issuer label is set per environment with `TOTP_ISSUER`.

If your client will be in TypeScript, you can also consider using [libmalan](https://github.com/FreedomBen/libmalan), a simple utility package that provides TypeScript methods.

## CI/CD and Deployment

CI/CD is handled by GitHub Actions in `.github/workflows/build-test-deploy.yaml` and the helper scripts under `scripts/`:

- Staging: every push/merge to `main` builds, tests, publishes, and deploys to staging automatically.
- Production: push a tag (e.g., `prod-$(date '+%Y-%m-%d-%H-%M-%S')`) to trigger a production deploy.
- Build/publish/deploy logic lives in `scripts/build-release.sh`, `scripts/push-release.sh`, and `scripts/deploy-release.sh`.
- Image scan: after each build, the `scan` job runs [Trivy](https://trivy.dev) on the pushed production image and uploads the fixable CRITICAL and HIGH findings to the repository's code scanning alerts. It is report-only: findings never fail the job, and no deploy waits for it.
- The production image (built from `Dockerfile.prod`) is a multi-stage `mix release` — the runtime stage carries no `mix`, no compilers, and no source. Run release tasks with `/app/bin/malan eval "Malan.Release.migrate()"` (or `Malan.Release.create_and_migrate()`, `Malan.Release.setup()`, `Malan.Release.reencrypt_totp_secrets()`), and connect a remote IEx with `/app/bin/malan remote`. The dev image (`Dockerfile`) still runs `mix phx.server` directly.

### TOTP encryption keys

TOTP secrets are encrypted at rest under a keyring supplied via the
`TOTP_ENCRYPTION_KEYS` environment variable, formatted as
`<key_id>:<base64-32-byte-key>[,<key_id>:<base64-32-byte-key>,...]`. The
**first** entry encrypts new secrets; every entry can decrypt (each database row
records the `key_id` that encrypted it). In prod it is required at boot for both
the web pods (`malan-deploy-secrets`) and the migrate Job
(`malan-migration-secrets`) — `config/runtime.exs` refuses to start without it.
Generate an entry with:

```sh
# Key ID here is '1'.  It must be unique so best practice is to always increment
# the ID when adding a new entry
elixir -e 'IO.puts("1:" <> Base.encode64(:crypto.strong_rand_bytes(32)))'
```

To rotate: prepend a new entry using the next unused `key_id` (keep the old
entry in the list), deploy, run
`/app/bin/malan eval "Malan.Release.reencrypt_totp_secrets()"`, and remove the
old entry only after it reports `failed: 0`. Never reuse a retired `key_id` with
different key material. The full procedure is documented on
`Malan.Accounts.reencrypt_totp_secrets/0`.

### Configuring PostgreSQL users

The web application runs as a non-privileged role that cannot run DDL, and the
migrations run as a privileged role that can.

| Role          | Privileges           | Used by                                           |
| ------------- | -------------------- | ---------------------|
| `malan_owner` | DDL, owns the schema | The migrate Job only |
| `malan_app`   | DML only             | The web pods         |

`malan_app` gets its DML through membership in PostgreSQL's `pg_read_all_data` and
`pg_write_all_data` predefined roles rather than through per-table `GRANT`s.  These
are evaluated at query time, so **tables added by a later migration are covered
automatically** — no follow-up grant, and no `ALTER DEFAULT PRIVILEGES` to maintain.
`malan_app` is still refused `CREATE` on schema `public`, so it cannot run DDL.
(Sequences work because `pg_write_all_data` confers `UPDATE`, which is what
`nextval()` requires.)

For a self-managed or local Postgres, the equivalent setup is:

```SQL
CREATE ROLE malan_app WITH LOGIN PASSWORD '<somepassword>';
GRANT CONNECT ON DATABASE malan_prod TO malan_app;
GRANT pg_read_all_data, pg_write_all_data TO malan_app;

-- PostgreSQL 15+ no longer grants CREATE on schema public to all roles.
-- If your migration role is not a superuser and not the database owner,
-- grant it explicitly:
-- GRANT CREATE, USAGE ON SCHEMA public TO malan_owner;
```

Note `pg_read_all_data` / `pg_write_all_data` require PostgreSQL 14+.  On older
versions, grant DML per-table and set `ALTER DEFAULT PRIVILEGES FOR ROLE malan_owner`
so that future tables are covered.

## Helpful links regarding Phoenix

  * Official website: https://www.phoenixframework.org/
  * Guides: https://hexdocs.pm/phoenix/overview.html
  * Docs: https://hexdocs.pm/phoenix
  * Forum: https://elixirforum.com/c/phoenix-forum
  * Source: https://github.com/phoenixframework/phoenix


## Audit Logs

Many actions are logged in the audit log.  Whether the action result is success or failure, it is logged.  The data that is sent as part of the request is recorded for later analysis.

Here is a (non comprehensive) list of actions logged:

* Creating a user.  Includes the original creation data except password
* Updating a user.  Includes the changed data
* Locking a user
* Unlocking a user
* Deleting a user
* Requesting a password reset token
* Using a password reset token
* Changing a user password
* Creating a session (aka "logging in")
* Deleting a session (aka "logging out")
* Extending a session

Logs are exposed over the API (`/api/logs` for users, `/api/admin/logs*` for admins). You can also query them directly from the database via `iex` or `psql` if you need ad-hoc analysis (examples below).

NOTE:  In order to optimize the logs table for _writes_, the indexes are minimal.  This means there is a long and beefy table scan for querying.  Keep this in mind if you have a large production table!

### Using psql

1.  Get a shell in a running container.  If using Kubernetes, you can use `kubectl exec`.  Substitute the pod name for a current pod in your environment.  You can list them with `kubectl -n malan-staging get pods`

  ```bash
  $ kubectl -n malan-staging exec -it <valid-pod-name> -- bash
  ```

2.  Start a `psql` shell.  There is a convenient alias in the bashrc already that you can use to connect to the database for that pod:

  ``` bash
  $ psql-malan
  ```

3.  Run your queries.  There are some examples in the next section:

#### Postgres example queries:

Get entire log history for a user with ID `ffa9c147-900b-4813-b738-9b924237fdc7` (Note this could be huge!  Use caution in production)

```SQL
SELECT *
FROM logs
WHERE user_id = 'ffa9c147-900b-4813-b738-9b924237fdc7'
ORDER BY logs.inserted_at DESC;
```

Get 10 most recent logs for a user with ID `ffa9c147-900b-4813-b738-9b924237fdc7`

```SQL
SELECT *
FROM logs
WHERE user_id = 'ffa9c147-900b-4813-b738-9b924237fdc7'
ORDER BY logs.inserted_at DESC
LIMIT 10;
```

Get 10 most recent logs for a user with email address `hello@example.com`

```SQL
SELECT logs.*
FROM logs
JOIN users ON logs.user_id = users.id
WHERE users.email = 'hello@example.com'
ORDER BY logs.inserted_at DESC
LIMIT 10;
```

Get the 10 most recent logs for user with ID `ef886248-32b9-48c1-bd4d-303c1cda1f94` that were "Unauthorized login attempt":

```SQL
SELECT *
FROM logs
WHERE user_id = 'ef886248-32b9-48c1-bd4d-303c1cda1f94'
  AND what LIKE '%Unauthorized%'
ORDER BY inserted_at DESC
LIMIT 10;
```

Get the 10 most recent logs for user email `hello@example.com` that were "Unauthorized login attempt":

```SQL
SELECT logs.*
FROM logs
JOIN users ON logs.user_id = users.id
WHERE users.email = 'hello@example.com'
  AND logs.what LIKE '%Unauthorized%'
ORDER BY logs.inserted_at DESC
LIMIT 10;
```

## Frequently Asked Questions (FAQs)

### 1.  Where does the name "malan" come from?

It's an extremely nerdy name based [on a character from the Stormlight Archive series](https://coppermind.net/wiki/Malan) by Brandon Sanderson.
