# Linux shell collection CLI

`rusty-recaller` registers a Linux device on an existing account and records commands that you explicitly run or allow through interactive shell hooks. It is designed for headless Linux hosts; use an interactive terminal when entering credentials over SSH.

## Build or run

To build a standalone executable, use Linux and Node.js 26 or later:

```sh
npm ci
npm run recall:build
```

The binary is written to `dist/` (the Linux build workflow produces x64 and arm64 artifacts). The target machine needs Bash and a glibc-based Linux distribution, but does not need Node.js or npm. Make the downloaded file executable with `chmod +x`.

To run from source, use Node.js 24, Bash, and npm from the repository root:

```sh
npm ci
npm run recall -- login https://recall.example.com my_handle git make
npm run recall -- run git status
npm run recall -- run make check
npm run recall -- sync
```

With the standalone binary, replace `npm run recall --` with its path. `login` takes the server URL, handle, and optional command allowlist. It prompts for the account password, Secret Key, and a local vault passphrase (at least 12 characters). Later commands unlock the vault with that passphrase. Account credentials and the passphrase are not stored.

`run` captures the external command name, start time, duration, and exit code; its arguments and standard streams are passed to the command but are not collected. The command must be in the login allowlist. Events are encrypted locally and queued; `sync` uploads them. View them in the desktop app's **Linux shell** timeline lane.

## Collect through systemd across SSH sessions

Install the executable at `~/.local/bin/rusty-recaller`, put that directory on `PATH`, then install the user service and enable linger:

```sh
rusty-recaller install-service
loginctl enable-linger "$(id -un)"
```

Load the hooks in your interactive shell startup file. For zsh, add this to `~/.zshrc`; load `bash-preexec` first for Bash, then use `hooks bash` in `.bashrc`:

```sh
eval "$(rusty-recaller hooks zsh)"
```

From a new shell, start collection and unlock the vault with `activate`. `--all` allows all safely identifiable simple commands; without it the login allowlist is used. `lock` stops collection.

```sh
rusty-recaller activate --all
rusty-recaller sync
rusty-recaller lock
```

The systemd service syncs on unlock and about once a minute. Failed uploads remain queued for another attempt. A reboot or service stop locks the vault until activation. If you customize `XDG_STATE_HOME`, use the same value for the user service.

Sync failures print diagnostic context, including an API request ID when a response is received. Share that ID with the self-hosted API operator to correlate it with server logs. Failures before a response may instead include a timeout or network error code; automatic sync reports the specific error while keeping queued changes for retry.

## Collect only within a shell session

For Bash 5 or later, install/configure [bash-preexec](https://github.com/rcaloras/bash-preexec) and add this after it is loaded in `.bashrc`:

```bash
if [ -n "$RUSTY_RECALLER_SOCKET" ]; then
  eval "$(rusty-recaller hooks bash)"
fi
```

For zsh, add the equivalent `hooks zsh` conditional to `.zshrc`. Then log in and start an interactive collection session:

```sh
rusty-recaller login https://recall.example.com my_handle
rusty-recaller session bash --all
git status
rusty-recaller sync
exit
```

Use `session zsh --all` for zsh. Enter the vault passphrase once when starting a session. Commands outside the allowlist are still run normally but are not recorded. Even with `--all`, collection skips commands that cannot be safely identified, including pipelines, redirections, compound syntax, quoted lines, and background jobs. For aliases, the recorded name is the one typed.

## Local state and removal

State is kept under `${XDG_STATE_HOME:-$HOME/.local/state}/rustyrecaller`. The vault encrypts device credentials and history keys with AES-256-GCM using a key derived from the vault passphrase with scrypt. Command events are encrypted with the history key. The state directory must be owned by the user and have mode `0700`.

To remove the systemd integration, run `rusty-recaller uninstall-service` and remove the hook-loading line from the shell startup file. This retains the vault, queue, and linger setting. To remove local queued data, delete `shell-session` and `shell-queue` in the state directory. Revoke the Linux device from the desktop app's device settings to disable its server access.