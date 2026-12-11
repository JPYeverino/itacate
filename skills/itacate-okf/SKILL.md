---
name: itacate-okf
description: Sets up and maintains OKF, a typed markdown memory in ~/.okf (and okf/ in each project) that the agent loads every session and writes as it works. Use when the user says "set up OKF", asks for agent memory or a knowledge base that persists across sessions, when ~/.okf is missing or broken, or before the first write to any okf/ folder in a session.
---

# itacate-okf

OKF states what is true now: how work gets done, what exists, what went wrong
and why. Agents write it without asking; the user owns it. One concept per
file, each with a `type`, each listed in an index by one line. A session reads
the index and opens a file only when the task touches it.

## Set up (first time, or after an update)

1. Run `python3 scripts/okf-init` from this skill's folder. It creates `~/.okf`
   from `seed/`, never overwrites a file that is already there, and prints what
   it did. Exit 3 means it kept files the user had changed: show the list.
2. Show the user the lines in `entry-point.md` and, with their OK, add them to
   the instruction file this agent loads in every session (`AGENTS.md`,
   `CLAUDE.md` or the agent's own). Without those lines the memory never loads.
   If this agent cannot import a file with `@`, write the path as plain text
   and read `~/.okf/index.md` at the start of each session.
3. Run `python3 scripts/okf-init --doctor`. It must end with `OK`.

## Writing

- Before the first write in a session, read `~/.okf/rules/okf-writing.md`.
- Scope: swap the nouns. Still true → `~/.okf/`. Otherwise the project's `okf/`.
- Give every file a `type` from `~/.okf/glossary.md` and a one-line `summary:`.
- Never edit `log.md` or the lines between `okf-gen` markers in an index.

## After a write to ~/.okf

- `~/.okf` has an `origin` remote → `~/.okf/bin/okf-commit -m "<what>" <your paths>`.
- No remote → in `~/.okf`: `bin/okf-gen`, then `tools/okf-check/okf-check .`,
  then `git add` your paths plus `log.md` and `index.md`, and commit.
- Errors from `okf-check` are fixed before anything else.

## A project's okf/

Follow `~/.okf/playbooks/okf-project-setup.md`.

## Limits to state honestly

- Nothing runs `okf-check` on its own. If this agent supports hooks, offer to
  wire `~/.okf/tools/okf-check/okf-check --hook` after file writes.
- Do not edit this skill's folder; an update replaces it.
