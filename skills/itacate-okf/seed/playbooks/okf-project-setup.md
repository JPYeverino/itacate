---
type: Playbook
title: Configuración inicial de OKF en un proyecto
description: Dale a un repo su propio okf/ (índice con bindings, glosario, bitácora, punto de entrada del agente) para que cada sesión ahí lo cargue y cada escritura se revise.
summary: 'dale a un repo su okf/: índice con bindings, glosario, bitácora, punto de entrada, revisión.'
---

# Configuración inicial de OKF en un proyecto

Resultado: un repo cuyas sesiones cargan `okf/index.md` al inicio y cuyas
escrituras a OKF pasan `okf-check`.

1. Crea `okf/index.md`:

   ```markdown
   ---
   type: Index
   title: <Project> OKF
   description: What exists in this project's OKF.
   ---

   # <Project>

   > **IMPORTANT** — before any write to okf/: ~/.okf/rules/okf-writing.md

   ## Bindings
   - Partners: <who, technical level, language>
   - Publish: <document, account, how to regenerate>
   - Lessons: transferable ones go to ~/.okf/ without asking
   ```

2. Crea `okf/glossary.md` (`type: Glossary`) para los tipos del dominio y las
   palabras que no están en `~/.okf/glossary.md`, una línea cada una:
   `- **term** — definition`.
3. Crea `okf/log.md` con un encabezado `# Log`; una línea por cambio de archivo.
4. Muestra a la persona la única línea que apunta a `okf/index.md` (un import
   donde su agente lo soporte: `@okf/index.md`) y nombra el archivo de
   instrucciones donde va (`AGENTS.md`, o el del propio agente). La persona la
   agrega; el agente no edita archivos de instrucciones.
5. Corre `~/.okf/tools/okf-check/okf-check okf`; debe imprimir `OK`.

`decisions/` y las carpetas de conceptos aparecen cuando aparece su primer
archivo.
