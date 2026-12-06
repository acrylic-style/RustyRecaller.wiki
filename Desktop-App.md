# Desktop app

The desktop app is built with Tauri, Rust, React, and TypeScript. It provides sign-in, local history, collection controls, sync, summaries, and account/device management. Windows is the supported foreground-collection platform; the collection command reports an error on other platforms.

## Sign in or create an account

On the sign-in screen, enter a sync server URL, handle, password, and Secret Key. Use an HTTPS URL except for localhost, where HTTP is allowed. Handles contain one to 32 lowercase letters, digits, or underscores (`[a-z0-9_]{1,32}`).

When creating an account, the app generates a Secret Key and requires confirmation that it has been saved. The Secret Key cannot be reissued. A new device needs the same handle, password, and Secret Key to unlock synced history. See [Architecture and data](Architecture) for the authentication and encryption model.

## Collect activity on Windows

In **Collection settings**, choose:

- **AFK minutes:** 1–1,440 minutes; defaults to five. The collector closes the active interval when the user is AFK or the screen is locked.
- **Window titles:** collect titles for allowlisted apps (default), all apps, or none. Enter comma-separated app names for the allowlist.
- **Git tracking:** enable or disable Git change collection from enabled local VS Code workspaces. This is enabled by default.
- **Local screenshots:** off by default. Choose **Off**, **Allowlist only**, or **All apps** while collection is paused. For allowlist-only capture, enter comma-separated executable names such as `Code.exe`; at least one name is required to start collection in that mode. When enabled, the collector attempts a capture immediately and then at most once per minute while active, for an eligible foreground app. Allowlist matching is case-insensitive.
- **Launch at Windows sign-in:** optionally start the app when the Windows user signs in.

Press **Start collection** to begin. Settings cannot be changed while collecting. The app continues in the system tray when its window is closed; the tray can reopen the window, pause collection, or quit the app. Pausing or quitting closes any open activity intervals, including Git branch and active repository intervals.

Install and enable the [VS Code extension](VS-Code-Extension) to allow file tracking for specific trusted workspaces and local Git tracking. With Git tracking enabled, the timeline also records an **Active Git Repository** lane for the repository and branch in the active editor while a local VS Code window is focused. Remote SSH workspaces can send file-activation events, but remote repositories are not tracked for Git changes or this lane.

## Local screenshots

Screenshots are stored only on this device, encrypted with the history key before they are written to disk. They are not synced or included in AI summaries or MCP history. Captures that cannot be rendered are skipped; images are reduced to a maximum 1,920-pixel long edge and encoded as WebP when supported.

Screenshot markers appear in the timeline's **Screenshots** lane. Use the History date filters to choose a range, then click a marker to preview a capture; a grouped marker opens its newest screenshot. While previewing, use **Older screenshot** and **Newer screenshot** to move between captures in the selected dates. The **Local screenshots** panel below the timeline lets you delete an individual image, images in the selected date range, or all local screenshots. Deleting screenshots does not delete history events. Signing out removes local screenshots along with other local data.

## History and sync

History is stored locally in SQLite. The app synchronizes automatically about every 15 seconds and provides **Sync now** for an immediate sync. Events created offline remain queued until they can be uploaded.

Sync errors may include a request ID. The app sends that ID to the API, which returns it in `X-Request-Id`; include the ID when asking a self-hosted API operator to investigate, so they can match it to server logs. Connection and timeout errors also report the method, API route, and elapsed time. Sync-upload requests have a 60-second timeout; other API requests use a 20-second timeout. The desktop transport does not follow redirects and limits response bodies to 16 MiB.

Search terms match event types and payload data. Use either or both date boundaries; dates are interpreted in the device's local time zone and boundaries include the selected days. Under **History filters → Event filters**, combine facets for recording device, work target, event type, workspace, repository, and branch. Multiple selections within a facet match any selected value; selections across facets are combined. Facet options are based on events matching the current search and date range. **Not set** includes events without a value, and detached-HEAD events have their own branch option. When a device name is available, device facet options show the name and a short device ID; otherwise they show the ID. The timeline shows Git branch intervals in repository-specific lanes and active repository intervals in the **Active Git Repository** lane; intervals that overlap the selected date range are included. Adjacent intervals for the same repository and branch are combined in the display.

The timeline's **Time window** control shows the last 15 minutes, hour, 6 hours, or 24 hours. Its end follows the current time, limited by the selected **Through** date when one is set, and updates every 15 seconds. Use **Earlier** and **Later** to page through the timeline; older pages stay anchored while browsing, and **Later** returns to the latest page. The app shows the matching event count, a timeline, and app usage totals clipped to the selected date range. It does not display a list of individual events.

Use **Delete matching events** (or **Delete all history**) to select events for bulk deletion. Deletion removes each selected event or interval in full and syncs the deletion to other devices. The selection is fixed when the confirmation appears. This event deletion is separate from local screenshot deletion.

## AI summaries

Choose a local date range of at most 366 days, then create and review the input preview before sending it. Titles and paths are excluded by default; the preview option can include names. Items can be excluded before submission. Summaries cite source events, and saved summaries are encrypted and stored locally.

Available destinations are:

- **Standard AI:** the configured server's built-in provider, if enabled.
- **Bring your own key:** sends a request directly from the desktop app to the configured provider. Its API key is stored in the OS credential store.
- **On-device model:** sends directly to a model endpoint on localhost.

The aggregation starts at 30-minute intervals and broadens to daily or seven-day intervals as needed to fit the input budget. If allowed, the model can request up to two finer-detail lookups from the device. For the built-in provider, the server forwards the confirmed input to OpenAI; see [Sync API and self-hosting](Sync-API#optional-local-inference) and [Architecture and data](Architecture#ai-summary-data).

## External AI clients (MCP)

In **External AI (MCP)**, review the data-sharing notice and confirm before enabling. The app shares the history events currently available to its MCP panel with a local MCP client. Shared details include timestamps, event types, app names, command names, and Git/IDE metadata such as workspaces, repositories, branches, and commit identifiers. Window titles and opened or committed file paths are excluded by default. Select **Include opened and committed file paths and window titles** during confirmation to share them. MCP clients may forward tool results to an AI provider or another external service.

After enabling, configure a client to use the displayed Streamable HTTP endpoint and `Authorization: Bearer <token>` header. The endpoint listens on the device's loopback address using a generated port, and a fresh token and endpoint are generated each time MCP is enabled. Keep the token private. MCP is disabled by default and stops when disabled, when signing out, or when quitting the app; it does not automatically re-enable after a restart.

The server provides two read-only tools:

- `summarize_activity` counts events by type in the requested range.
- `search_history` finds events in the requested range, optionally matching text in event types, details, or shared file paths. Results are newest first; the default limit is 25 and the maximum is 100.

Both tools require `fromMs` (inclusive) and `toMs` (exclusive), as UTC Unix timestamps in milliseconds. MCP access does not modify history.

## Account and devices

The **Account and devices** panel lists signed-in devices, showing a device name when available and an ID fallback. It lets you revoke another device's sync access. It also supports password changes, which require the current password and Secret Key, and account deletion, which requires reauthentication and handle confirmation.

Signing out stops collection and sync and deletes local history and related data. Unsynced changes will be lost. A subsequent sign-in can download history still retained by the server. Account deletion removes active server data and disables sync on all devices; already downloaded copies on other devices are not remotely erased, and backups may retain data for the operator's stated retention period.