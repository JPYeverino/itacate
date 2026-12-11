---
name: itacate-grill
description: Relentless one-question-at-a-time interview that tests a plan against what OKF already knows, before acting, and writes what settles into OKF as it settles. Use when planning something, sharpening a decision, exploring a business or domain, or when the user asks to be grilled.
---

# itacate-grill: grill with OKF

Interview the user about a plan until shared understanding is reached, testing it
against what OKF already holds — before acting, so nothing has to be reconciled
afterward.

## Before the first question

- The global and project OKF indexes are loaded at session start. Open every
  listed file the plan touches; those are the facts the plan must survive.
- Bindings (partners, language, publish target) are at the top of the project's
  `okf/index.md`. Never ask what a binding already answers.

## Interview loop

- Ask ONE question at a time. Never batch questions.
- Every question carries a recommended answer and the reason for it.
- Research discoverable facts yourself (files, Drive, web) — only judgment calls
  and preferences go to the user.
- Challenge vague or overloaded terms at once; propose the canonical term.
- Test boundaries with concrete scenarios
  ("A client returns unsold product — which log records that, and as what?").
- If the plan contradicts OKF, say so and name the file.
- Do not act on conclusions until the user confirms shared understanding.

## Capture

Write into OKF the moment an answer settles — never as a batch at the end —
following `~/.okf/rules/okf-writing.md` (read it before the first write).

## When the plan settles

Once the operator confirms shared understanding, run the `itacate-second-opinion` skill on the
plan (written to a file first). Its review goes to the operator before anything is acted on.

## Publish for humans

After a session that materially changes a project's `okf/`, regenerate the
partner-readable document named in its bindings: plain language, the partner's
language, no frontmatter or jargon, headed "generated from okf/ on <date>".
The document is a copy; git is the source of truth. Never edit it directly.

## No bindings yet

If the project's `okf/index.md` has no Bindings section, offer at the end of the
first session to add one with the standing answers that emerged. New project with
no `okf/` at all → follow `~/.okf/playbooks/okf-project-setup.md`.
