# OKF: a memory your AI agent writes and keeps clean

OKF is a folder of typed markdown files that your agent loads at the start of
every session and writes as it works: what is true now, how work gets done, what
went wrong and why. One index line per file; a file is opened only when the task
touches it. Scripts keep it clean, so the agent writes without asking.

Version 0.2.0. See [CHANGELOG.md](CHANGELOG.md).

## Install

Needs Node.js 22.20 or later (for the open `skills` installer), Python 3 and git.

```sh
npx skills add JPYeverino/itacate -g
```

The installer asks which agents to install to. To name them:

```sh
npx skills add JPYeverino/itacate -g -a claude-code -a grok -a codex -a antigravity
```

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
| Muse and other chat-only agents | nothing installed; paste `PASTE.md` | rules only: no scripts, no checks; Muse refused to install the repository (see Limits) |

Agents not listed: the installer supports about 80; see its
[agent table](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

## Update

```sh
npx skills update -g
```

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
- Chat-only agents get the rules, not the system. See `PASTE.md`.
- Muse: its platform checks flagged this repository as a whole on 2026-12-11
  (prompt-injection and execution-risk) and it installed nothing. An agent told to
  follow a downloaded package of instructions and scripts should ask you first;
  that is the check working. The installer has no Muse target.
