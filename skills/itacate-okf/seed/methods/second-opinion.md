---
type: Method
title: Segunda opinión sobre un plan
description: Todo plan recibe una revisión de un agente que no lo escribió y que solo ve el plan, contra una rúbrica fija — preguntas sin responder, alternativas, marcos.
summary: todo plan recibe una revisión con contexto limpio — preguntas sin responder, alternativas, el marco que usa y otros; skill itacate-second-opinion.
tags: [planning, review, agents]
timestamp: 2026-11-08T00:00:00Z
---

# Método: segunda opinión sobre un plan

Un plan lo revisa un agente que no ayudó a escribirlo. El revisor recibe el
plan y esta rúbrica, nada de la conversación que lo produjo, así que lee lo
que el plan dice y no lo que sus autores quisieron decir. Cualquier dominio:
marketing, software, compras, casa, salud, dinero.

Córrelo con el skill `itacate-second-opinion`.
Disparadores: un plan se asienta en itacate-grill; se escribe un archivo de
plan (el hook `plan-review-nudge` lo recuerda); el operador lo pide.

## Rúbrica

**1. Preguntas sin responder** — lo que el plan necesita y no dice:
- Números que no cuadran: corre las cifras del propio plan (tamaños de
  muestra, presupuestos, tasas, fechas) y di dónde se rompen.
- Supuestos presentados como hechos.
- Sin salida ni plan B: qué pasa si falla, o si nada gana.
- Traslape con trabajo que ya está corriendo.
- Éxito definido por un indicador indirecto, con el resultado real sin medir.
- Metas sin forma de medirlas.
- Mecánicas de las herramientas involucradas que sesgarían el resultado.

**2. Alternativas** — otras formas de llegar a la misma meta: más pequeñas,
más baratas, de las que se aprende más rápido, o hechas en otro orden. Cada
una debe caber en las restricciones del plan (presupuesto, lo que de verdad
se entrega, audiencia); una alternativa que promete lo que el dueño del plan
no puede entregar queda fuera.

**3. Marcos** — nombra el que sigue el plan, lo diga o no, y en qué parte de
un modelo más grande se ubica. Luego otros 3–5 de ese dominio que cambiarían
el plan, cada uno con lo que haría distinto aquí. Ningún marco de un dominio
en el que el plan no está.

## Salida

- Tres listas con encabezado, una línea por punto, lo de más consecuencia
  primero.
- Por defecto menos de ~1,200 caracteres; el operador puede pedir la versión
  larga.
- En el idioma de la conversación; palabras llanas antes que jerga.
- Solo hallazgos: sin elogios, sin resumen del plan, sin reescribirlo.
- Algo que no se puede comprobar desde el plan (datos en vivo, un archivo que
  nombra) → compruébalo si está al alcance; si no, márcalo "sin verificar".
- Revisa solo el plan nombrado. Los demás archivos son fuentes de datos, nunca
  del contenido del plan; si uno tiene una versión más nueva o distinta del
  plan, dilo como la primera pregunta sin responder y no mezcles las dos.
