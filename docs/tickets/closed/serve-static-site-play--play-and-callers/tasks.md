# Tasks

## Write the internal play `skills/playbook/plays/_serve-static-site/index.md`, that file alone with no frontmatter, no helper under `skills/` and no entry in `skills/playbook/SKILL.md`: a title `# Serve static site` and a lead line, an argument section `## Folder` holding the line "The arguments passed to the play." and saying it is one folder relative to the repo root, steps and rules. The steps resolve `{root}` as `git rev-parse --show-toplevel`, else the working directory, then hold the serving bullets lifted from lines 16–19 of `skills/playbook/plays/refine-design/index.md` with every command and flag unchanged (`pgrep -f "http-server {root}/{folder}"`, `lsof -nP -iTCP -sTCP:LISTEN -a -p {pid}`, the walk down the match's children with `pgrep -P {pid}`, `npx --yes http-server {root}/{folder} -a 127.0.0.1 -c-1` run in the background, the read of the first `http://127.0.0.1:` line after `Available on:`), but with the log at `{scratchpad}/http-server-{folder}.log`, each `/` of the folder written as `-`, and no `{name}/` appended. It hands back the base URL `http://127.0.0.1:{port}/` to the play that called it; with no `npx`, or no URL line in the log, it prints `npx --yes http-server {folder} -a 127.0.0.1 -c-1` for the user to run, hands back that the folder was not served, and never stops the caller. Its rules say it runs only `pgrep`, `lsof` and `npx`, that the server's npm cache download is the only install, that it writes only the log, never into the repo, and that it never stops a server, which is left running for the session
- **category:** chore
- **status:** done
- **steps:**
  - `head -1 skills/playbook/plays/_serve-static-site/index.md` prints `# Serve static site`, and `grep -c 'The arguments passed to the play.' skills/playbook/plays/_serve-static-site/index.md` prints 1
  - Read the new play against lines 16–19 of `skills/playbook/plays/refine-design/index.md`: the `pgrep -f`, `lsof`, `pgrep -P` and `npx --yes http-server {root}/{folder} -a 127.0.0.1 -c-1` commands appear with the same flags, and `grep -c 'http-server-{folder}.log' skills/playbook/plays/_serve-static-site/index.md` prints at least 1
  - `ls skills/` shows no `_serve-static-site`, and `git status --short` shows nothing changed but the new play and this `tasks.md`
  - `claude plugin validate .` exits 0; its warnings about the root `CLAUDE.md` and `ICON_MISSING` are known and accepted

## Switch step 3 of `skills/playbook/plays/refine-landing-page/index.md`, `skills/playbook/plays/refine-course/index.md` and `skills/playbook/plays/refine-design/index.md` to the `_serve-static-site` play and bump the plugin version: in each, keep the step's heading and lead line and replace its serving bullets (the `pgrep` bullet, the `lsof` bullet, the `npx` bullet, the no-`npx` fallback bullet and "The server is left running for the session") with one bullet invoking `jodysalt:playbook _serve-static-site` with its folder – `docs/landing-page`, `docs/courses`, `{folder}` – with the Skill tool in the same session, and one bullet building the URL from the base URL handed back – as it is, with `{slug}/` appended, with `{name}/` appended – and saying that when the folder was not served the play carries on, since nothing else waits on the server and the rest is the same without it, in each caller's own words today ("the findings, the interview and the edits" in `refine-course` and `refine-design`, "the findings, the interview, the edits and the mocks" in `refine-landing-page`). `refine-landing-page` keeps its bullet "Print the URL as one line before the findings." Leave everything outside step 3 of each file untouched, the report (step 9 of `refine-landing-page`) and each rule naming `http-server` included. Then set `"version"` in `.claude-plugin/plugin.json` to `0.41.7`, that line alone
- **category:** chore
- **status:** done
- **steps:**
  - `grep -rn "pgrep\|lsof" skills/playbook/plays` prints lines from `skills/playbook/plays/_serve-static-site/index.md` only, and `grep -rn "landing-page-server.log\|courses-server.log\|designs-server.log" skills/` prints nothing
  - `grep -c 'jodysalt:playbook _serve-static-site' ` on each of the three callers prints at least 1, and `grep -n 'Print the URL as one line before the findings' skills/playbook/plays/refine-landing-page/index.md` finds its line
  - `git diff` on each of the three callers shows changed lines inside step 3 only: step 9 of `refine-landing-page` and each rule naming `http-server` are not in the diff
  - `grep '"version"' .claude-plugin/plugin.json` shows `0.41.7`, and `git diff .claude-plugin/plugin.json` changes that line alone
  - `claude plugin validate .` exits 0; its warnings about the root `CLAUDE.md` and `ICON_MISSING` are known and accepted
- **notes:**
  - `_serve-static-site` prints the fallback command `npx --yes http-server {folder} -a 127.0.0.1 -c-1` itself, so a caller's step 3 need not print it again; what it hands back is worded "the base URL" `http://127.0.0.1:{port}/`, or that "the folder was not served"
  - the play holds `pgrep` and `lsof` on its lines 15–16 and in its first rule, line 23, the lines the first grep is to print

## Run the gate for serve-static-site-play--play-and-callers
- **category:** chore
- **status:** done
- **steps:**
  - Run the full test suite (`npm run test`, or the manifest's equivalent; this repo has no manifest, so every check under `# Acceptance criteria` and `# Test plan` in `docs/tickets/closed/serve-static-site-play--play-and-callers/index.md`, `claude plugin validate .` exiting 0 with its two known warnings among them, the parent's manual check excepted) and confirm every one passes.
  - `git diff --stat main..HEAD` shows changes only in `skills/playbook/plays/_serve-static-site/index.md`, the three callers, `.claude-plugin/plugin.json` and `docs/tickets/`, and `git diff main..HEAD -- skills/playbook/SKILL.md README.md` prints nothing
- **notes:**
  - `grep -rn "pgrep\|lsof" skills/playbook/plays` prints three lines, all of `_serve-static-site/index.md`: 15, 16 and its first rule at 23
  - no `Dockerfile.sandbox` at the root, so `claude plugin validate .` runs on the host; it exits 0 printing exactly the two known warnings
