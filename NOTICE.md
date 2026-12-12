# Créditos y licencias

Este paquete tiene licencia MIT, copyright (c) 2026 Pablo Yeverino. Ve [LICENSE](LICENSE).
Se basa en el trabajo de otras personas. Cada una tiene su crédito aquí bajo su propia licencia.

| Qué | Dueño original | Licencia | Cómo lo usa este paquete |
|---|---|---|---|
| Open Knowledge Format (OKF v0.1): archivos markdown con frontmatter YAML, `type` obligatorio | Google, [GoogleCloudPlatform/knowledge-catalog](https://github.com/GoogleCloudPlatform/knowledge-catalog) | Apache-2.0 | Solo el formato de archivo. No se incluye código ni texto de ese repositorio. "OKF" aquí nombra una base de conocimiento en ese formato; este paquete no está afiliado a Google ni respaldado por Google. |
| Skill `itacate-handoff` | Matt Pocock, [mattpocock/skills](https://github.com/mattpocock/skills) | MIT | Adaptado del skill de handoff de ese repositorio: el conocimiento se escribe en la base de conocimiento antes del documento de relevo. Texto completo de la licencia: [licenses/mattpocock-skills-MIT.txt](licenses/mattpocock-skills-MIT.txt). |
| Skill `itacate-grill` | Matt Pocock, [mattpocock/skills](https://github.com/mattpocock/skills) | MIT | Se basa en los skills de interrogatorio de ese repositorio (`grill-me`, `grill-with-docs`): una pregunta a la vez, cada una con una respuesta recomendada. Mismo texto de licencia que arriba. |
| Instalador `skills` (`npx skills`) | Vercel, [vercel-labs/skills](https://github.com/vercel-labs/skills) | MIT | No se incluye. El README te dice que instales con él. |
| Formato Agent Skills (`SKILL.md`) | Creado por Anthropic, ahora mantenido en la Agentic AI Foundation, [agentskills.io](https://agentskills.io) | especificación abierta | La estructura de carpetas que siguen los skills. |

Todo lo demás en el paquete (`itacate-okf`, `itacate-second-opinion`, la regla de escritura, el
glosario, `okf-gen`, `okf-check`, `okf-commit`, `okf-init`) es trabajo original de Pablo Yeverino.
