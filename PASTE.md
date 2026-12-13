# OKF, for an agent with no skills folder (v0.4.0)

Paste this whole file into a chat with your agent and say: "Remember these rules
and follow them whenever you write notes for me."

This is the rules-only form. Nothing is installed: no scripts run, nothing checks
the writing, and the agent keeps the knowledge wherever it keeps memory. If your
agent has a skills folder, install the real bundle (see README).

Whether an agent keeps pasted rules across chats is up to that agent; for Muse this
rests on third-party guides and has not been tested here.

OKF is a memory your agent writes as it works: what is true now, how work gets
done, and what went wrong and why. One concept per file, each with a type, each
listed in an index with one line. The index is all the agent reads at the start;
it opens a file only when the task touches it.

---

# OKF writing rules

OKF states what is true now. Agents write it without asking; the operator owns it.
After every write, tell the operator in one line: `OKF: <action> <path> — <what>`.
Types are defined in the glossary below.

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

---

# Glossary

## Types

- **Agreement** — a standing arrangement with someone outside: terms, parties, scope.
- **Concept** — what a thing is now.
- **Decision** — what changed and why, about one line; one file per decision.
- **Flow** — a Mermaid diagram that is the contract for a process; the diagram wins over prose.
- **Glossary** — words needed to read an OKF, one line each.
- **Index** — what exists in a folder, one line and a link each.
- **Issue Record** — an append-only ledger of closed issues, one line each with its lesson.
- **Lesson** — a fact that cost something to learn.
- **Log** — file changes, one line each: date · action · path.
- **Map** — how concepts relate, beyond what one folder holds.
- **Method** — how to work.
- **Playbook** — a recipe with a known output.
- **Reference** — an outside source: link and why it matters.
- **Rule** — an if-then that must hold; states what enforces it.
- **System** — a tool a business runs on (tracker, spreadsheet, app): what it holds, where it lives, its schema.
- **Script** — card for code in `tools/`: what it does, how to run it, path.

## Words

- **OKF** — the agent's memory of how the operator's work runs; agents write it, the operator owns it.
- **binding** — a project's standing answer (partners, language, publish target), kept at the top of its `okf/index.md`.
- **noun swap** — the scope test: still true with the nouns swapped → global OKF; otherwise project.
