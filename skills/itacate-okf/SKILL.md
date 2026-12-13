---
name: itacate-okf
description: Cómo leer y escribir OKF, una memoria tipada en markdown en ~/.okf (y okf/ en cada proyecto). Úsalo antes de la primera escritura a cualquier carpeta okf/ en una sesión, cuando el usuario pregunte por OKF o por memoria de agente que persiste entre sesiones, cuando una tarea produjo algo que la próxima sesión necesitaría (un procedimiento hecho por primera vez, un arreglo, una decisión) para escribirlo o proponerlo en vez de guardarlo en la memoria del propio agente, o cuando falte ~/.okf y el usuario necesite el comando de configuración inicial.
---

# itacate-okf

OKF dice lo que es cierto ahora: cómo se hace el trabajo, qué existe, qué salió
mal y por qué. El usuario es su dueño; los agentes lo mantienen al día mientras
trabajan, sin esperar a que se lo pidan (cuándo: la sección «Cuándo» de las
reglas de escritura). Un concepto por archivo, cada uno con un `type`, cada uno listado en
un índice con una línea. Una sesión lee el índice y abre un archivo solo cuando
la tarea lo toca.

## La configuración inicial es de la persona

Este skill no configura nada por sí solo. La configuración inicial es un comando
que corre la persona, descrito en el README del paquete: `scripts/okf-init` en
esta carpeta, primero con `--dry-run`. Crea `~/.okf` e imprime unas líneas para
que la persona las pegue en el archivo de instrucciones de su agente.

- Falta `~/.okf` → dilo y señala ese comando a la persona. Córrelo solo cuando
  te lo pida, y muéstrale primero la salida de `--dry-run`.
- Nunca agregues ni cambies líneas en un archivo de instrucciones (`AGENTS.md`,
  `CLAUDE.md` o el del propio agente). Muestra las líneas de `entry-point.md`;
  la persona las pega.
- Te preguntan si la configuración está sana → `scripts/okf-init --doctor` solo
  lee y reporta.

## Escribir

- Antes de la primera escritura en una sesión, lee `~/.okf/rules/okf-writing.md`.
- Alcance: intercambia los sustantivos. Sigue siendo cierto → `~/.okf/`. Si no,
  el `okf/` del proyecto.
- Da a cada archivo un `type` de `~/.okf/glossary.md` y un `summary:` de una
  línea.
- Nunca edites `log.md` ni las líneas entre los marcadores `okf-gen` de un
  índice.

## Después de escribir en ~/.okf

Nada sale de la máquina a menos que la persona misma haya agregado un remoto de
git a `~/.okf`; `okf-init` nunca agrega uno. Con un remoto, di a qué se le hizo
push.

- `~/.okf` tiene un remoto `origin` → `~/.okf/bin/okf-commit -m "<what>" <your paths>`.
- Sin remoto → en `~/.okf`: `bin/okf-gen`, luego `tools/okf-check/okf-check .`,
  luego `git add` de tus rutas más `log.md` e `index.md`, y haz commit.
- Los errores de `okf-check` se arreglan antes que cualquier otra cosa.

## El okf/ de un proyecto

Sigue `~/.okf/playbooks/okf-project-setup.md`.

## Límites que se dicen con honestidad

- Nada corre `okf-check` por sí solo; córrelo después de cada escritura.
- No edites la carpeta de este skill; una actualización la reemplaza.
