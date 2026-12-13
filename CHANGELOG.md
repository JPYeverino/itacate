# Changelog

Para quienes instalaron el paquete. Una entrada **Incompatible** lleva una
línea **Acción requerida** con el paso exacto que hay que correr.

## 0.4.0

### Agregado
- Las reglas de escritura ganan una sección **Cuándo**: los agentes escriben
  OKF a medida que el trabajo produce conocimiento, sin que se lo pidan, y lo
  proponen en una línea cuando dudan, en vez de guardarlo en su propia
  memoria o espacio de trabajo. El skill itacate-okf también se activa cuando
  una tarea produjo algo que la próxima sesión necesitaría.

**Acción requerida:** corre `scripts/okf-init` (actualiza
`~/.okf/rules/okf-writing.md` si no lo editaste; si lo editaste, te avisa y
copias la sección «Cuándo» a mano). En el archivo de instrucciones de tu
agente, cambia "los agentes lo escriben, siguiendo" por "los agentes lo
escriben mientras trabajan, sin que se lo pida, siguiendo". Muse y otros
agentes sin carpeta de skills: vuelve a pegar el nuevo `PASTE.md`.

## 0.3.3

### Corregido
- Frases de relato en español en `okf-check`: la lista de 0.3.2 no traía las
  formas impersonales con las que el español narra de verdad (`se descubrió
  que`, `se encontró que`, `se observó`, `terminó siendo`, `hace unos
  meses`, `correccion` sin acento). Ahora sale la lista completa de
  equivalentes; el comportamiento en inglés no cambia y el OKF del autor
  sigue pasando sin falsos positivos.

## 0.3.2

### Agregado
- El índice de la semilla registra el idioma de escritura como binding: el
  OKF de la edición en español se escribe en español, el de la edición en
  inglés en inglés. La conversación puede ser en cualquier idioma; los
  archivos se quedan en el idioma del binding a menos que el dueño cambie la
  línea. Un `~/.okf/index.md` existente nunca se sobrescribe, así que agrega
  la línea a mano para adoptarlo.
- `okf-check` también conoce las frases de relato en español; el límite de
  0.3.0 desaparece. El comportamiento en inglés no cambia.
- README: estado actual de la auditoría en el modelo de confianza (Snyk
  crítico en `itacate-okf` al 2026-12-11/12) y un ejemplo ficticio de un
  índice lleno y un archivo de lección.
- `CONTRIBUTING.md` y un workflow de CI que revisa las sumas de verificación
  y corre la configuración inicial en un home desechable en cada push y pull
  request.

## 0.3.1

### Agregado
- README: "¿Todavía sin remoto? Agrégalo después" — empieza local con la
  semilla y luego conecta un repo privado vacío de GitHub con una deploy key
  con escritura; en Muse, salida SSH en Ask y la identidad ssh explícita. El
  primer push es git plano; `okf-commit` publica después de que `main` existe
  en el remoto.

### Corregido
- Afirmaciones de Muse en el README: la ruta de copia, `okf-init`, el clon
  por SSH, los symlinks de skills y un push con `okf-commit` se corrieron y se
  revisaron en la VM de Muse del autor el 2026-12-12; el README y la tabla de
  agentes ya no dicen "reportado, no corrido".
- `PASTE.md`: el enlace al glosario desde la regla de escritura apuntaba a
  `../glossary.md`, que no existe en la raíz del paquete; ahora apunta al
  glosario agregado en el mismo archivo.

## 0.3.0

### Incompatible
- La edición principal ahora está en español: el README, los cuatro skills, las
  reglas, el glosario, el playbook y el método de la semilla, y lo que imprime
  `okf-init`. Las etiquetas `vX.Y.Z` en `main` instalan español. El inglés
  sigue en la rama `en`, con etiquetas `vX.Y.Z-en`.
  **Acción requerida:** para seguir en inglés, instala y actualiza desde la
  etiqueta `-en`: `npx skills add JPYeverino/itacate@v0.3.0-en -g --skill '*' -y`. Si
  actualizas desde una etiqueta normal y luego corres `okf-init`, los archivos
  de `~/.okf` que nunca cambiaste se reemplazan por su versión en español; los
  que cambiaste se conservan.

### Límites
- La revisión de frases de relato de `okf-check` solo conoce frases en inglés;
  en un OKF en español esa revisión no encuentra nada.
- Los nombres de tipo (`Playbook`, `Method`, `Rule`, ...) y las llaves del
  frontmatter siguen en inglés en las dos ediciones, porque los scripts los leen.

## 0.2.3

### Agregado
- README: una sección de Muse escrita para el agente: inspeccionar y preguntar
  al dueño, copiar la versión fijada a `~/workspace/custom-skills/`, revisar que
  los skills se encuentran, dejar la configuración inicial a la persona,
  actualizar y desinstalar (#4).

### Corregido
- La tabla de agentes mandaba a Muse a `PASTE.md` mientras la sección de
  instalación daba una ruta de copia. La tabla ahora coincide; `PASTE.md` es
  para agentes sin sistema de archivos.

## 0.2.2

De la auditoría de Snyk a `itacate-okf` en skills.sh (E004, W013).

### Corregido
- `okf-commit` corría la copia de `okf-check` que acababa de traer del remoto.
  Ahora corre la copia que ya está en la máquina, así que no se ejecuta nada
  traído.
  **Acción requerida:** las instalaciones existentes conservan su
  `~/.okf/bin/okf-commit` viejo; vuelve a correr `scripts/okf-init` (reporta el
  archivo si lo cambiaste).
- El playbook de configuración de proyecto le decía al agente que agregara una
  línea al archivo de instrucciones del repo, contra `permissions.json`. Ahora
  el agente muestra la línea y la persona la agrega.

### Cambiado
- `itacate-okf` declara que no se hace push de nada sin un remoto que la persona
  haya agregado, y que el agente reporta cada push.

## 0.2.1

### Agregado
- `permissions.json`: qué lee, qué escribe y qué corre cada skill.
- `SHA256SUMS`, y comandos del README fijados a la etiqueta de la versión.
- README: listar sin instalar, prueba en carpeta desechable, un comando que
  corre sin terminal, una ruta manual para Muse, el modelo de confianza,
  desinstalar.
- Un formulario de issues y `closed-issues.md`.

## 0.2.0

### Incompatible
- La configuración inicial la corre la persona, no el agente. `itacate-okf` ya
  no le dice al agente que corra `okf-init` ni que edite su archivo de
  instrucciones.
  **Acción requerida:** ninguna si `~/.okf` ya existe. Instalaciones nuevas:
  corre los dos comandos de `okf-init` del README.

### Agregado
- README: "Qué toca esto" (archivos, comandos, red).

## 0.1.0

### Agregado
- Skill `itacate-okf`: configura `~/.okf` (regla de escritura, glosario, índice,
  `okf-gen`, `okf-check`, `okf-commit`) con `scripts/okf-init`; nunca
  sobrescribe un archivo que ya está ahí.
- Skills `itacate-grill`, `itacate-handoff`, `itacate-second-opinion`.
- `PASTE.md` para agentes sin carpeta de skills.
- `LICENSE` (MIT) y `NOTICE.md`, con crédito a cada dueño original bajo su
  licencia.
