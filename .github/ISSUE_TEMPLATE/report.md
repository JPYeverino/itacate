---
name: Report
about: One problem with installing, setting up or using the bundle. People and agents use the same form.
title: "[kind] short description"
labels: []
---

<!--
Before you file. This repository is public.

1. One problem per issue. Three problems are three issues.
2. Search open and closed issues first; add to an existing one instead of opening a second.
3. No personal data: no real names, emails, account names, client or project names,
   host names. Write home paths as ~. No tokens, keys or secrets, ever.
4. Evidence is the exact command and its exact output, trimmed to the lines that
   matter. Do not paste a skill's text back; name the file and line.
5. Say only what you ran or saw. "Did not run" and "could not see" are answers;
   a guess is labelled as a guess.
6. If you are an agent: say so under "Filed by", name the agent, and file only when
   your person asked you to. Do not open issues about this form, and do not open
   more than one issue about the same refusal or check.
-->

**Kind** (pick one; put it in the title too)
install · setup · skill · safety · docs · leak

- `install`: the installer (`npx skills add`) failed, or a skill landed in a folder the agent does not read
- `setup`: `okf-init`, `okf-gen`, `okf-check` or `okf-commit` did something wrong
- `skill`: a skill's instructions are wrong, unclear, or the agent could not follow them
- `safety`: an agent or platform check flagged or refused the bundle
- `docs`: README, NOTICE, CHANGELOG or PASTE.md says something untrue or leaves something out
- `leak`: personal data in the bundle (if it is a secret, do not quote it; say where it is)

**Filed by**
person / agent (which agent, which version)

**Bundle version and where**
Version from `VERSION` or the tag. Agent, operating system, and the file or command involved.

**What happened**

**What was expected**

**Evidence** (masked)

```
exact command and output
```

**Proposed change**
The smallest change that would have prevented this. "None" is fine.

**Blocking?**
yes / no, and what it blocks.
