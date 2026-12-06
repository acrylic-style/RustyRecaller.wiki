# Architecture and data

## Components and event flow

- **Desktop app (`desktop-app/`)** — Tauri 2 shell, Rust persistence and lifecycle, React/TypeScript UI, local history, encryption, sync, and summaries.
- **Collector (`agent/`)** — Rust sidecar. Windows collects foreground activity and receives IDE workspace updates; Git discovery and collection are handled from enabled VS Code workspaces.
- **VS Code extension (`extensions/vscode/`)** — sends enabled local workspace folders and active-file paths to the Windows collector.
- **Linux CLI (`agent/cli/`)** — registers a headless Linux device, encrypts allowed shell-command events, queues them locally, and syncs them.
- **Sync API (`sync-api/`)** — Hono/TypeScript service for authentication, device authorization, ciphertext sync, account operations, optional server-side AI proxy, and PostgreSQL migrations.
- **Core (`core/`)** — shared Rust types and behavior.

On Windows, the desktop app launches the collector sidecar. It stores collected events locally in SQLite, encrypts event bodies, and sends queued encrypted operations to the API. Other devices retrieve ordered changes and decrypt them locally. Offline events can be uploaded later. The server assigns account change order, and cursors allow clients to continue downloading from their last committed page.

An event has `schemaVersion`, `eventId`, `type`, and `occurredAt`, with type-specific `payload`; new event bodies include `deviceId`. Times are stored in UTC and shown using local dates. The event schema version is distinct from the HTTP API's `/v1` protocol version. Clients retain unsupported event versions as ciphertext while continuing sync.

## Encryption and account security

The desktop client combines the user's password and Secret Key into an OPAQUE input using HMAC-SHA-256. The Secret Key is a client-generated 32-byte random value and remains off the server. OPAQUE derives an export key; HKDF-SHA-256 derives an AES-256-GCM key that wraps a random 32-byte history key. The client uses that history key to encrypt event bodies, collection settings, and saved summaries before local persistence or sync.

Device labels are also encrypted on the desktop with the history key, using device-specific authenticated encryption context. The desktop client uses the Windows `COMPUTERNAME` value when available, trims it, and limits it to 255 characters. It decrypts labels locally for device lists and history filters; the sync API stores and returns only encrypted labels. If a label is unavailable or cannot be decrypted, the UI falls back to the device ID. Existing devices acquire a label when an updated client publishes one.

The server stores OPAQUE registration data, the encrypted history key, device credentials, encrypted events, change cursors, and operational metadata. It does not receive plaintext history events or the Secret Key. It can observe request timing and transfer sizes. Authenticated device credentials are revocable; revocation blocks future sync but cannot erase data already downloaded to a device.

The desktop stores session credentials in the OS credential store and history in SQLite. Sign-out stops collection and sync, attempts to finish in-flight work, and deletes local history and associated data. Unsynced changes can be lost. The Linux CLI instead stores its vault and event queue under its XDG state directory, protects credentials with a passphrase-derived AES-256-GCM key, and requires restrictive user-only directory permissions.

## Collection boundaries

- Foreground collection records app name and usage intervals. Titles are allowlisted by default, can be collected for all apps, or disabled. Measurement stops while locked or AFK; idle threshold defaults to five minutes.
- IDE events contain relative paths and workspace names, never file contents. VS Code tracking is Windows-only, requires a trusted workspace and explicit enablement.
- Git collection applies to local repositories discovered from enabled VS Code workspaces. It records branch switches, branch-active intervals, commit times, changed relative paths, and added/deleted line counts. Branch intervals are periodically split and closed when the branch changes, collection becomes inactive, or the workspace is no longer tracked. Detached HEAD is represented as a branch state. Git does not collect patches or file contents.
- When Git collection is enabled, the collector also records `ide.repository_interval` events for the repository and branch of the active editor in a focused local VS Code window. The extension refreshes this context about every five seconds. These intervals are separate from repository branch-active intervals and end when the relevant foreground/editor context is no longer observed or collection stops. Remote workspaces do not supply repository intervals.
- Shell events contain command name, duration, and exit code only. Arguments, environment variables, and standard input/output are excluded. Unsafe-to-identify interactive shell commands are skipped.

## Local screenshots

On Windows, screenshot capture is optional and off by default. When enabled, the collector attempts captures of configured executable names in the foreground, initially and at most once per minute while active. The app stores the image and app name locally, encrypted with the history key; these captures are not history events and are not synced or sent to AI features. Users can preview and delete them separately from synced event history. Sign-out removes the local screenshot data.

## Sync behavior

`POST /v1/sync/changes` accepts additions and deletions in batches of up to 200 operations and 1 MiB. A successful batch is committed atomically. Operation IDs make identical retries idempotent; reusing an ID with different content conflicts. Deletion markers prevent an old queued add from restoring a deleted event. Downloads return ordered pages and an opaque cursor bound to the account. The desktop applies a page and its cursor together in local storage.

Server retention expiration removes event ciphertext while preserving a distinct expiration marker; downloaded local history remains. Explicit user deletion propagates to syncing devices. Self-hosted retention defaults to indefinite; deployment configuration can set an expiration period.

## Local MCP access

When the desktop user enables MCP, the app exposes the history currently loaded in its timeline through a loopback HTTP server. The server is disabled by default, uses a generated bearer token and port for each activation, and stops when disabled, on sign-out, or on quit. The MCP client receives decrypted activity data from the desktop rather than from the sync API. Shared details include timestamps, event types, and selected activity fields; titles and file paths are excluded unless the user opts in when enabling MCP. Keep the bearer token private: any client with it can read the exposed history, and that client may forward results to an external AI provider. MCP offers read-only tools to count events by type and search recent history; it does not modify the event store.

## AI summary data

Summary input is decrypted and aggregated on the device for the selected period. The user reviews the preview and chooses whether to include titles/paths before submission. The sync service does not retrieve history for a summary.

- **Built-in provider:** the device sends confirmed aggregates to its configured RustyRecaller server; the server forwards them to OpenAI's Chat Completions API. The API uses `store: false`, does not persist summary inputs or outputs, and returns the result. Provider retention terms can still apply.
- **Bring your own key:** the desktop sends directly to the chosen API endpoint; the key is kept in the OS credential store.
- **On-device model:** the desktop sends directly to a loopback endpoint.

Summary results can be encrypted and saved locally. Names/paths may be sent only when the user enables them and confirms the preview. The summary provider cannot silently retrieve history from the sync database.