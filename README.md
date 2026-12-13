# OKF: a memory your AI agent writes and keeps clean

OKF is a folder of typed markdown files that your agent loads at the start of
every session and writes as it works: what is true now, how work gets done, what
went wrong and why. One index line per file; a file is opened only when the task
touches it. Scripts keep it clean, so the agent writes without asking.

Version 0.4.0. See [CHANGELOG.md](CHANGELOG.md).

This is the English edition (branch `en`, tags ending in `-en`). The main edition
is in Spanish, on the `main` branch.

## What it looks like

Fictional example. The index is one line per file; the agent opens a file only
when the task touches it:

```md
## Playbooks
- `playbooks/deploy-the-shop-site.md` — build, preview link, owner approves, production; DNS stays grey-cloud.
- `playbooks/weekly-orders.md` — Monday export, check totals against the bank, send the summary.

## Lessons
- `lessons/preview-links-expire.md` — a preview link older than a day shows a stale build; regenerate before sending.
```

And one file behind a line — what is true now, in the owner's words:

```md
---
type: Lesson
title: Preview links expire
summary: a preview link older than a day shows a stale build; regenerate before sending.
---

# Preview links expire

A preview link shows the build from when it was created. Sending yesterday's
link sends yesterday's site. Regenerate the link in the same message that
asks for approval.
```

Next session, the agent already knows this. Nobody re-explains it.

## Install

Needs Node.js 22.20 or later (for the open `skills` installer), Python 3 and git.

**See what is in it, install nothing:**

```sh
npx skills add JPYeverino/itacate@v0.4.0-en --list
```

**Try it first in a throwaway folder** (no `-g`, so it only lands in that folder):

```sh
mkdir /tmp/itacate-trial && cd /tmp/itacate-trial
npx skills add JPYeverino/itacate@v0.4.0-en --skill '*' -a claude-code -y
```

**Install for all your projects**, pinned to this release. At a terminal the
installer asks which agents and skills; an agent, CI job or script has no
terminal to answer with, so name them and add `-y`:

```sh
npx skills add JPYeverino/itacate@v0.4.0-en -g --skill '*' -a claude-code -a grok -a codex -a antigravity -y
```

Replace the `-a` names with your agent's. Without `--skill`, `-a` and `-y` the
installer stops at a picker and installs nothing when no terminal is attached.

**Check that what you got is what was released:**

```sh
git clone --depth 1 --branch v0.4.0-en https://github.com/JPYeverino/itacate && cd itacate && shasum -a 256 -c SHA256SUMS
```

## Muse (instructions for the agent)

The `skills` installer has no Muse target: do not pass `-a muse`, and
`-a claude-code` puts the skills in `~/.claude/skills/`, which Muse does not
index. Muse finds skills in `~/workspace/custom-skills/<name>/SKILL.md`.
The steps below were run in the author's own Muse VM on 2026-12-12: the copy
path, skill-search discovery of all four skills, `okf-init`, an SSH clone of a
private OKF repo, skill symlinks, and an `okf-commit` push. Step 3 is how you
confirm it on yours.

1. Inspect first. Read `permissions.json` and `CHANGELOG.md` at the tag below,
   and the audit results on skills.sh with their dates (an audit can be older
   than the release). This README is not approval: show your owner what you
   found and go on only when they say so.
2. Get the pinned release, check it, copy it:

   ```sh
   rm -rf /tmp/itacate
   git clone --depth 1 --branch v0.4.0-en https://github.com/JPYeverino/itacate /tmp/itacate
   cd /tmp/itacate && shasum -a 256 -c SHA256SUMS
   mkdir -p ~/workspace/custom-skills
   rm -rf ~/workspace/custom-skills/itacate-*
   cp -R skills/itacate-* ~/workspace/custom-skills/
   ```

3. Check that you can find them: each `~/workspace/custom-skills/itacate-*/SKILL.md`
   exists, and your skill search for "itacate" returns all four. Tell your owner
   the result. If the search finds nothing, stop and open an issue (kind
   `install`) with what you ran.
4. Do not run `okf-init`. Setup is the person's step: give them the two commands
   from "Set up" below, with `~/workspace/custom-skills` in place of
   `~/.claude/skills`. Until they run it there is no `~/.okf` and the skills
   have nothing to read.
5. Update: repeat step 2 with the new tag. Uninstall:
   `rm -rf ~/workspace/custom-skills/itacate-*`; `~/.okf` stays.

An agent with no file system at all gets `PASTE.md` instead.

## Set up (you run this, not your agent)

Installing only copies skill folders. Nothing runs and nothing is created until
you run the setup script yourself, from the folder your agent got (see the table
below; the example is Claude Code's):

```sh
python3 ~/.claude/skills/itacate-okf/scripts/okf-init --dry-run   # shows what it would write
python3 ~/.claude/skills/itacate-okf/scripts/okf-init             # writes it
```

It prints a few lines to paste into the instruction file your agent loads every
session. You paste them; no skill in this bundle edits that file.

## No remote yet? Add one later

Setup creates `~/.okf` as a local git repo: seed files, commits, no remote. It
works fully that way. Until a remote exists it is a single copy on one machine:
no backup, no second machine, no taking it to another agent. The remote is the
step that makes it yours, and it can come later:

1. Create an empty **private** repo on GitHub, e.g. `okf`.
2. Give the machine a key on that repo only: print its public key
   (`cat ~/.ssh/id_ed25519.pub`) and add it in the repo's Settings → Deploy
   keys, with **Allow write access** checked. A deploy key touches this one
   repo, unlike an account key, which acts as you everywhere.
3. On Muse, also open SSH egress: Settings → Permissions → Direct network
   protocols → SSH → **Ask**. Each connection then pops an approval. While it
   is Deny, attempts die with `Connection reset by peer` and no approval
   appears. In the Muse VM, name the identity explicitly
   (`-i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes`); default lookup misses it and
   GitHub answers `Permission denied (publickey)` even with the key registered.
4. Set git identity in the repo, add the remote, first push:

   ```sh
   git -C ~/.okf config user.name "<name>"
   git -C ~/.okf config user.email "<email>"
   git -C ~/.okf remote add origin git@github.com:<user>/okf.git
   GIT_SSH_COMMAND="ssh -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes" \
     git -C ~/.okf push -u origin main
   ```

   The first push is plain git, never `okf-commit`: `okf-commit` fetches
   `origin/main` and rebases onto it, so it only works once `main` exists on
   the remote. After that first push, `okf-commit` publishes normally.

## What this touches

| | |
|---|---|
| Files written by setup | `~/.okf/` only. A file already there is never overwritten. |
| Files written afterwards | your agent writes notes in `~/.okf/` and in a project's `okf/`, following `~/.okf/rules/okf-writing.md` |
| Commands the scripts run | `git` and `python3`, inside `~/.okf` |
| Network | none, unless you add a git remote to `~/.okf`; then `okf-commit` fetches and pushes to it |
| Your agent's instruction file | not touched; setup prints the lines and you paste them |
| Secrets, other folders, other tools | not read, not written |

Read the scripts before running them: `scripts/okf-init` and the three under
`seed/` are short, plain Python with no dependencies.

Skills in the bundle:

- `itacate-grill`
- `itacate-handoff`
- `itacate-okf`
- `itacate-second-opinion`

## What you get on each agent

| Agent | Installed to | Status |
|---|---|---|
| Claude Code | `~/.claude/skills/` | skill format in daily use by the author; the installer put every skill here in a test home (2026-12-11) |
| Grok Build | `~/.grok/skills/` | the installer put every skill here in a test home and setup passed (2026-12-11); not yet loaded inside the agent |
| Codex | `~/.agents/skills/` | the installer put every skill here in a test home and setup passed (2026-12-11); not yet loaded inside the agent |
| Antigravity | `~/.gemini/config/skills/` | the installer put every skill here in a test home and setup passed (2026-12-11); not yet loaded inside the agent |
| Gemini CLI | `~/.gemini/skills/` | path from the installer's table; not part of the installer test |
| Muse | `~/workspace/custom-skills/` (copied by hand, see "Muse") | run and verified in the author's Muse VM on 2026-12-12 |
| Agents with no file system | nothing installed; paste `PASTE.md` | rules only: no scripts, no checks |

Agents not listed: the installer supports about 80; see its
[agent table](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

## Trust model

A skill is instructions your agent follows with your permissions, plus scripts.
Owning the repository does not make it safe to follow, so:

- [`permissions.json`](permissions.json) declares, per skill, what it reads,
  writes and runs. Nothing enforces it; it is there to compare with the files.
- The skills tell the agent to keep notes in `~/.okf` and a project's `okf/`,
  to interview you about a plan, to write a handoff file, and to start a
  reviewer with a clean context. That is all.
- They never tell the agent to ignore its rules or yours, to send your context
  anywhere, to run a downloaded script on its own, or to edit its instruction file.
- An agent that refuses to install this until you approve is doing its job.
- Current audit status, from the installer's audit on 2026-12-11/12 (not
  re-run since): Snyk flags `itacate-okf` critical (2 issues),
  `itacate-grill` and `itacate-second-opinion` medium, `itacate-handoff` low;
  Gen says safe, Socket reports 0 alerts. Expect a careful agent to stop and
  ask its owner before installing; that refusal is the expected path, not a
  sign the package is broken. Details: https://skills.sh/JPYeverino/itacate

## Uninstall

```sh
npx skills remove -g itacate-okf itacate-grill itacate-handoff itacate-second-opinion
```

`~/.okf` and each project's `okf/` are your notes; removing the skills leaves
them. Delete them yourself if you want them gone, and remove the pasted lines
from your agent's instruction file.

## Update

```sh
npx skills update -g
```

A pinned install stays on its tag; install the new tag to move.

Then run `okf-init` again. It updates the files you have not changed, keeps the ones you
have, and lists them with exit code 3 so you can compare. `okf-init --doctor`
reports what is missing or out of date.

## Customize

Your knowledge lives in `~/.okf` and in each project's `okf/`. Both are yours:
nothing in this bundle writes them after setup except your agent. Add your own
types to `~/.okf/glossary.md`. Do not edit the installed skill folders; an update
replaces them.

## Credits and license

MIT. The OKF file format is Google's Open Knowledge Format; `itacate-handoff` and
`itacate-grill` build on Matt Pocock's skills; the installer is Vercel's. Each is
credited with its license in [NOTICE.md](NOTICE.md).

## Limits

- Nothing checks a write automatically. The agent runs `okf-check` because the
  skill tells it to. Wiring it as a hook is up to you and your agent.
- `okf-commit` publishes to a git remote (`origin`, branch `main`). With no
  remote, the skill has the agent run `okf-gen` and `okf-check` and commit locally.
- `itacate-second-opinion` needs an agent that can start a subagent with a clean context.
- Agents with no file system get the rules, not the system. See `PASTE.md`.
- Muse: its platform checks flagged this repository as a whole on 2026-12-11
  (prompt-injection and execution-risk) and it installed nothing. An agent told to
  follow a downloaded package of instructions and scripts should ask you first;
  that is the check working. The Muse steps above were run and verified in
  the author's Muse VM on 2026-12-12.
