---
name: itacate-second-opinion
description: Revisa un plan con un subagente nuevo, de contexto limpio, contra una rúbrica fija — preguntas sin responder, alternativas, el marco que usa el plan y otros. Úsalo siempre que un plan quede resuelto (al final de itacate-grill), se escriba o se comparta un archivo de plan (DESIGN.md, PLAN.md, plans/*, *plan*.md, un PDF de plan), se dispare el hook plan-review-nudge, o el operador pida una revisión, una segunda opinión, "qué falta", huecos o alternativas en cualquier plan, en cualquier dominio.
---

# itacate-second-opinion

La rúbrica y el porqué: `~/.okf/methods/second-opinion.md`. Léelo primero.

## Pasos

1. **Consigue el plan como archivo.** Una ruta que dio el operador o un archivo
   recién escrito → úsalo. Plan solo en el chat → escríbelo textualmente en el
   scratchpad y usa esa ruta.
2. **Lanza un subagente nuevo** (herramienta Agent, `general-purpose`; nunca
   `fork`, que hereda esta conversación). El prompt lleva solo:
   - la ruta absoluta del plan y la ruta del método (`~/.okf/methods/second-opinion.md`);
   - los hechos de los que depende el plan y que no están en él, como hechos
     escuetos con rutas (p. ej. "hay un experimento en curso que prueba el
     mensaje B: <ruta>"), nunca opiniones sobre el plan;
   - el idioma y la extensión de la salida.
   Nada sobre lo que tú o el operador piensan del plan.
3. **Transmite la revisión.** Pásala tal como está escrita, recortada a la
   extensión. Luego, aparte y marcado como tuyo, agrega lo que sepas y el
   revisor no podía saber (contradice una decisión, una restricción que no
   vio). No descartes los hallazgos con argumentos; el operador decide.
4. **Ofrece los siguientes pasos** en una línea: aplicar las correcciones al
   plan, guardar una alternativa en un archivo de ideas, o copiar la revisión
   (`pbcopy`).

## No hagas

- Revisarlo tú mismo en este contexto cuando hay un subagente disponible. El
  contexto del autor ancla la revisión.
- Correrlo dos veces sobre un plan sin cambios en una misma sesión.
