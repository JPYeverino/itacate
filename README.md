# OKF: a memory your AI agent writes and keeps clean

OKF is a folder of typed markdown files that your agent loads at the start of
every session and writes as it works: what is true now, how work gets done, what
went wrong and why. One index line per file; a file is opened only when the task
touches it. Scripts keep it clean, so the agent writes without asking.

Version 0.1.0. See [CHANGELOG.md](CHANGELOG.md).

## Install

Needs Node.js 22.20 or later (for the open `skills` installer), Python 3 and git.

```sh
npx skills add JPYeverino/itacate -g
```

The installer asks which agents to install to. To name them:

```sh
npx skills add JPYeverino/itacate -g -a claude-code -a grok -a codex -a antigravity
```

Then, in your agent, say **"set up OKF"**. The `itacate-okf` skill runs its setup script,
which creates `~/.okf` and shows the lines to add to your agent's instruction
file. It never overwrites a file that already exists.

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
| Muse and other chat-only agents | nothing installed; paste `PASTE.md` | rules only: no scripts, no checks; pasting is what third-party guides report, not tested |

Agents not listed: the installer supports about 80; see its
[agent table](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

## Update

```sh
npx skills update -g
```

Then say "set up OKF" again, or run `okf-init` from the installed `itacate-okf` skill's
`scripts/` folder. It updates the files you have not changed, keeps the ones you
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
