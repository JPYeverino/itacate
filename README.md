# OKF: una memoria que tu agente de IA escribe y mantiene limpia

OKF es una carpeta de archivos markdown con tipo que tu agente carga al inicio
de cada sesión y escribe mientras trabaja: qué es cierto ahora, cómo se hace el
trabajo, qué salió mal y por qué. Una línea de índice por archivo; un archivo se
abre solo cuando la tarea lo toca. Unos scripts la mantienen limpia, así que el
agente escribe sin preguntar.

Versión 0.3.3. Ve [CHANGELOG.md](CHANGELOG.md).

Esta es la edición en español, la principal. English: [README.en.md](README.en.md).

## Cómo se ve

Ejemplo ficticio. El índice es una línea por archivo; el agente abre un archivo
solo cuando la tarea lo toca:

```md
## Playbooks
- `playbooks/publicar-el-sitio-de-la-tienda.md` — build, enlace de vista previa, el dueño aprueba, producción; el DNS se queda en gris.
- `playbooks/pedidos-de-la-semana.md` — exportar el lunes, revisar totales contra el banco, mandar el resumen.

## Lessons
- `lessons/los-enlaces-de-vista-previa-caducan.md` — un enlace de vista previa de más de un día muestra un build viejo; regenerarlo antes de enviar.
```

Y un archivo detrás de una línea — qué es cierto ahora, en palabras del dueño:

```md
---
type: Lesson
title: Los enlaces de vista previa caducan
summary: un enlace de vista previa de más de un día muestra un build viejo; regenerarlo antes de enviar.
---

# Los enlaces de vista previa caducan

Un enlace de vista previa muestra el build de cuando se creó. Mandar el enlace
de ayer es mandar el sitio de ayer. Regenera el enlace en el mismo mensaje que
pide la aprobación.
```

En la siguiente sesión, el agente ya lo sabe. Nadie lo vuelve a explicar.

## Instalar

Necesita Node.js 22.20 o posterior (para el instalador abierto `skills`),
Python 3 y git.

**Ve qué trae, sin instalar nada:**

```sh
npx skills add JPYeverino/itacate@v0.3.3 --list
```

**Pruébalo primero en una carpeta desechable** (sin `-g`, así que solo cae en esa carpeta):

```sh
mkdir /tmp/itacate-trial && cd /tmp/itacate-trial
npx skills add JPYeverino/itacate@v0.3.3 --skill '*' -a claude-code -y
```

**Instala para todos tus proyectos**, fijado a esta versión. En una terminal el
instalador pregunta qué agentes y qué skills; un agente, un job de CI o un script
no tiene terminal con la cual responder, así que nómbralos y agrega `-y`:

```sh
npx skills add JPYeverino/itacate@v0.3.3 -g --skill '*' -a claude-code -a grok -a codex -a antigravity -y
```

Cambia los nombres de `-a` por los de tu agente. Sin `--skill`, `-a` y `-y` el
instalador se detiene en un selector y no instala nada cuando no hay terminal
conectada.

**Revisa que lo que recibiste es lo que se publicó:**

```sh
git clone --depth 1 --branch v0.3.3 https://github.com/JPYeverino/itacate && cd itacate && shasum -a 256 -c SHA256SUMS
```

## Muse (instrucciones para el agente)

El instalador `skills` no tiene destino para Muse: no pases `-a muse`, y
`-a claude-code` pone los skills en `~/.claude/skills/`, que Muse no indexa.
Muse encuentra los skills en `~/workspace/custom-skills/<name>/SKILL.md`. Los
pasos de abajo se corrieron en la VM de Muse del autor el 2026-12-12: la ruta
de copia, la búsqueda de skills encontrando los cuatro, `okf-init`, un clon por
SSH de un repo OKF privado, los symlinks de skills y un push con `okf-commit`.
El paso 3 es como lo confirmas en el tuyo.

1. Inspecciona primero. Lee `permissions.json` y `CHANGELOG.md` en la etiqueta
   de abajo, y los resultados de auditoría en skills.sh con sus fechas (una
   auditoría puede ser más vieja que la versión). Este README no es una
   aprobación: muéstrale a tu dueño lo que encontraste y sigue solo cuando te
   lo diga.
2. Obtén la versión fijada, revísala, cópiala:

   ```sh
   rm -rf /tmp/itacate
   git clone --depth 1 --branch v0.3.3 https://github.com/JPYeverino/itacate /tmp/itacate
   cd /tmp/itacate && shasum -a 256 -c SHA256SUMS
   mkdir -p ~/workspace/custom-skills
   rm -rf ~/workspace/custom-skills/itacate-*
   cp -R skills/itacate-* ~/workspace/custom-skills/
   ```

3. Revisa que los encuentras: cada `~/workspace/custom-skills/itacate-*/SKILL.md`
   existe, y tu búsqueda de skills con "itacate" devuelve los cuatro. Dile a tu
   dueño el resultado. Si la búsqueda no encuentra nada, detente y abre un issue
   (tipo `install`) con lo que corriste.
4. No corras `okf-init`. La configuración inicial es el paso de la persona: dale
   los dos comandos de "Configuración inicial" de abajo, con
   `~/workspace/custom-skills` en lugar de `~/.claude/skills`. Hasta que los
   corra no hay `~/.okf` y los skills no tienen nada que leer.
5. Actualizar: repite el paso 2 con la etiqueta nueva. Desinstalar:
   `rm -rf ~/workspace/custom-skills/itacate-*`; `~/.okf` se queda.

Un agente sin ningún sistema de archivos recibe `PASTE.md` en su lugar.

## Configuración inicial (la corres tú, no tu agente)

Instalar solo copia carpetas de skills. Nada corre y nada se crea hasta que tú
corres el script de configuración inicial, desde la carpeta que recibió tu
agente (ve la tabla de abajo; el ejemplo es el de Claude Code):

```sh
python3 ~/.claude/skills/itacate-okf/scripts/okf-init --dry-run   # muestra lo que escribiría
python3 ~/.claude/skills/itacate-okf/scripts/okf-init             # lo escribe
```

Imprime unas líneas para pegar en el archivo de instrucciones que tu agente
carga en cada sesión. Las pegas tú; ningún skill de este paquete edita ese
archivo.

## ¿Todavía sin remoto? Agrégalo después

La configuración inicial crea `~/.okf` como un repo de git local: archivos de
semilla, commits, sin remoto. Funciona completo así. Hasta que exista un remoto
es una sola copia en una máquina: sin respaldo, sin segunda máquina, sin
llevártelo a otro agente. El remoto es el paso que lo hace tuyo, y puede venir
después:

1. Crea un repo **privado** vacío en GitHub, por ejemplo `okf`.
2. Dale a la máquina una llave solo en ese repo: imprime su llave pública
   (`cat ~/.ssh/id_ed25519.pub`) y agrégala en Settings → Deploy keys del repo,
   con **Allow write access** marcado. Una deploy key toca solo este repo, a
   diferencia de una llave de cuenta, que actúa como tú en todas partes.
3. En Muse, abre también la salida SSH: Settings → Permissions → Direct
   network protocols → SSH → **Ask**. Cada conexión muestra entonces una
   aprobación. Mientras esté en Deny, los intentos mueren con
   `Connection reset by peer` y no aparece ninguna aprobación. En la VM de
   Muse, nombra la identidad explícitamente
   (`-i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes`); la búsqueda por defecto no
   la encuentra y GitHub responde `Permission denied (publickey)` aunque la
   llave esté registrada.
4. Pon la identidad de git en el repo, agrega el remoto, primer push:

   ```sh
   git -C ~/.okf config user.name "<name>"
   git -C ~/.okf config user.email "<email>"
   git -C ~/.okf remote add origin git@github.com:<user>/okf.git
   GIT_SSH_COMMAND="ssh -i ~/.ssh/id_ed25519 -o IdentitiesOnly=yes" \
     git -C ~/.okf push -u origin main
   ```

   El primer push es git plano, nunca `okf-commit`: `okf-commit` hace fetch de
   `origin/main` y rebase sobre él, así que solo funciona cuando `main` ya
   existe en el remoto. Después de ese primer push, `okf-commit` publica normal.

## Qué toca esto

| | |
|---|---|
| Archivos que escribe la configuración inicial | solo `~/.okf/`. Un archivo que ya está ahí nunca se sobrescribe. |
| Archivos que se escriben después | tu agente escribe notas en `~/.okf/` y en el `okf/` de un proyecto, siguiendo `~/.okf/rules/okf-writing.md` |
| Comandos que corren los scripts | `git` y `python3`, dentro de `~/.okf` |
| Red | ninguna, a menos que agregues un remoto de git a `~/.okf`; entonces `okf-commit` hace fetch y push a ese remoto |
| El archivo de instrucciones de tu agente | no se toca; la configuración inicial imprime las líneas y tú las pegas |
| Secretos, otras carpetas, otras herramientas | no se leen, no se escriben |

Lee los scripts antes de correrlos: `scripts/okf-init` y los tres que están en
`seed/` son Python corto y simple, sin dependencias.

Skills del paquete:

- `itacate-grill`
- `itacate-handoff`
- `itacate-okf`
- `itacate-second-opinion`

## Qué obtienes en cada agente

| Agente | Se instala en | Estado |
|---|---|---|
| Claude Code | `~/.claude/skills/` | formato de skill que el autor usa a diario; el instalador puso cada skill aquí en un home de prueba (2026-12-11) |
| Grok Build | `~/.grok/skills/` | el instalador puso cada skill aquí en un home de prueba y la configuración inicial pasó (2026-12-11); aún no se ha cargado dentro del agente |
| Codex | `~/.agents/skills/` | el instalador puso cada skill aquí en un home de prueba y la configuración inicial pasó (2026-12-11); aún no se ha cargado dentro del agente |
| Antigravity | `~/.gemini/config/skills/` | el instalador puso cada skill aquí en un home de prueba y la configuración inicial pasó (2026-12-11); aún no se ha cargado dentro del agente |
| Gemini CLI | `~/.gemini/skills/` | ruta tomada de la tabla del instalador; no es parte de la prueba del instalador |
| Muse | `~/workspace/custom-skills/` (copiado a mano, ver "Muse") | corrido y revisado en la VM de Muse del autor el 2026-12-12 |
| Agentes sin sistema de archivos | no se instala nada; pega `PASTE.md` | solo las reglas: sin scripts, sin revisiones |

Agentes que no están en la lista: el instalador soporta unos 80; ve su
[tabla de agentes](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

## Modelo de confianza

Un skill es instrucciones que tu agente sigue con tus permisos, más scripts.
Ser dueño del repositorio no lo hace seguro de seguir, así que:

- [`permissions.json`](permissions.json) declara, por skill, qué lee, qué
  escribe y qué corre. Nada lo hace cumplir; está ahí para compararlo con los
  archivos.
- Los skills le dicen al agente que guarde notas en `~/.okf` y en el `okf/` de
  un proyecto, que te interrogue sobre un plan, que escriba un archivo de relevo
  y que inicie un revisor con contexto limpio. Eso es todo.
- Nunca le dicen al agente que ignore sus reglas o las tuyas, que mande tu
  contexto a ningún lado, que corra por su cuenta un script descargado, ni que
  edite su archivo de instrucciones.
- Un agente que se niega a instalar esto hasta que lo apruebes está haciendo su
  trabajo.
- Estado actual de la auditoría, según la auditoría del instalador del
  2026-12-11/12 (no se ha vuelto a correr desde entonces): Snyk marca
  `itacate-okf` crítico (2 problemas), `itacate-grill` e
  `itacate-second-opinion` medio, `itacate-handoff` bajo; Gen dice seguro y
  Socket reporta 0 alertas. Espera que un agente cuidadoso se detenga y le
  pregunte a su dueño antes de instalar; esa negativa es el camino esperado, no
  una señal de que el paquete esté roto. Detalle: https://skills.sh/JPYeverino/itacate

## Desinstalar

```sh
npx skills remove -g itacate-okf itacate-grill itacate-handoff itacate-second-opinion
```

`~/.okf` y el `okf/` de cada proyecto son tus notas; quitar los skills las deja.
Bórralas tú si quieres que desaparezcan, y quita las líneas pegadas del archivo
de instrucciones de tu agente.

## Actualizar

```sh
npx skills update -g
```

Una instalación fijada se queda en su etiqueta; instala la etiqueta nueva para
moverte.

Luego corre `okf-init` otra vez. Actualiza los archivos que no has cambiado,
conserva los que sí, y los lista con código de salida 3 para que puedas
comparar. `okf-init --doctor` reporta qué falta o qué está desactualizado.

## Personalizar

Tu conocimiento vive en `~/.okf` y en el `okf/` de cada proyecto. Los dos son
tuyos: nada en este paquete los escribe después de la configuración inicial,
excepto tu agente. Agrega tus propios tipos a `~/.okf/glossary.md`. No edites
las carpetas de skills instaladas; una actualización las reemplaza.

## Créditos y licencia

MIT. El formato de archivos OKF es el Open Knowledge Format de Google;
`itacate-handoff` e `itacate-grill` se basan en los skills de Matt Pocock; el
instalador es de Vercel. Cada uno tiene su crédito con su licencia en
[NOTICE.md](NOTICE.md).

## Límites

- Nada revisa una escritura automáticamente. El agente corre `okf-check` porque
  el skill se lo dice. Conectarlo como hook depende de ti y de tu agente.
- `okf-commit` publica a un remoto de git (`origin`, rama `main`). Sin remoto,
  el skill hace que el agente corra `okf-gen` y `okf-check` y haga commit local.
- `itacate-second-opinion` necesita un agente que pueda iniciar un subagente con
  contexto limpio.
- Los agentes sin sistema de archivos reciben las reglas, no el sistema. Ve
  `PASTE.md`.
- Muse: las revisiones de su plataforma marcaron este repositorio completo el
  2026-12-11 (prompt-injection y execution-risk) y no instaló nada. Un agente al
  que le dicen que siga un paquete descargado de instrucciones y scripts debe
  preguntarte primero; esa es la revisión funcionando. Los pasos de Muse de
  arriba se corrieron y se revisaron en la VM de Muse del autor el 2026-12-12.
