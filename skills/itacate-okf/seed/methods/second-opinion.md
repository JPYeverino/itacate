---
type: Method
title: Second opinion on a plan
description: Every plan gets a review by an agent that did not write it and sees only the plan, against one fixed rubric — unanswered questions, alternatives, frameworks.
summary: every plan gets a clean-context review — unanswered questions, alternatives, the framework it uses and others; skill itacate-second-opinion.
tags: [planning, review, agents]
timestamp: 2026-11-08T00:00:00Z
---

# Method: second opinion on a plan

A plan is reviewed by an agent that did not help write it. The reviewer gets
the plan and this rubric, nothing from the conversation that produced it, so
it reads what the plan says rather than what its authors meant. Any domain:
marketing, software, purchases, home, health, money.

Run it with the `itacate-second-opinion` skill.
Triggers: a plan settles in itacate-grill; a plan file is written (the
`plan-review-nudge` hook reminds); the operator asks.

## Rubric

**1. Unanswered questions** — what the plan needs and does not say:
- Numbers that don't add up: run the plan's own figures (sample sizes,
  budgets, rates, dates) and say where they break.
- Assumptions stated as facts.
- No exit or fallback: what happens if it fails, or nothing wins.
- Overlap with work already running.
- Success defined by a proxy, with the real outcome unmeasured.
- Goals with no way to measure them.
- Mechanics of the tools involved that would skew the result.

**2. Alternatives** — other ways to reach the same goal: smaller, cheaper,
faster to learn from, or done in a different order. Each one must fit the
plan's constraints (budget, what is actually delivered, audience); an
alternative that promises what the plan's owner can't deliver is out.

**3. Frameworks** — name the one the plan follows, stated or not, and where
in a larger model it sits. Then 3–5 others from that domain that would
change the plan, each with what it would do differently here. No framework
from a domain the plan isn't in.

## Output

- Three headed lists, one line per item, most consequential first.
- Default under ~1,200 characters; the operator can ask for the long version.
- In the language of the conversation; plain words over jargon.
- Findings only: no praise, no summary of the plan, no rewrite of it.
- Something not checkable from the plan (live data, a file it names) →
  check it if reachable, otherwise mark it "unverified".
- Review only the plan named. Other files are sources of facts, never of
  the plan's content; if one holds a newer or different version of the
  plan, say so as the first unanswered question and don't merge the two.
