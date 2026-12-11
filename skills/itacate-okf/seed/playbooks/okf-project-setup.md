---
type: Playbook
title: OKF project setup
description: Give a repo its own okf/ (index with bindings, glossary, log, agent entry point) so every session there loads it and every write is checked.
summary: 'give a repo its okf/: index with bindings, glossary, log, entry point, check.'
---

# OKF project setup

Output: a repo whose sessions load `okf/index.md` at start and whose OKF writes
pass `okf-check`.

1. Create `okf/index.md`:

   ```markdown
   ---
   type: Index
   title: <Project> OKF
   description: What exists in this project's OKF.
   ---

   # <Project>

   > **IMPORTANT** — before any write to okf/: ~/.okf/rules/okf-writing.md

   ## Bindings
   - Partners: <who, technical level, language>
   - Publish: <document, account, how to regenerate>
   - Lessons: transferable ones go to ~/.okf/ without asking
   ```

2. Create `okf/glossary.md` (`type: Glossary`) for domain types and words not
   in `~/.okf/glossary.md`, one line each: `- **term** — definition`.
3. Create `okf/log.md` with a `# Log` heading; one line per file change.
4. Show the person the one line that points to `okf/index.md` (an import where
   their agent supports one: `@okf/index.md`) and name the instruction file it
   belongs in (`AGENTS.md`, or the agent's own). The person adds it; the agent
   does not edit instruction files.
5. Run `~/.okf/tools/okf-check/okf-check okf`; it must print `OK`.

`decisions/` and concept folders appear when their first file does.
