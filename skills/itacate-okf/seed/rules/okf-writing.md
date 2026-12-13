---
type: Rule
title: Reglas de escritura de OKF
description: Cómo escribe cualquier agente en cualquier OKF, global o de proyecto. Léelo antes de la primera escritura en una sesión.
summary: cómo escribe cualquier agente en cualquier OKF.
enforced-by: tools/okf-check/okf-check (marked [check]), bin/okf-gen (log and marked indexes), bin/okf-commit (publishing); the rest is agent judgment
---

# Reglas de escritura de OKF

OKF dice lo que es cierto ahora. Los agentes lo escriben sin preguntar; el operador es su dueño.
Después de cada escritura, avisa al operador en una línea: `OKF: <action> <path> — <what>`.
Los tipos se definen en el [glosario](../glossary.md).

## Cuándo

- Escribe a medida que el trabajo produce conocimiento, sin que te lo pidan: un procedimiento hecho por primera vez, el arreglo de un síntoma, una decisión que pesó alternativas, un hecho sobre lo que existe.
- Antes de la última respuesta de una tarea → pregúntate qué enseñó que la próxima sesión necesitaría.
- Claramente vale la pena → escríbelo y luego la línea de arriba. Si dudas → propónlo en una línea (`OKF: ¿guardo <qué> como <type>?`) en vez de quedarte callado.
- Nunca guardes conocimiento reutilizable solo en la memoria o el espacio de trabajo del propio agente; OKF es donde busca el siguiente agente.
- Si el operador dice que no → no lo vuelvas a proponer en esa sesión.

## Archivos

- Si algo existe y se puede nombrar → tiene su propio archivo, un concepto por archivo.
- Si escribes un archivo → describe lo que es ahora; nunca cómo se encontró. [check: story phrases]
- Si una cosa cambia → reescribe su archivo en el mismo lugar; sin párrafos de "actualización".
- Todo archivo tiene un `type`. [check]
- Si un `type` es nuevo → reutiliza uno existente si encaja; si no, agrégalo al glosario en la misma escritura. [check]
- Si dos tipos se confunden → únelos y registra una decisión.

## Alcance

- Intercambia los sustantivos: sigue siendo cierto → `~/.okf/`; si no, el `okf/` del proyecto. Con duda → proyecto.
- El conocimiento solo sube, reescrito en general, nunca copiado. El global nunca enlaza hacia abajo, a un proyecto.
- Los planes, PRD y diseños técnicos se quedan fuera de OKF; entra lo que es cierto después del trabajo.


## Decisiones

- Si un cambio es difícil de revertir Y sorprende sin contexto Y sopesó alternativas reales → registra una decisión.
- Un archivo por decisión: `decisions/NNNN-slug.md`, listado en `decisions/index.md`. [check: name]
- Cuerpo: más o menos una línea — qué es cierto ahora, qué reemplazó, por qué. Máximo 6 líneas, a menos que haya sido reemplazada. [check]
- El encabezado empieza con el número del archivo: `# NNNN — title`. [check]
- Si una decisión le dio forma a un concepto → enlázala.
- Si el porqué necesita un párrafo → es un concepto; dale un archivo y enlázalo.

## Publicación (~/.okf)

- Después de cada escritura en `~/.okf` → `~/.okf/bin/okf-commit -m "<what>" <paths this session wrote>`. Nombra solo tus propios archivos; un archivo borrado también se nombra.
- Nunca hagas `git add`, `commit` ni `push` a mano en `~/.okf`: muchas sesiones en varias máquinas comparten ese checkout.
- Si okf-commit reporta un conflicto → no se hizo push de nada; haz pull, rehaz la edición sobre el texto nuevo, vuelve a correrlo.

## Bitácora

- Un solo `log.md`, en la raíz del OKF. [check]
- Cada alta, modificación o borrado → una línea: `YYYY-MM-DD · added|modified|deleted · path`. [check]
- Si el índice raíz lleva el marcador `okf-gen` → `bin/okf-gen` escribe la bitácora a partir del historial de git; nunca la edites.
- Sin explicaciones; el porqué va en una decisión.
- Las líneas de más de 60 días se borran; git guarda el historial. [check]

## Índice

- Si el índice raíz lleva el marcador `okf-gen` → cada archivo declara un `summary:` de una línea en su frontmatter y `bin/okf-gen` escribe las líneas entre los marcadores; nunca las edites a mano. [check: summary]
- Cada archivo está listado en exactamente un índice, una línea y un enlace por entrada. [check: listed, one line]
- El índice raíz lista todo menos las decisiones; `decisions/` siempre tiene su propio índice y la raíz le guarda una línea. Más de 150 líneas → una carpeta recibe su propio `index.md`; la raíz guarda una línea para esa carpeta más palabras clave. [check: size]
- Si un archivo se agrega, se renombra o se borra → su línea del índice cambia en la misma escritura.
- Si borrar un índice perdería datos → muévelos a archivos de concepto.
- Una entrada marcada **IMPORTANT** se lee antes de la acción que nombra.

## Glosario

- Una palabra necesaria para entender algo, que cabe en una línea → glosario. [check: one line]
- Si ya no cabe en una línea → se vuelve un archivo de concepto; la línea se vuelve un enlace.

## Flow

- Si un proceso tiene pasos, relevos o ramas → recibe un archivo Flow con un diagrama Mermaid.
- Si la prosa y el diagrama no coinciden → gana el diagrama; arregla la prosa.
- Si el diagrama cambia → línea en la bitácora; decisión si se cumplen las condiciones.

## Rule

- Todo archivo Rule declara `enforced-by`: la ruta de una revisión, o `judgment`. [check]
