# Serve static site

Serve one folder of the repo as a static site with the npm `http-server` tool, reusing a server already serving it, and hand the base URL back to the play that called it. An internal play: it has no helper and is only called from other plays.

## Folder

The arguments passed to the play.

One folder relative to the repo root, such as `docs/landing-page`: `{folder}`.

## Steps

1. **Resolve.** `{root}` is `git rev-parse --show-toplevel`, else the working directory. The log is `{scratchpad}/http-server-{folder}.log`, each `/` of the folder written as `-`.
2. **Serve the folder.** Serve `{folder}` locally:
   - Look for a server already serving this folder: `pgrep -f "http-server {root}/{folder}"`, `{root}` absolute so two repos' folders are told apart.
   - Found, take its port from `lsof -nP -iTCP -sTCP:LISTEN -a -p {pid}`; the base URL is `http://127.0.0.1:{port}/`. The match is usually the shell or `npm exec` that launched the server, and the listener a descendant that renamed itself `http-server`, so when the match holds no listener `{pid}` walks down its children (`pgrep -P {pid}`) until one does.
   - Else, when `command -v npx` finds it, run `npx --yes http-server {root}/{folder} -a 127.0.0.1 -c-1 > {scratchpad}/http-server-{folder}.log 2>&1` in the background – the Bash tool's `run_in_background`, a driver without it appending `&` – wait a few seconds, and read the base URL from the log: the first `http://127.0.0.1:` line after `Available on:`, which gives `http://127.0.0.1:{port}/`.
   - With no `npx`, or no such line in the log, print `npx --yes http-server {folder} -a 127.0.0.1 -c-1` for the user to run; the folder was not served.
3. **Hand back** to the play that called it, which carries on either way: the base URL `http://127.0.0.1:{port}/`, or that the folder was not served, with the command printed for the user to run. The caller appends its own path to the base URL.

## Rules

- Runs only `pgrep`, `lsof` and `npx`, beyond the `git` call that resolves the root; the server's npm cache download is the only install.
- Writes only the log, in `{scratchpad}`, never into the repo.
- Never stops a server: the server is left running for the session, and one already serving the folder is reused, never restarted.
- Never stops the caller: a folder that was not served is handed back, not an error.
