---
title: Serve Static Site Play
type: refactor
---

# Goal
Move the logic that serves a static site with the npm `http-server` tool into its own play, so it is written once and the three plays that serve a folder invoke it instead of each carrying a copy. What the user sees when one of those plays runs does not change.

# Context
- Three plays hold the serving logic today, each as bullets under its step 3 and one rule naming `http-server` as a program the play runs:
  - `skills/playbook/plays/refine-landing-page/index.md`, step 3 "Serve the page", lines 15–21, with its report at line 63 and its rule at line 71. Serves `{root}/docs/landing-page`, logs to `{scratchpad}/landing-page-server.log`, and the URL is `http://127.0.0.1:{port}/`. It alone has a bullet printing the URL as one line before the findings. Its report repeats the serve command for when the page was not served, and says `http-server` does not serve a working form where `npx wrangler dev` does.
  - `skills/playbook/plays/refine-course/index.md`, step 3 "Serve the courses", lines 15–20, with its rule at line 46. Serves `{root}/docs/courses`, logs to `{scratchpad}/courses-server.log`, and the URL has `{slug}/` appended.
  - `skills/playbook/plays/refine-design/index.md`, step 3 "Serve the designs", lines 15–20, with its rule at line 42. Serves `{root}/{folder}`, logs to `{scratchpad}/designs-server.log`, and the URL has `{name}/` appended.
- The serving bullets are the same in all three but for the folder served, the log file's name and the path appended to the URL:
  1. Look for a server already serving the folder: `pgrep -f "http-server {root}/{folder}"`, `{root}` absolute so two repos are told apart.
  2. Found, take its port from `lsof -nP -iTCP -sTCP:LISTEN -a -p {pid}`. The match is usually the shell or `npm exec` that launched the server, so when it holds no listener `{pid}` walks down its children with `pgrep -P {pid}` until one does.
  3. Else, when `command -v npx` finds it, run `npx --yes http-server {root}/{folder} -a 127.0.0.1 -c-1 > {scratchpad}/{log} 2>&1` in the background – the Bash tool's `run_in_background`, a driver without it appending `&` – wait a few seconds, and read the URL from the first `http://127.0.0.1:` line after `Available on:` in the log.
  4. With no `npx`, or no such line, print the command for the user to run and carry on; nothing else waits on the server.
  5. The server is left running for the session; nothing stops it.
- `grep -rn "http-server" skills/` names no file but those three.
- A play whose name starts with `_` has no helper skill and is only called from other plays, by `docs/glossary.md`. The router, `skills/playbook/SKILL.md`, runs one when named and leaves it out of its listing. No `_` play exists yet; this is the first.
- The `add-skill` play writes a `_{name}` play as its `index.md` alone, leaving `skills/` and the play index byte for byte unchanged.
- The play index, the `description:` line of `skills/playbook/SKILL.md`, measures 1,536 by `grep -m1 '^description:' skills/playbook/SKILL.md | wc -m`, its limit.
- A play invokes another as `jodysalt:playbook {name}` with the Skill tool.
- There is no `docs/testing-strategy.md`. `.claude-plugin/plugin.json` is at 0.41.6.

# Scope
In:
- One new internal play, a `_` play, at `skills/playbook/plays/_serve-static-site/index.md` and nothing else. No helper under `skills/`, no entry in the play index, no README row.
- Its contract: it takes one folder, relative to the repo root, and hands back the base URL `http://127.0.0.1:{port}/`, or that the folder was not served and the command the user runs to serve it.
- The play holds the five serving bullets of `# Context`, with the same commands, flags and fallback as today.
- One log name for every caller, `{scratchpad}/http-server-{folder}.log` with each `/` of the folder written as `-`, replacing the three names used today.
- Step 3 of `refine-landing-page`, `refine-course` and `refine-design` invokes `jodysalt:playbook _serve-static-site` with its folder in place of its own serving bullets.
- A patch bump of `.claude-plugin/plugin.json`, 0.41.6 to 0.41.7.

Out:
- A play the user can type to serve a folder.
- The `description:` line of `skills/playbook/SKILL.md`, which stays byte for byte as it is.
- What stays in each caller: its step 3 heading and lead line, the path it appends to the base URL, and its rule naming `http-server` as a program it runs. `refine-landing-page` also keeps printing the URL as one line before its findings, and its report at line 63 as it reads today.
- Any change to the commands run, their flags, when a server is reused, or what happens with no `npx`.
- Stopping a server, serving with another tool, and every other play.

# Acceptance criteria
- `skills/playbook/plays/_serve-static-site/index.md` exists with no frontmatter, in the shape of the other plays: a title, an argument section holding the line "The arguments passed to the play.", steps and rules.
- Its argument is one folder relative to the repo root, the root being `git rev-parse --show-toplevel`, else the working directory.
- Its steps hold the five serving bullets of `# Context` with `{folder}` as the argument: the same `pgrep`, `lsof` and `npx --yes http-server {root}/{folder} -a 127.0.0.1 -c-1` commands, the walk down the match's children, the background run, and the read of the first `http://127.0.0.1:` line after `Available on:`.
- The log is `{scratchpad}/http-server-{folder}.log`, each `/` of the folder written as `-`; `landing-page-server.log`, `courses-server.log` and `designs-server.log` appear nowhere under `skills/`.
- It hands back the base URL `http://127.0.0.1:{port}/` to the play that called it. With no `npx`, or no URL line in the log, it prints `npx --yes http-server {folder} -a 127.0.0.1 -c-1` for the user to run, hands back that the folder was not served, and never stops the caller.
- Its rules say it runs only `pgrep`, `lsof` and `npx`, that the server's npm cache download is the only install, that it writes only the log, never into the repo, and that it never stops a server.
- Step 3 of each of the three plays invokes `jodysalt:playbook _serve-static-site` with its folder – `docs/landing-page`, `docs/courses`, `{folder}` – and builds its URL from the base URL handed back: as it is, with `{slug}/` appended, with `{name}/` appended.
- Each caller says, as today, that the findings, the interview and the edits are the same when the folder was not served.
- `refine-landing-page` still prints the URL as one line before the findings, and line 63 of its report is unchanged.
- Each caller's rule naming `http-server` still stands.
- `grep -rn "pgrep\|lsof" skills/playbook/plays` prints lines from `_serve-static-site/index.md` only.
- `ls skills/` shows no `_serve-static-site`, and `git diff main -- skills/playbook/SKILL.md README.md` prints nothing.
- `.claude-plugin/plugin.json` reads 0.41.7.
- `git status` shows changes only in the new play, the three callers, `.claude-plugin/plugin.json` and this ticket's directory.
- `claude plugin validate .` exits 0.

# Implementation notes
- Write the play in the shape `add-skill` gives a `_{name}` play: `index.md` alone.
- Lift the bullets from `skills/playbook/plays/refine-design/index.md` lines 16–20, the copy already written against a `{folder}` placeholder, then generalise the log name.
- In each caller, replace the serving bullets with one invocation and one line building the URL; leave the step's heading and lead line.
- The callers' rules name `http-server` as "the only program run beyond `git`"; they stay as they read, the play now being how it is run.

# Test plan
- The greps and `git` checks in `# Acceptance criteria`.
- `claude plugin validate .` exits 0.
- Manual: run one of the three refine plays in a repo holding its folder, once with no server running and once with one already serving the folder, and confirm both print a URL that loads the page.

# Rollout
No flag or migration. A server started before the change under an old log name is still found by `pgrep`, which matches on the command, not the log.
