# Sync API and self-hosting

The sync API is a Hono/TypeScript service with PostgreSQL storage. It provides OPAQUE-based authentication, device authorization, encrypted event synchronization, optional AI summaries, and account management. Self-hosting does not require a RustyRecaller SaaS account.

## Run with Docker Compose

From the repository root, initialize `.env` and start the published distribution stack:

```sh
npm ci
npm run env:init
docker compose up -d --wait
curl -fsS http://localhost:3000/health
```

The initializer creates required secrets and leaves an existing `.env` unchanged. Preserve `OPAQUE_SERVER_SETUP` and `CURSOR_SECRET` across restarts; changing the OPAQUE setup invalidates existing logins. `POSTGRES_PASSWORD` is used to construct the Compose database URL. Review `.env.example` for the available variables.

To build the API from local source, use the separate development stack:

```sh
docker compose --env-file .env -f compose.dev.yaml up --build -d --wait
curl -fsS http://localhost:3001/health
```

The distribution stack uses `API_PORT` (default 3000) and `SYNC_API_IMAGE`. The development stack uses `DEV_API_PORT` (default 3001). Use an HTTPS reverse proxy when connecting from another device; direct HTTP is suitable only for local testing.

`HISTORY_RETENTION_DAYS=0` disables expiration (the default in the example configuration); a positive value expires synced events after that many days from first receipt. Expiration deletes server ciphertext but does not remove copies already downloaded to devices. Set `BACKUP_RETENTION_DAYS` to the actual backup retention duration so the account deletion screen can display it.

## Built-in AI (optional)

The built-in provider is enabled only when both `OPENAI_API_KEY` and `AI_MODEL` are configured. With the distribution Compose stack, the optional AI profile runs Ollama:

```sh
docker compose --profile ai up -d --wait
docker compose exec ollama ollama pull qwen2.5:3b
```

In the desktop app select **On-device model**, set the API base URL to `http://localhost:11434/v1`, and set the model to `qwen2.5:3b`. This option is local inference; requests are made directly from the desktop app to the localhost model endpoint.

For the built-in provider, the API forwards confirmed aggregate input to OpenAI's Chat Completions API with `store: false`. Provider abuse-monitoring retention may apply. The app preview identifies the provider and links its data policy. See [Architecture and data](Architecture#ai-summary-data).

## Cloudflare Workers

The Worker deployment uses Hyperdrive to reach external PostgreSQL. Configure the Hyperdrive binding ID in `sync-api/wrangler.jsonc`, provision the database, and disable query caching so sync changes and device revocation take effect immediately. Run migrations and build the Worker:

```sh
npm ci
export DATABASE_URL='postgres://user:password@database.example.com:5432/rustyrecaller?sslmode=require'
npm run migrate -w sync-api
npm run worker:build -w sync-api
```

Configure `CURSOR_SECRET` and `OPAQUE_SERVER_SETUP` as Worker secrets. Set `AI_MODEL` as a variable and `OPENAI_API_KEY` as a secret if enabling standard AI. `HISTORY_RETENTION_DAYS` overrides the Worker default of 1,095 days.

For local Wrangler development, put development secrets in `sync-api/.dev.vars`, set `CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_HYPERDRIVE` to the local database connection string, and run:

```sh
npm run worker:dev -w sync-api
```

For Compose PostgreSQL connected to Hyperdrive, the repository README documents a TLS overlay using `compose.tls.yaml`, host certificates, and matching Hyperdrive TLS verification settings. Follow that procedure rather than exposing an unsecured database connection.

## HTTP API overview

- `GET /health` — health check.
- `/v1/auth/*` — registration, login, reauthentication, device operations, and deletion policy.
- `GET /v1/sync/changes?cursor=…&limit=…` — retrieve ordered changes after an opaque account-bound cursor; omit the cursor for the initial page.
- `POST /v1/sync/changes` — upload additions and deletions. Requests support up to 200 operations and 1 MiB.
- `/v1/ai/*` — available only when standard AI is configured.

Sync writes are committed atomically. Operation IDs make retries idempotent; reuse with different content conflicts. Deletions are distributed as markers so retrying an old addition cannot restore a deleted event. Clients encrypt event bodies before upload; the server stores ciphertext and operational account/device/sync metadata.

Authenticated device operations include `GET /v1/auth/devices`, which lists active devices with ID, creation time, current-device status, and an optional encrypted label, and `POST /v1/auth/devices/current/label`, which updates the authenticated device's encrypted label. Labels are encrypted by the desktop client with the account history key; the API stores and returns only ciphertext. Device revocation is available through `/v1/auth/devices/:id/revoke`.

The device-label migration adds the `encrypted_label` column. Node.js runs migrations at startup; for Workers, apply migrations before deploying code that uses device labels:

```sh
npm run migrate -w sync-api
```

## Request diagnostics and logs

API responses include an `X-Request-Id` header. A valid UUID supplied by a client is retained; otherwise the API generates an ID. Desktop and Linux CLI sync errors may include this ID—use it to correlate a client report with API logs. API request logs include the ID, method, matched route, status, and duration; unhandled errors log the ID and a sanitized error code. Successful health checks are not logged by the request middleware.

Sync upload logs also record when a request is waiting for the per-account database lock, when the lock is acquired, and when the upload commits. These entries include the request ID, operation count, and relevant elapsed time, not request bodies or ciphertext. Logs are JSON records; avoid adding credentials or other sensitive information when sharing diagnostic output.

## Verification and operations

Run the sync integration test against a dedicated test database and a running API (or Worker):

```sh
SYNC_TEST_URL=http://127.0.0.1:3001 npm run verify:sync -w sync-api
```

Node.js retention and expired-login-challenge cleanup run periodically. Review the repository README for PostgreSQL backup, restore, rollback-protection, and built-in AI troubleshooting procedures before operating a production deployment.