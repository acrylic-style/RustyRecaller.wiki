# Development

The repository uses an npm workspace for TypeScript applications and a Cargo workspace for Rust crates. The desktop UI and sync API use Node.js; the Windows collector and Tauri shell are Rust.

## Repository layout

| Path | Responsibility |
| --- | --- |
| `desktop-app/` | Tauri app, React UI, TypeScript history, encryption, sync, and summary logic. |
| `desktop-app/src-tauri/` | Rust Tauri shell, local SQLite access, OS credential storage, lifecycle, and Windows collector sidecar integration. |
| `agent/` | Rust headless collector and Linux CLI. |
| `core/` | Shared Rust code. |
| `extensions/vscode/` | VS Code workspace/file tracking extension. |
| `sync-api/` | Hono API, PostgreSQL migrations, Node.js and Cloudflare Worker entry points. |
| `compose.yaml`, `compose.dev.yaml` | Published-image stack and separate local-source development stack. |

Root npm workspaces are `sync-api`, `desktop-app`, and `extensions/vscode`. Cargo workspace members are `agent`, `core`, and `desktop-app/src-tauri`.

## Windows desktop development

Install Rust, Node.js 24, Git, and the Tauri 2 Windows prerequisites (MSVC and WebView2). From the repository root:

```sh
npm ci
npm run build -w extensions/vscode
npm run tauri -w desktop-app -- dev
```

Build a Windows installer with:

```sh
npm run tauri -w desktop-app -- build
```

The Tauri build bundles the collector sidecar for the same target as the desktop app. To launch the extension in an Extension Development Host, use `code --extensionDevelopmentPath="$PWD/extensions/vscode"`.

For two-device acceptance and installer workflow checks, see `desktop-app/README.md` in the source repository.

## API development and validation

Start the development API and PostgreSQL stack with `docker compose --env-file .env -f compose.dev.yaml up --build -d --wait`; see [Sync API and self-hosting](Sync-API) for secret initialization and environment variables. The API is available at `http://localhost:3001` by default.

Useful workspace commands include:

```sh
npm run check -w sync-api
npm run worker:dev -w sync-api
npm run worker:build -w sync-api
npm run migrate -w sync-api
SYNC_TEST_URL=http://127.0.0.1:3001 npm run verify:sync -w sync-api
npm run build -w extensions/vscode
```

Use a dedicated database for the sync integration test: it creates and removes an account while checking encrypted sync, event deletion, and device revocation.

## Linux CLI

Build the standalone Linux CLI from Linux with Node.js 26 or later:

```sh
npm ci
npm run recall:build
```

The standalone build does not require Node.js on its target machine. Source-based CLI use is documented in [Linux shell collection CLI](Linux-CLI).
