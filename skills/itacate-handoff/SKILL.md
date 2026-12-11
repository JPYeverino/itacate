---
name: itacate-handoff
description: Compact the current session into a handoff document for a fresh agent, flushing durable knowledge into the OKF base first. Use when the user wants to clear context, end a session, or pass work to another agent. Adapted from mattpocock/skills' handoff.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

# itacate-handoff (OKF-aware)

A handoff carries *working state*, never *knowledge*. Before writing it, flush
everything durable out of the conversation into its permanent home:

- Knowledge, terms, agreements that settled this session → project `okf/`
  concept files (or `~/.okf/` if it passes the promotion test).
- Decisions meeting the three gates → `okf/decisions/`.
- A dated session entry → `okf/log.md`.

If it would hurt to lose it, it does not belong in the handoff — it belongs in
okf/. The handoff should be safe to delete the moment the next session starts.

## Generate the document

1. Summarize: what was being done, key outcomes, exact next steps (most
   specific first).
2. Reference artifacts by path or URL — okf/ files, commits, sheets, docs.
   Never reproduce their content.
3. Include a "start here" reading order for the next agent (typically:
   project okf/index.md, then the relevant concept files, then this handoff).
4. Recommend which skills the next session should invoke (e.g. the project's
   grill skill).
5. Redact secrets, tokens, and any personal data not already in okf/.
6. If an argument was provided, treat it as the next session's focus and
   structure the document around it.

## Where to save

`/tmp` directly — NOT the session scratchpad, NOT the workspace. The session
scratchpad is scoped to this one session and won't be reachable next time;
the whole point of a handoff is that a *different* session can find it.
Handoffs are ephemeral by design; anything worth keeping was already flushed
to okf/. Tell the user the file path so they can reference it in the next
session.
