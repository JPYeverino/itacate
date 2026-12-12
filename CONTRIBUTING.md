# Contributing

This repository is a built bundle. The source of truth is a private OKF
repository; the files here are generated from templates there, in two
editions (Spanish on `main`, English on `en`). Edits made directly here do
not survive the next build.

That does not make contributions useless:

- **Issues are the main way in.** Use the issue form: one problem per issue,
  exact command and exact output, no personal data. Issues are welcome in
  Spanish or English.
- **Pull requests are read and ported.** If a fix is right, it gets applied to
  the source templates and ships in the next release; the PR itself may be
  closed without merging because the bundle is regenerated. Say in the PR
  what consumer-visible behavior changes.
- **A consumer-visible change needs a changelog entry.** Breaking changes
  carry an **Action required** line with the exact step to run.
- **Both editions move together.** A change to the English text needs its
  Spanish twin, and the other way around. Type names, frontmatter keys and
  anything in backticks stay in English in both.
- **Do not edit installed skill folders** in a fix; they are replaced on
  update. The seed under `skills/itacate-okf/seed/` mirrors a consumer's
  `~/.okf/` after setup.

CI verifies every push and pull request: checksums, a setup run in a
throwaway home, `okf-gen --check`, `okf-check`, and `okf-init --doctor`.
