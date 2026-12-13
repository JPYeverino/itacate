# Changelog

For people who installed the bundle. A **Breaking** entry carries an
**Action required** line with the exact step to run.

## 0.4.0

### Added
- The writing rules gain a **When** section: agents write OKF as the work
  produces knowledge, without being asked, and propose in one line when
  unsure, instead of keeping it in their own memory or workspace. The
  itacate-okf skill also triggers when a task produced something the next
  session would need.

**Action required:** run `scripts/okf-init` (it updates
`~/.okf/rules/okf-writing.md` if you haven't edited it; if you have, it
says so and you copy the «When» section by hand). In your agent's
instruction file, replace "agents write it, following" with "agents write
it as they work, without being asked, following". Muse and other agents
without a skills folder: paste the new `PASTE.md` again.

## 0.3.3

### Fixed
- `okf-check` Spanish story phrases: the 0.3.2 list missed the impersonal
  forms Spanish actually narrates with (`se descubrió que`, `se encontró
  que`, `se observó`, `terminó siendo`, `hace unos meses`, accentless
  `correccion`). The full equivalent list ships now; English behavior is
  unchanged and the author's own OKF still passes with no false positives.

## 0.3.2

### Added
- The seed index records the writing language as a binding: the Spanish
  edition's OKF is written in Spanish, the English edition's in English.
  Conversation can be any language; files stay in the bound language unless
  the owner changes the line. Existing `~/.okf/index.md` files are never
  overwritten, so add the line by hand to adopt it.
- `okf-check` knows Spanish storytelling phrases too; the 0.3.0 limit is
  gone. English behavior is unchanged.
- README: current audit status in the trust model (Snyk critical on
  `itacate-okf` as of 2026-12-11/12), and a fictional example of a filled
  index and one lesson file.
- `CONTRIBUTING.md` and a CI workflow that verifies checksums and runs setup
  in a throwaway home on every push and pull request.

## 0.3.1

### Added
- README: "No remote yet? Add one later" — start local with the seed, then
  connect an empty private GitHub repo with a write deploy key; on Muse, SSH
  egress to Ask and the explicit ssh identity. First push is plain git;
  `okf-commit` publishes after `main` exists on the remote.

### Fixed
- README Muse claims: the copy path, `okf-init`, SSH clone, skill symlinks
  and an `okf-commit` push were run and verified in the author's Muse VM on
  2026-12-12; the README and agent table no longer say "reported, not run".
- `PASTE.md`: the glossary link from the writing rule pointed at
  `../glossary.md`, which does not exist at the bundle root; it now points at
  the glossary appended in the same file.

## 0.3.0

### Breaking
- The main edition is now in Spanish: the README, the four skills, the rules,
  glossary, playbook and method in the seed, and what `okf-init` prints. Tags
  `vX.Y.Z` on `main` install Spanish. English continues on the `en` branch
  under tags `vX.Y.Z-en`.
  **Action required:** to stay in English, install and update from the `-en`
  tag: `npx skills add JPYeverino/itacate@v0.3.0-en -g --skill '*' -y`. If you update from
  a plain tag and then run `okf-init`, the files in `~/.okf` that you never
  changed are replaced by their Spanish versions; the ones you changed are kept.

### Limits
- `okf-check`'s check for storytelling phrases only knows English phrases; in a
  Spanish OKF that one check finds nothing.
- Type names (`Playbook`, `Method`, `Rule`, ...) and frontmatter keys stay in
  English in both editions, because the scripts read them.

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
