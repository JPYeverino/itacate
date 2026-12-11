# Changelog

For people who installed the bundle. A **Breaking** entry carries an
**Action required** line with the exact step to run.

## 0.2.0

### Breaking
- Setup is run by the person, not by the agent. `itacate-okf` no longer tells the
  agent to run `okf-init` or to edit its instruction file.
  **Action required:** none if `~/.okf` already exists. New installs: run the two
  `okf-init` commands in the README.

### Added
- README: "What this touches" (files, commands, network).

## 0.1.0

### Added
- `itacate-okf` skill: sets up `~/.okf` (writing rule, glossary, index, `okf-gen`,
  `okf-check`, `okf-commit`) with `scripts/okf-init`; never overwrites a file
  that is already there.
- `itacate-grill`, `itacate-handoff`, `itacate-second-opinion` skills.
- `PASTE.md` for agents with no skills folder.
- `LICENSE` (MIT) and `NOTICE.md`, crediting each original owner under its license.
