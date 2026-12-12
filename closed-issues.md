# Issues cerrados

Una línea por issue cerrado, el más nuevo al final: `#issue | kind | what was wrong | lesson`.

- #1 | docs | la línea de instalación del README se detiene en un selector cuando no hay terminal conectada | cada comando del README se muestra en la forma que un agente o CI puede correr: etiqueta fijada, `--skill`, `-a`, `-y`.
- #2 | install | no había ruta para Muse; el instalador no tiene destino para Muse | un agente que el instalador no conoce recibe una ruta manual en el README, marcada con quién reportó la carpeta.
- #3 | safety | un agente rechazó el repositorio y nada en él decía qué tocan los skills ni cómo revisar lo que se revisó | un paquete declara sus permisos, fija su etiqueta, trae sumas de verificación y le dice a la gente que lo pruebe primero en una carpeta desechable.
