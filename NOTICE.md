# Credits and licenses

This bundle is MIT licensed, copyright (c) 2026 Pablo Yeverino. See [LICENSE](LICENSE).
It builds on other people's work. Each is credited here under its own license.

| What | Original owner | License | How this bundle uses it |
|---|---|---|---|
| Open Knowledge Format (OKF v0.1): markdown files with YAML frontmatter, `type` required | Google, [GoogleCloudPlatform/knowledge-catalog](https://github.com/GoogleCloudPlatform/knowledge-catalog) | Apache-2.0 | The file format only. No code or text from that repository is included. "OKF" here names a knowledge base in that format; this bundle is not affiliated with or endorsed by Google. |
| `itacate-handoff` skill | Matt Pocock, [mattpocock/skills](https://github.com/mattpocock/skills) | MIT | Adapted from that repository's handoff skill: knowledge is written to the knowledge base before the handoff document. Full license text: [licenses/mattpocock-skills-MIT.txt](licenses/mattpocock-skills-MIT.txt). |
| `itacate-grill` skill | Matt Pocock, [mattpocock/skills](https://github.com/mattpocock/skills) | MIT | Builds on that repository's grilling skills (`grill-me`, `grill-with-docs`): one question at a time, each with a recommended answer. Same license text as above. |
| `skills` installer (`npx skills`) | Vercel, [vercel-labs/skills](https://github.com/vercel-labs/skills) | MIT | Not included. The README tells you to install with it. |
| Agent Skills format (`SKILL.md`) | Created by Anthropic, now maintained at the Agentic AI Foundation, [agentskills.io](https://agentskills.io) | open specification | The folder layout the skills follow. |

Everything else in the bundle (`itacate-okf`, `itacate-second-opinion`, the writing rule, the
glossary, `okf-gen`, `okf-check`, `okf-commit`, `okf-init`) is original work by Pablo Yeverino.
