---
name: itacate-grill
description: Interrogatorio implacable, una pregunta a la vez, que pone a prueba un plan contra lo que OKF ya sabe, antes de actuar, y escribe en OKF lo que queda resuelto conforme se resuelve. Úsalo cuando el usuario está planeando algo, quiere afinar una decisión, explorar un negocio o un dominio, o cuando pide que lo interroguen ("interrógame", "cuestiona mi plan", "hazme preguntas difíciles").
---

# itacate-grill: interrogar con OKF

Entrevista al usuario sobre un plan hasta llegar a un entendimiento compartido,
poniéndolo a prueba contra lo que OKF ya contiene — antes de actuar, para que
no haya nada que reconciliar después.

## Antes de la primera pregunta

- Los índices de OKF, el global y el del proyecto, se cargan al inicio de la
  sesión. Abre cada archivo listado que el plan toque; esos son los hechos a
  los que el plan debe sobrevivir.
- Los bindings (socios, idioma, destino de publicación) están al inicio del
  `okf/index.md` del proyecto. Nunca preguntes lo que un binding ya responde.

## Ciclo de la entrevista

- Haz UNA pregunta a la vez. Nunca juntes preguntas.
- Cada pregunta lleva una respuesta recomendada y la razón.
- Investiga tú mismo los hechos que se pueden averiguar (archivos, Drive, web)
  — al usuario solo le llegan las decisiones de criterio y las preferencias.
- Cuestiona de inmediato los términos vagos o sobrecargados; propón el término
  canónico.
- Prueba los límites con escenarios concretos
  ("Un cliente devuelve producto sin vender — ¿qué bitácora lo registra, y
  como qué?").
- Si el plan contradice a OKF, dilo y nombra el archivo.
- No actúes sobre las conclusiones hasta que el usuario confirme el
  entendimiento compartido.

## Captura

Escribe en OKF en el momento en que una respuesta queda resuelta — nunca en
lote al final — siguiendo `~/.okf/rules/okf-writing.md` (léelo antes de la
primera escritura).

## Cuando el plan queda resuelto

Una vez que el operador confirme el entendimiento compartido, corre el skill
`itacate-second-opinion` sobre el plan (escrito primero en un archivo). Su
revisión le llega al operador antes de que se actúe sobre cualquier cosa.

## Publicar para humanos

Después de una sesión que cambie de fondo el `okf/` de un proyecto, regenera el
documento legible para los socios que se nombra en sus bindings: lenguaje
llano, el idioma del socio, sin frontmatter ni jerga, con el encabezado
"generado a partir de okf/ el <fecha>". El documento es una copia; git es la
fuente de verdad. Nunca lo edites directamente.

## Aún sin bindings

Si el `okf/index.md` del proyecto no tiene una sección Bindings, ofrece al
final de la primera sesión agregar una con las respuestas permanentes que
surgieron. Proyecto nuevo sin ningún `okf/` → sigue
`~/.okf/playbooks/okf-project-setup.md`.
