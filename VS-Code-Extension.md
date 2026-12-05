# VS Code extension

The RustyRecaller extension connects VS Code on Windows to the local desktop collector. It reports active file paths and workspace folders; it does not read file contents. Its Git workspace notifications let the collector discover permitted repositories.

## Build and launch for development

From the repository root:

```sh
npm ci
npm run build -w extensions/vscode
code --extensionDevelopmentPath="$PWD/extensions/vscode"
```

Open a **trusted** local workspace, then run **RustyRecaller: Enable File and Git Tracking for This Workspace** from the Command Palette. The extension is unavailable in untrusted workspaces. To stop sending workspace and file updates, run **RustyRecaller: Disable File and Git Tracking for This Workspace**.

The extension forwards the active file's path relative to its workspace and the workspace name (or folder name if no workspace name is available). The collector rejects paths outside the workspace. It only uses local filesystem workspaces. File activation events are recorded while desktop collection is active.

Git collection also requires **Collect Git changes from enabled VS Code workspaces** in the desktop app. When enabled, the collector polls discovered Git roots and records branch switches and commit summaries, including relative file paths and added/deleted line counts. It does not collect patches or file contents.

## Platform and permissions

The extension activates on Windows only and communicates with the collector over a per-Windows-user named pipe. The pipe rejects remote clients and accepts workspace updates only from the local session. A workspace must be trusted and explicitly enabled before its folders and active-file paths are sent.

If collection is not active, the desktop collector is unavailable, or the workspace is disabled/untrusted, file and Git workspace tracking does not occur.
