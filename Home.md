# RustyRecaller

RustyRecaller records selected development activity locally, encrypts event history on the device, and can sync it between registered devices. Its desktop history view supports local search, date and event-facet filtering, timelines, bulk deletion, and AI-generated summaries. Windows is the primary desktop collection platform; a Linux CLI supports shell-command collection on headless hosts.

## Wiki pages

- [Desktop app](Desktop-App) — sign-in, collection settings, history, summaries, and account management.
- [Sync API and self-hosting](Sync-API) — run the API with Docker Compose or deploy it to Cloudflare Workers.
- [Linux CLI](Linux-CLI) — record commands directly or through Bash/zsh hooks, and sync from a headless host.
- [VS Code extension](VS-Code-Extension) — enable workspace file and local Git tracking on Windows, including file tracking for Remote SSH workspaces.
- [Architecture and data](Architecture) — repository components, event flow, encryption, and data boundaries.
- [Development](Development) — workspace layout and build commands.

## Quick start

For a self-hosted API, initialize its secrets and start the Compose stack from the repository root:

```sh
npm ci
npm run env:init
docker compose up -d --wait
curl -fsS http://localhost:3000/health
```

Enter the API URL on the desktop sign-in screen. The app permits plain HTTP only for localhost; remote connections require HTTPS. See [Sync API and self-hosting](Sync-API) for configuration and deployment details.

To build and run the Windows desktop app from source, install Rust, Node.js 24, Git, and the Tauri 2 Windows prerequisites, then run:

```sh
npm ci
npm run build -w extensions/vscode
npm run tauri -w desktop-app -- dev
```

See [Development](Development) for production builds and platform scope.

## What it collects

- **Foreground apps:** app names and usage intervals. Window titles can be restricted to an app allowlist, enabled for all apps, or disabled. The default is allowlist-only.
- **VS Code:** active file paths relative to an enabled workspace; local workspaces can include repository and branch metadata when Git collection is enabled. A separate Active Git Repository timeline lane records the repository and branch in the active editor while a local VS Code window is focused. File contents are not collected. Trusted Remote SSH workspaces can send file paths but do not provide remote Git tracking.
- **Git:** branch switches, branch-active intervals, commit times, changed paths, and added/deleted line counts from enabled local workspaces; patches and file contents are not collected.
- **Local screenshots:** optional Windows captures of configured foreground apps, stored encrypted on this device and not synced.
- **Linux shell:** names, durations, and exit codes for allowed commands captured through the CLI. Arguments, environment variables, and standard input/output are not collected.

Collection can be paused. Windows collection also pauses while the screen is locked or the user is AFK. Read [Architecture and data](Architecture) for data flow and encryption boundaries.