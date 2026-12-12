---
title: Play And Callers
type: refactor
---

# Goal
Deliver the parent in one slice: the logic that serves a static site with the npm `http-server` tool is written once, in the `_serve-static-site` play, and `refine-landing-page`, `refine-course` and `refine-design` invoke it instead of each carrying a copy. What the user sees when one of those plays runs does not change. After this slice every acceptance criterion of `docs/tickets/closed/serve-static-site-play/index.md` but its manual check holds.

# Context
- First and only slice of `docs/tickets/closed/serve-static-site-play/index.md`, which has no spike findings and no designs. None of its criteria is met on the branch: no `skills/playbook/plays/_serve-static-site/` exists, the three callers carry their own serving bullets, and `.claude-plugin/plugin.json` is at 0.41.6. Nothing thinner is end-to-end: the play has no effect until a caller invokes it, and the parent's grep criteria hold only once all three callers are switched.
- The three callers hold the serving logic as bullets under their step 3, and one rule each naming `http-server` as a program the play runs:
  - `skills/playbook/plays/refine-landing-page/index.md`, step 3 "Serve the page", lines 15–21, with its report, step 9, at line 63 and its rule at line 71. Serves `{root}/docs/landing-page`, logs to `{scratchpad}/landing-page-server.log`, and the URL is `http://127.0.0.1:{port}/`. It alone has a bullet printing the URL as one line before the findings, at line 19. Its fallback bullet says "the findings, the interview, the edits and the mocks are the same without it". Its report repeats the serve command for when the page was not served, and says `http-server` does not serve a working form where `npx wrangler dev` does.
  - `skills/playbook/plays/refine-course/index.md`, step 3 "Serve the courses", lines 15–20, with its rule at line 46. Serves `{root}/docs/courses`, logs to `{scratchpad}/courses-server.log`, and the URL has `{slug}/` appended.
  - `skills/playbook/plays/refine-design/index.md`, step 3 "Serve the designs", lines 15–20, with its rule at line 42. Serves `{root}/{folder}`, `{folder}` being `docs/tickets/open/{slug}/designs`, logs to `{scratchpad}/designs-server.log`, and the URL has `{name}/` appended.
- The serving bullets are the same in all three but for the folder served, the log file's name and the path appended to the URL:
  1. Look for a server already serving the folder: `pgrep -f "http-server {root}/{folder}"`, `{root}` absolute so two repos are told apart.
  2. Found, take its port from `lsof -nP -iTCP -sTCP:LISTEN -a -p {pid}`. The match is usually the shell or `npm exec` that launched the server, and the listener a descendant that renamed itself `http-server`, so when the match holds no listener `{pid}` walks down its children with `pgrep -P {pid}` until one does.
  3. Else, when `command -v npx` finds it, run `npx --yes http-server {root}/{folder} -a 127.0.0.1 -c-1 > {scratchpad}/{log} 2>&1` in the background – the Bash tool's `run_in_background`, a driver without it appending `&` – wait a few seconds, and read the URL from the first `http://127.0.0.1:` line after `Available on:` in the log.
  4. With no `npx`, or no such line, print the command for the user to run and carry on; nothing else waits on the server.
  5. The server is left running for the session; nothing stops it.
- Each caller sets its root in step 1 as `git rev-parse --show-toplevel`, else the working directory. `{scratchpad}` is used by all three without a definition, and no other play defines it.
- `grep -rn "http-server" skills/` names no file but those three, and `grep -rn "pgrep\|lsof" skills/playbook/plays` prints lines 16 and 17 of each and nothing else.
- A play whose name starts with `_` has no helper skill and is only called from other plays, by `docs/glossary.md`. The router, `skills/playbook/SKILL.md`, runs one when named and leaves it out of its listing. `skills/playbook/plays/` holds no `_` play yet; this is the first.
- The `add-skill` play, `skills/playbook/plays/add-skill/index.md`, writes a `_{name}` play as its `index.md` alone, leaving `skills/playbook/SKILL.md` and every `skills/*/SKILL.md` as they were.
- The play index, the `description:` line of `skills/playbook/SKILL.md`, measures 1,536 by `grep -m1 '^description:' skills/playbook/SKILL.md | wc -m`, its limit.
- A play invokes another as `jodysalt:playbook {name}` with the Skill tool, in the same session, so what the invoked play hands back is in the caller's conversation.
- There is no `docs/testing-strategy.md`.
- *Play*, *driver* and *slice* are defined in `docs/glossary.md`; "helper", "play index" and "caller" are used as the parent uses them.

# Scope
In:
- One new internal play, a `_` play, at `skills/playbook/plays/_serve-static-site/index.md` and nothing else. No helper under `skills/`, no entry in the play index, no README row.
- Its contract: it takes one folder, relative to the repo root, and hands back the base URL `http://127.0.0.1:{port}/`, or that the folder was not served and the command the user runs to serve it.
- The play holds the five serving bullets of `# Context`, with the same commands, flags and fallback as today.
- One log name for every caller, `{scratchpad}/http-server-{folder}.log` with each `/` of the folder written as `-`, replacing the three names used today.
- Step 3 of `refine-landing-page`, `refine-course` and `refine-design` invokes `jodysalt:playbook _serve-static-site` with its folder in place of its own serving bullets, and builds its URL from the base URL handed back.
- A patch bump of `.claude-plugin/plugin.json`, 0.41.6 to 0.41.7.

Out:
- A play the user can type to serve a folder.
- The `description:` line of `skills/playbook/SKILL.md`, which stays byte for byte as it is, and `README.md`.
- What stays in each caller: its step 3 heading and lead line, the path it appends to the base URL, its sentence that the rest of the play is the same when the folder was not served, in the words it has today, and its rule naming `http-server` as a program it runs. `refine-landing-page` also keeps printing the URL as one line before its findings, and its report, step 9, as it reads today.
- Any change to the commands run, their flags, when a server is reused, or what happens with no `npx`.
- Stopping a server, serving with another tool, and every other play.
- The parent's manual check, which needs a person watching a page load and stays with the parent.

# Acceptance criteria
- `skills/playbook/plays/_serve-static-site/index.md` exists with no frontmatter, in the shape of the other plays: a title, an argument section holding the line "The arguments passed to the play.", steps and rules.
- Its argument is one folder relative to the repo root, the root being `git rev-parse --show-toplevel`, else the working directory.
- Its steps hold the five serving bullets of `# Context` with `{folder}` as the argument: the same `pgrep`, `lsof` and `npx --yes http-server {root}/{folder} -a 127.0.0.1 -c-1` commands, the walk down the match's children, the background run, and the read of the first `http://127.0.0.1:` line after `Available on:`.
- The log is `{scratchpad}/http-server-{folder}.log`, each `/` of the folder written as `-`; `grep -rn "landing-page-server.log\|courses-server.log\|designs-server.log" skills/` prints nothing.
- It hands back the base URL `http://127.0.0.1:{port}/` to the play that called it. With no `npx`, or no URL line in the log, it prints `npx --yes http-server {folder} -a 127.0.0.1 -c-1` for the user to run, hands back that the folder was not served, and never stops the caller.
- Its rules say it runs only `pgrep`, `lsof` and `npx`, that the server's npm cache download is the only install, that it writes only the log, never into the repo, and that it never stops a server.
- Step 3 of each of the three plays invokes `jodysalt:playbook _serve-static-site` with its folder – `docs/landing-page`, `docs/courses`, `{folder}` – and builds its URL from the base URL handed back: as it is, with `{slug}/` appended, with `{name}/` appended.
- Each caller's step 3 keeps its heading and lead line, and says, as today, that the rest of the play is the same when the folder was not served: the findings, the interview and the edits in `refine-course` and `refine-design`, and the mocks too in `refine-landing-page`.
- `refine-landing-page` still prints the URL as one line before the findings, and `git diff main -- skills/playbook/plays/refine-landing-page/index.md` shows no changed line in step 9, its report.
- Each caller's rule naming `http-server` reads as it does on `main`.
- `grep -rn "pgrep\|lsof" skills/playbook/plays` prints lines from `_serve-static-site/index.md` only.
- `ls skills/` shows no `_serve-static-site`, and `git diff main -- skills/playbook/SKILL.md README.md` prints nothing.
- `.claude-plugin/plugin.json` reads 0.41.7, with no other field changed.
- `git status` and `git diff main --stat` show changes only in the new play, the three callers, `.claude-plugin/plugin.json` and `docs/tickets/`.
- `claude plugin validate .` exits 0.

# Implementation notes
- Write the play in the shape `add-skill` gives a `_{name}` play: `index.md` alone, by hand, with no run of `add-skill`.
- Lift the bullets from `skills/playbook/plays/refine-design/index.md` lines 16–20, the copy already written against a `{folder}` placeholder, then generalise the log name and drop `{name}/` from the URL, which is the caller's to append.
- The play resolves `{root}` itself, as its callers do in their step 1, so it holds no assumption about who called it.
- In each caller, replace the serving bullets with one invocation and one line building the URL; leave the step's heading and lead line. "The server is left running for the session" leaves the callers and becomes the play's rule that it never stops a server.
- `refine-landing-page` keeps its bullet at line 19, printing the URL before the findings. The line numbers of everything below step 3 shift in each caller; the report and the rules are checked by their text, not their line.
- The callers' rules name `http-server` as a program run beyond `git`; they stay as they read, the play now being how it is run.
- `.claude-plugin/plugin.json`: the `version` field only.

# Test plan
- The greps and `git` checks in `# Acceptance criteria`.
- `claude plugin validate .` exits 0.
- Read the new play against lines 16–20 of `refine-design` on `main`: every command and flag there appears in the play unchanged.
- The parent's manual check – one of the three refine plays run in a repo holding its folder, once with no server running and once with one already serving it – is not part of this slice.

# Rollout
No flag or migration. A server started before the change under an old log name is still found by `pgrep`, which matches on the command, not the log.
