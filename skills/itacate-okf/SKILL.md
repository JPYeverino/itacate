---
name: itacate-okf
description: How to read and write OKF, a typed markdown memory in ~/.okf (and okf/ in each project). Use before the first write to any okf/ folder in a session, when the user asks about OKF or agent memory that persists across sessions, when a task produced something the next session would need (a procedure done for the first time, a fix, a decision) so it gets written or proposed instead of kept in the agent's own memory, or when ~/.okf is missing and the user needs the setup command.
---

# itacate-okf

OKF states what is true now: how work gets done, what exists, what went wrong
and why. The user owns it; agents keep it current as they work, without waiting to be asked
(when: the «When» section of the writing rules). One concept per
file, each with a `type`, each listed in an index by one line. A session reads
the index and opens a file only when the task touches it.

## Setup belongs to the person

This skill does not set anything up by itself. Setup is one command the person
runs, described in the bundle's README: `scripts/okf-init` in this folder, first
with `--dry-run`. It creates `~/.okf` and prints a few lines for the person to
paste into their agent's instruction file.

- `~/.okf` is missing → say so and point the person to that command. Run it only
  when they ask you to, and show them the `--dry-run` output first.
- Never add or change lines in an instruction file (`AGENTS.md`, `CLAUDE.md` or
  the agent's own). Show the lines in `entry-point.md`; the person pastes them.
- Asked whether the setup is healthy → `scripts/okf-init --doctor` only reads and
  reports.

## Writing

- Before the first write in a session, read `~/.okf/rules/okf-writing.md`.
- Scope: swap the nouns. Still true → `~/.okf/`. Otherwise the project's `okf/`.
- Give every file a `type` from `~/.okf/glossary.md` and a one-line `summary:`.
- Never edit `log.md` or the lines between `okf-gen` markers in an index.

## After a write to ~/.okf

Nothing leaves the machine unless the person added a git remote to `~/.okf`
themselves; `okf-init` never adds one. With a remote, say what was pushed.

- `~/.okf` has an `origin` remote → `~/.okf/bin/okf-commit -m "<what>" <your paths>`.
- No remote → in `~/.okf`: `bin/okf-gen`, then `tools/okf-check/okf-check .`,
  then `git add` your paths plus `log.md` and `index.md`, and commit.
- Errors from `okf-check` are fixed before anything else.

## A project's okf/

Follow `~/.okf/playbooks/okf-project-setup.md`.

## Limits to state honestly

- Nothing runs `okf-check` on its own; run it after each write.
- Do not edit this skill's folder; an update replaces it.
