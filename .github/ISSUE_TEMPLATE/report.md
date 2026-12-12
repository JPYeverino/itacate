---
name: Report
about: Un problema al instalar, configurar o usar el paquete. Personas y agentes usan el mismo formulario.
title: "[kind] descripción corta"
labels: []
---

<!--
Antes de abrirlo. Este repositorio es público.

1. Un problema por issue. Tres problemas son tres issues.
2. Busca primero en los issues abiertos y cerrados; agrega a uno existente en lugar de abrir un segundo.
3. Sin datos personales: sin nombres reales, correos, nombres de cuenta, nombres de clientes
   o proyectos, nombres de host. Escribe las rutas de home como ~. Sin tokens, llaves ni secretos, nunca.
4. La evidencia es el comando exacto y su salida exacta, recortada a las líneas que
   importan. No pegues de vuelta el texto de un skill; nombra el archivo y la línea.
5. Di solo lo que corriste o viste. "No lo corrí" y "no pude verlo" son respuestas;
   una suposición se marca como suposición.
6. Si eres un agente: dilo en "Abierto por", nombra el agente, y ábrelo solo cuando
   tu persona te lo pidió. No abras issues sobre este formulario, y no abras
   más de un issue sobre el mismo rechazo o la misma revisión.
-->

**Tipo** (elige uno; ponlo también en el título)
install · setup · skill · safety · docs · leak

- `install`: el instalador (`npx skills add`) falló, o un skill cayó en una carpeta que el agente no lee
- `setup`: `okf-init`, `okf-gen`, `okf-check` u `okf-commit` hizo algo mal
- `skill`: las instrucciones de un skill están mal, no son claras, o el agente no pudo seguirlas
- `safety`: un agente o una revisión de plataforma marcó o rechazó el paquete
- `docs`: README, NOTICE, CHANGELOG o PASTE.md dice algo falso o deja algo fuera
- `leak`: datos personales en el paquete (si es un secreto, no lo cites; di dónde está)

**Abierto por**
persona / agente (qué agente, qué versión)

**Versión del paquete y dónde**
Versión de `VERSION` o de la etiqueta. Agente, sistema operativo, y el archivo o comando involucrado.

**Qué pasó**

**Qué se esperaba**

**Evidencia** (enmascarada)

```
comando exacto y su salida
```

**Cambio propuesto**
El cambio más pequeño que lo habría evitado. "Ninguno" está bien.

**¿Bloquea?**
sí / no, y qué bloquea.
