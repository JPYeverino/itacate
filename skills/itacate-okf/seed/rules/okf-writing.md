---
type: Rule
title: OKF writing rules
description: How any agent writes to any OKF, global or project. Read before the first write in a session.
summary: how any agent writes to any OKF.
enforced-by: tools/okf-check/okf-check (marked [check]), bin/okf-gen (log and marked indexes), bin/okf-commit (publishing); the rest is agent judgment
---

# OKF writing rules

OKF states what is true now. Agents write it without asking; the operator owns it.
After every write, tell the operator in one line: `OKF: <action> <path> — <what>`.
Types are defined in [glossary](../glossary.md).

## When

- Write as the work produces knowledge, without being asked: a procedure done for the first time, the fix for a symptom, a decision that weighed alternatives, a fact about what exists.
- Before the last reply of a task → ask what it taught that the next session would need.
- Clearly worth keeping → write it, then the one line above. Unsure → propose it in one line (`OKF: save <what> as a <type>?`) instead of staying silent.
- Never keep reusable knowledge only in the agent's own memory or workspace; OKF is where the next agent looks.
- The owner says no → don't propose it again in that session.

## Files

- If something exists and can be named → it gets its own file, one concept per file.
- If writing a file → describe what it is now; never how it was found. [check: story phrases]
- If a thing changes → rewrite its file in place; no "update" paragraphs.
- Every file has a `type`. [check]
- If a `type` is new → reuse an existing one if it fits; otherwise add it to the glossary in the same write. [check]
- If two types blur → merge them and record a decision.

## Scope

- Swap the nouns: still true → `~/.okf/`; otherwise the project's `okf/`. Unsure → project.
- Knowledge moves only up, rewritten general, never copied. Global never links down to a project.
- Plans, PRDs and technical designs stay out of OKF; what's true after the work goes in.


## Decisions

- If a change is hard to reverse AND surprising without context AND weighed real alternatives → record a decision.
- One file per decision: `decisions/NNNN-slug.md`, listed in `decisions/index.md`. [check: name]
- Body: about one line — what's true now, what it replaced, why. At most 6 lines unless superseded. [check]
- Heading starts with the file's number: `# NNNN — title`. [check]
- If a concept was shaped by a decision → link to it.
- If the why needs a paragraph → it's a concept; give it a file and link it.

## Publishing (~/.okf)

- After every write to `~/.okf` → `~/.okf/bin/okf-commit -m "<what>" <paths this session wrote>`. Name only your own files; a deleted file is named too.
- Never `git add`, `commit` or `push` in `~/.okf` by hand: many sessions on several machines share that checkout.
- If okf-commit reports a conflict → nothing was pushed; pull, redo the edit on the new text, rerun.

## Log

- One `log.md`, at the OKF root. [check]
- Every add, modify or delete → one line: `YYYY-MM-DD · added|modified|deleted · path`. [check]
- If the root index carries the `okf-gen` marker → `bin/okf-gen` writes the log from git history; never edit it.
- No explanations; the why belongs in a decision.
- Lines older than 60 days get deleted; git keeps the history. [check]

## Index

- If the root index carries the `okf-gen` marker → every file states a one-line `summary:` in its frontmatter and `bin/okf-gen` writes the lines between the markers; never edit them by hand. [check: summary]
- Every file is listed in exactly one index, one line and a link per entry. [check: listed, one line]
- The root index lists everything except decisions; `decisions/` always has its own index and the root keeps one line for it. Over 150 lines → a folder gets its own `index.md`; the root keeps one line for that folder plus keywords. [check: size]
- If a file is added, renamed or deleted → its index line changes in the same write.
- If deleting an index would lose facts → move them into concept files.
- An entry marked **IMPORTANT** is read before the action it names.

## Glossary

- A word needed to understand something, fitting one line → glossary. [check: one line]
- If it outgrows one line → it becomes a concept file; the line becomes a link.

## Flow

- If a process has steps, handoffs or branches → it gets a Flow file with a Mermaid diagram.
- If prose and diagram disagree → the diagram wins; fix the prose.
- If the diagram changes → log line; decision if the gates hold.

## Rule

- Every Rule file states `enforced-by`: a check's path, or `judgment`. [check]
