# VS Code extension

The RustyRecaller extension connects VS Code on Windows to the local desktop collector. It reports workspace-relative active file paths, not file contents. Tracking requires a trusted workspace and explicit consent; use the Command Palette to enable or disable it for the workspace. The status bar icon shows whether tracking is enabled and can toggle it.

## Build and launch for development

From the repository root:

```sh
npm ci
npm run build -w extensions/vscode
code --extensionDevelopmentPath="$PWD/extensions/vscode"
```

Open a **trusted** workspace, then run **RustyRecaller: Enable File and Git Tracking for This Workspace**. The extension is unavailable in untrusted workspaces. To stop sending workspace and file updates, run **RustyRecaller: Disable File and Git Tracking for This Workspace**.

The extension activates on Windows and communicates over a named pipe restricted to the local Windows user. File activation events are recorded only while desktop collection is active. If the collector is unavailable, events are not recorded.

## Local workspaces and Git

For local workspaces, the extension sends workspace folders so the collector can discover Git repositories. With **Collect Git changes from enabled VS Code workspaces** enabled in Desktop, the collector polls those repositories for branch switches, branch-active intervals, and commits, including commit summaries, relative changed-file paths, and added/deleted line counts. Branch intervals identify the repository and branch (including detached HEAD) and are closed when collection pauses or the repository is no longer tracked. Git does not collect patches or file contents.

When Git collection is enabled, new local file-activation events also include the repository name and branch at the time of activation (or detached-HEAD status). Desktop omits this metadata when Git collection is disabled. Older events may have no repository or branch metadata.

With Git collection enabled, **Active Git Repository** shows time spent in the foreground VS Code window as a timeline lane labeled with the active editor's repository and branch. The extension refreshes the active editor's repository context about every five seconds. This lane applies to local Git workspaces in a focused VS Code window; it is separate from the Git branch intervals collected for tracked repositories. It requires updated versions of Desktop and the extension.

## Remote SSH

Install the extension on the Windows machine running RustyRecaller Desktop. Open a trusted Remote SSH workspace and use the status bar icon or the enable command to turn on tracking. File switches appear in a **VS Code · connection · workspace** timeline lane. The extension sends workspace-relative paths to the local collector. Remote workspace folders and remote Git repositories are not sent or tracked by this integration; Git metadata and repository polling apply to local workspaces only.

## History filters

In Desktop, open **History filters → Event filters** to combine filters for recording device, work target, event type, workspace, repository, and branch. Older events without branch metadata match **Not set**; detached-HEAD events have a separate branch option.