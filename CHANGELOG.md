# Changelog

For people who installed the bundle. A **Breaking** entry carries an
**Action required** line with the exact step to run.

## 0.2.3

### Added
- README: a Muse section written for the agent: inspect and ask the owner, copy
  the pinned release into `~/workspace/custom-skills/`, check that the skills are
  found, leave setup to the person, update and uninstall (#4).

### Fixed
- The agent table sent Muse to `PASTE.md` while the install section gave a copy
  path. The table now matches; `PASTE.md` is for agents with no file system.

## 0.2.2

From Snyk's audit of `itacate-okf` on skills.sh (E004, W013).

### Fixed
- `okf-commit` ran the `okf-check` copy it had just fetched from the remote. It
  now runs the copy already on the machine, so nothing fetched is executed.
  **Action required:** existing installs keep their old `~/.okf/bin/okf-commit`;
  rerun `scripts/okf-init` (it reports the file if you changed it).
- The project-setup playbook told the agent to add a line to the repo's
  instruction file, against `permissions.json`. The agent now shows the line and
  the person adds it.

### Changed
- `itacate-okf` states that nothing is pushed without a remote the person added,
  and that the agent reports each push.

## 0.2.1

### Added
- `permissions.json`: what each skill reads, writes and runs.
- `SHA256SUMS`, and README commands pinned to the release tag.
- README: list without installing, throwaway-folder trial, a command that runs
  with no terminal, a manual path for Muse, the trust model, uninstall.
- An issue form and `closed-issues.md`.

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
