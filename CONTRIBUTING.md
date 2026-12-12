# Contribuir

Este repositorio es un paquete construido. La fuente de verdad es un
repositorio privado de OKF; los archivos de aquí se generan desde plantillas
que viven allá, en dos ediciones (español en `main`, inglés en `en`). Los
cambios hechos directamente aquí no sobreviven la siguiente construcción.

Eso no vuelve inútiles las contribuciones:

- **Los issues son la entrada principal.** Usa el formulario: un problema por
  issue, comando exacto y salida exacta, sin datos personales. Los issues son
  bienvenidos en español o en inglés.
- **Los pull requests se leen y se portan.** Si un arreglo es correcto, se
  aplica a las plantillas fuente y sale en la siguiente versión; el PR puede
  cerrarse sin merge porque el paquete se regenera. Di en el PR qué
  comportamiento visible para quien instala cambia.
- **Un cambio visible para quien instala necesita entrada en el changelog.**
  Los cambios incompatibles llevan una línea **Acción requerida** con el paso
  exacto que hay que correr.
- **Las dos ediciones se mueven juntas.** Un cambio al texto en inglés necesita
  su gemelo en español, y al revés. Los nombres de tipo, las llaves del
  frontmatter y todo lo que va entre backticks se queda en inglés en las dos.
- **No edites las carpetas de skills instaladas** en un arreglo; se reemplazan
  al actualizar. La semilla en `skills/itacate-okf/seed/` refleja el `~/.okf/`
  de quien instala, después de la configuración inicial.

CI revisa cada push y pull request: sumas de verificación, una configuración
inicial en un home desechable, `okf-gen --check`, `okf-check` y
`okf-init --doctor`.
