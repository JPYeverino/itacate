---
name: itacate-second-opinion
description: Review a plan with a fresh, clean-context subagent against a fixed rubric — unanswered questions, alternatives, the framework the plan uses and others. Use whenever a plan settles (end of itacate-grill), a plan file (DESIGN.md, PLAN.md, plans/*, *plan*.md, a plan PDF) is written or shared, the plan-review-nudge hook fires, or the operator asks for a review, second opinion, "what's missing", gaps or alternatives in any plan, in any domain.
---

# itacate-second-opinion

Rubric and why: `~/.okf/methods/second-opinion.md`. Read it first.

## Steps

1. **Get the plan as a file.** A path the operator gave or a file just written → use
   it. Plan only in chat → write it verbatim to the scratchpad and use that path.
2. **Spawn one fresh subagent** (Agent tool, `general-purpose`; never `fork`,
   which inherits this conversation). The prompt carries only:
   - the plan's absolute path and the method's path (`~/.okf/methods/second-opinion.md`);
   - facts the plan depends on that aren't in it, as bare facts with paths
     (e.g. "an experiment testing message B is running: <path>"), never
     opinions about the plan;
   - the output language and length.
   Nothing about what you or the operator think of the plan.
3. **Relay the review.** Pass it on as written, trimmed to the length. Then,
   separately and marked as yours, add anything you know that the reviewer
   couldn't (it contradicts a decision, a constraint it didn't see). Don't
   argue findings away; the operator decides.
4. **Offer next steps** in one line: apply fixes to the plan, park an
   alternative in an ideas file, or copy the review (`pbcopy`).

## Don't

- Review it yourself in this context when a subagent is available. The
  author's context anchors the review.
- Run it twice on an unchanged plan in one session.
