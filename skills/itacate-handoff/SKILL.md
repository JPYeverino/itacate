---
name: itacate-handoff
description: Compacta la sesión actual en un documento de relevo para un agente nuevo, vaciando primero el conocimiento duradero en la base OKF. Úsalo cuando el usuario quiere limpiar el contexto, terminar la sesión ("antes de terminar la sesión", "cerremos por hoy") o pasarle el trabajo a otro agente ("haz el relevo"). Adaptado del handoff de mattpocock/skills.
argument-hint: "¿Para qué se va a usar la siguiente sesión?"
disable-model-invocation: true
---

# itacate-handoff (con OKF)

Un relevo lleva *estado de trabajo*, nunca *conocimiento*. Antes de
escribirlo, vacía todo lo duradero de la conversación en su lugar permanente:

- Conocimiento, términos y acuerdos que quedaron resueltos en esta sesión →
  archivos de concepto del `okf/` del proyecto (o `~/.okf/` si pasa la prueba
  de promoción).
- Decisiones que cumplen los tres filtros → `okf/decisions/`.
- Una entrada de sesión con fecha → `okf/log.md`.

Si dolería perderlo, no va en el relevo — va en okf/. El relevo debe poder
borrarse sin riesgo en cuanto empiece la siguiente sesión.

## Genera el documento

1. Resume: qué se estaba haciendo, los resultados clave, los siguientes pasos
   exactos (primero el más específico).
2. Refiere los artefactos por ruta o URL — archivos de okf/, commits, hojas de
   cálculo, documentos. Nunca reproduzcas su contenido.
3. Incluye un orden de lectura "empieza aquí" para el siguiente agente
   (normalmente: el okf/index.md del proyecto, luego los archivos de concepto
   relevantes, luego este relevo).
4. Recomienda qué skills debe invocar la siguiente sesión (p. ej. el skill de
   interrogatorio del proyecto).
5. Elimina secretos, tokens y cualquier dato personal que no esté ya en okf/.
6. Si se dio un argumento, trátalo como el foco de la siguiente sesión y
   estructura el documento alrededor de él.

## Dónde guardarlo

Directamente en `/tmp` — NO en el scratchpad de la sesión, NO en el espacio de
trabajo. El scratchpad de la sesión pertenece solo a esta sesión y no será
alcanzable la próxima vez; el punto de un relevo es que una sesión *distinta*
pueda encontrarlo. Los relevos son efímeros por diseño; todo lo que valía la
pena conservar ya se vació en okf/. Dile al usuario la ruta del archivo para
que pueda referirla en la siguiente sesión.
