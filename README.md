# Marco de desarrollo con agentes de IA

Plantilla para desarrollar aplicaciones con agentes de IA (Claude Code, Gemini CLI,
Codex, Cursor u otros). Define reglas, flujos, perfiles y plantillas para que los agentes trabajen de
forma ordenada y dejen documentado cada paso, de modo que cualquier sesión o agente
pueda retomar el trabajo donde quedó.

Se instala en la raíz de un **ecosistema**: un conjunto de componentes (aplicaciones,
servicios e infraestructura), cada uno en su propio repositorio. Así documenta no solo
cada componente, sino también cómo se relacionan entre sí. Un proyecto individual es un
ecosistema de un solo componente, y se instala igual.

## Estructura

Este repositorio es el **marco**: lo genérico entre ecosistemas.

```
AGENTS.md              Punto de entrada para los agentes: qué leer y en qué orden.
README.md              Este archivo.
GUIA.md                Cómo se usa el marco día a día: qué pedirle al agente.
CHANGELOG.md           Cambios de cada versión del marco.
VERSION                Versión vigente del marco.
001-plantillas/        Plantilla de cada tipo de documento.
002-reglas/            Normas que todo agente cumple siempre.
003-flujos/            Procesos paso a paso.
004-perfiles/          Roles que asume un agente en cada etapa de un flujo.
005-proyecto-inicial/  Esqueleto de agents/proyecto/, para copiar al instalar.
```

En un ecosistema, el marco se incorpora como submódulo en `agents/marco/`, y lo propio
del ecosistema vive en `agents/proyecto/`, versionado en el repositorio del ecosistema:

```
<ecosistema>/                 repositorio del ecosistema
  AGENTS.md  CLAUDE.md  GEMINI.md   punteros a agents/marco/AGENTS.md
  .gitignore                  excluye las carpetas de los componentes
  agents/
    marco/                    submódulo: este repositorio
    proyecto/                 copia de 005-proyecto-inicial/, propia del ecosistema
  app/  service/  infra/      (ejemplo) los componentes, cada uno con su repositorio
```

Así, la documentación del ecosistema no se mezcla con el marco, cada commit del ecosistema
fija qué versión del marco usa, y actualizar el marco no genera conflictos con lo propio.

Los links entre documentos están escritos para esa estructura instalada: dentro de este
repositorio, los que apuntan a `proyecto/` no se resuelven.

El detalle de cada carpeta está en [AGENTS.md](AGENTS.md).

## Instalación

El repositorio oficial del marco es
`https://github.com/jcabello92/template-agents-desarrollo.git` (público).

Hay dos formas de instalarlo: pedírselo a un agente (instalación asistida) o hacerlo a
mano (instalación manual). El resultado es el mismo.

### Instalación asistida

Abre una sesión del agente en la raíz del ecosistema (si es un proyecto individual, en la
raíz de su repositorio) y pégale este pedido:

```text
Instala en esta carpeta el marco de desarrollo con agentes de IA del repositorio
https://github.com/jcabello92/template-agents-desarrollo.git. Esta carpeta es la raíz de
mi ecosistema (o de mi proyecto individual).

Después de agregarlo como submódulo, sigue la sección "Instalación manual" de su
README.md, con estas indicaciones:

1. Si esta carpeta no es un repositorio git, pregúntame antes de ejecutar git init.
2. Agrega el marco como submódulo en agents/marco/ y fíjalo en el tag vX.Y.Z más reciente.
3. Si agents/proyecto/ no existe, créala copiando agents/marco/005-proyecto-inicial/.
   Si ya existe, no la modifiques.
4. Crea en la raíz los archivos de entrada AGENTS.md, CLAUDE.md y GEMINI.md, que apuntan
   a agents/marco/AGENTS.md. Si alguno ya existe, no lo sobrescribas: agrega las líneas
   al final y avísame si lo que ya tenía contradice el marco.
5. Busca las carpetas de los componentes (las que tienen su propio repositorio git) y
   propónme agregarlas al .gitignore de la raíz. En un proyecto individual no hace falta.
6. Propónme el índice de arquitectura y un documento por componente, a partir de lo que
   encuentres en el código. Créalos cuando te lo confirme.
7. Haz commit según la regla 005 del marco (chore(marco): instala el marco vX.Y.Z).
   No hagas push.
8. Lee agents/marco/AGENTS.md y, desde ahora, rígete por él: es el punto de entrada que
   enruta a las reglas, flujos y perfiles. Empieza por su sección "Al iniciar cada sesión".

Al terminar, muéstrame un resumen de lo que hiciste y de lo que quedó pendiente.
```

En las sesiones siguientes no hace falta repetirlo: los archivos de entrada de la raíz
llevan al agente a `agents/marco/AGENTS.md`.

### Instalación manual

Todos los comandos se ejecutan desde la raíz del ecosistema. Si es un proyecto individual,
desde la raíz de su repositorio.

1. **Asegura que la raíz sea un repositorio git.** En un proyecto individual ya lo es. En
   un ecosistema nuevo:

   ```bash
   git init
   ```

2. **Agrega el marco como submódulo** en `agents/marco/`:

   ```bash
   git submodule add https://github.com/jcabello92/template-agents-desarrollo.git agents/marco
   ```

   Luego fíjalo en la última versión publicada (el tag `vX.Y.Z` más reciente):

   ```bash
   git -C agents/marco tag --list "v*" --sort=-v:refname
   git -C agents/marco checkout vX.Y.Z
   ```

3. **Crea `agents/proyecto/`** a partir del esqueleto. Se copia una sola vez; desde ahí es
   del ecosistema:

   Bash:

   ```bash
   cp -r agents/marco/005-proyecto-inicial agents/proyecto
   ```

   PowerShell:

   ```powershell
   Copy-Item -Recurse agents/marco/005-proyecto-inicial agents/proyecto
   ```

4. **Crea los archivos de entrada** en la raíz. Las herramientas de IA los buscan ahí. Son
   solo punteros a `agents/marco/AGENTS.md`, así que no hay que actualizarlos cuando
   cambia el marco.

   Bash:

   ```bash
   printf '%s\n' "Lee y sigue las instrucciones de agents/marco/AGENTS.md." >> AGENTS.md
   printf '%s\n' "@agents/marco/AGENTS.md" >> CLAUDE.md
   printf '%s\n' "@agents/marco/AGENTS.md" >> GEMINI.md
   for f in AGENTS.md CLAUDE.md GEMINI.md; do
     printf '%s\n' 'Si agents/marco/ está vacía, ejecuta primero `git submodule update --init`.' >> "$f"
   done
   ```

   PowerShell:

   ```powershell
   Add-Content -Path AGENTS.md -Value 'Lee y sigue las instrucciones de agents/marco/AGENTS.md.' -Encoding utf8
   Add-Content -Path CLAUDE.md -Value '@agents/marco/AGENTS.md' -Encoding utf8
   Add-Content -Path GEMINI.md -Value '@agents/marco/AGENTS.md' -Encoding utf8
   foreach ($f in 'AGENTS.md', 'CLAUDE.md', 'GEMINI.md') {
     Add-Content -Path $f -Value 'Si agents/marco/ está vacía, ejecuta primero `git submodule update --init`.' -Encoding utf8
   }
   ```

   Los comandos agregan las líneas al final, así que sirven tanto si los archivos no
   existen como si ya hay otros.

5. **Excluye los componentes** del repositorio del ecosistema: cada uno tiene su propio
   repositorio. Agrega sus carpetas al `.gitignore` de la raíz, por ejemplo:

   ```
   app/
   service/
   infra/
   ```

   En un proyecto individual no hace falta: el componente es el propio repositorio.

6. **Documenta la arquitectura**: completa
   `agents/proyecto/001-arquitectura/000-indice.md` y crea un documento por componente
   con la [plantilla de componente](001-plantillas/XXX-componente.md). Es lo que
   permite a los agentes saber qué existe y dónde está.

7. **Haz commit** en el repositorio del ecosistema: incluye `.gitmodules`, `agents/marco`
   (el puntero del submódulo), `agents/proyecto/`, los archivos de entrada y el
   `.gitignore` (salvo en un proyecto individual, si no lo modificaste). El mensaje sigue
   la regla 005: `chore(marco): instala el marco vX.Y.Z`.

### Después de instalar

Quien clone después el ecosistema debe traer también el submódulo:

```bash
git clone --recurse-submodules <url-del-ecosistema>
```

Si ya lo clonó sin esa opción, `git submodule update --init` trae el marco.

**Abre siempre las sesiones de los agentes desde la raíz del ecosistema.** Si abres una
sesión dentro de la carpeta de un componente, que es su propio repositorio, algunas
herramientas no verán el `AGENTS.md` de la raíz.

## Uso

La [guía de uso](GUIA.md) explica paso a paso qué pedirle al agente en cada momento.
En resumen, el ciclo normal es el del [flujo 001](003-flujos/001-requerimiento-a-implementacion.md):

1. Pídele al agente en el chat lo que necesitas: redacta el requerimiento, te muestra el
   borrador y lo guarda con tu confirmación. También puedes escribirlo tú en
   `agents/proyecto/003-requerimientos/`, a partir de la
   [plantilla de requerimiento](001-plantillas/XXX-requerimiento.md), con estado `pendiente`.
2. Pídele al agente que lo revise. Identifica los componentes afectados y, si tiene
   dudas, las deja en el requerimiento para que las respondas.
3. El agente crea una bitácora con el plan. Revísalo y apruébalo.
4. El agente implementa, verifica y te presenta el resultado para tu aceptación.

Para un cambio pequeño y acotado (corregir un error puntual, cambiar un texto, agregar
una prueba) está el [flujo 002](003-flujos/002-cambio-menor.md): se lo pides al agente
directamente, sin escribir un requerimiento.

1. El agente confirma que cumple las condiciones de cambio menor. Si no las cumple, te
   propone el flujo 001.
2. Crea una bitácora con un plan corto. Apruébalo, o di en el pedido que avance sin
   revisión ("hazlo directamente").
3. Implementa, verifica y te presenta el resultado para tu aceptación.

En cualquier momento puedes iniciar una sesión nueva, o cambiar de agente: lo primero
que hace es buscar las bitácoras pendientes y retomar desde su "Punto de retoma".

La documentación de `agents/proyecto/` se commitea en el repositorio del ecosistema, y el
código en el repositorio de cada componente, según la
[regla 005](002-reglas/005-commits.md).

En los componentes, cada bitácora trabaja en su propia rama y termina en un PR por
repositorio afectado, según la [regla 006](002-reglas/006-ramas-y-pr.md). El agente te
pide aprobación antes de subir las ramas y abrir los PR, y no hace el merge salvo que se
lo pidas. La documentación de `agents/proyecto/` va directo a la rama principal del
ecosistema, para que cualquier sesión encuentre el trabajo pendiente. En un proyecto individual,
donde documentación y código comparten repositorio, la bitácora se crea en la rama
principal y sus avances viajan en la rama de la bitácora hasta el merge (ver la regla 006).

## Actualizar el marco

Cada versión publicada del marco tiene un tag `vX.Y.Z` (ver la
[regla 005](002-reglas/005-commits.md)). El ecosistema se fija en un tag, no en la rama
principal, para no recibir cambios que todavía no se publicaron.

1. Revisa en `agents/marco/VERSION` qué versión tiene el ecosistema.
2. Trae los tags del repositorio de la plantilla y mira cuáles hay:

   ```bash
   git -C agents/marco fetch --tags
   git -C agents/marco tag --list "v*" --sort=-v:refname
   ```

3. Lee en el `CHANGELOG.md` de la versión nueva las entradas posteriores a la que tenías
   (`git -C agents/marco show vX.Y.Z:CHANGELOG.md`). Aplica las notas "Al actualizar" (o "Cómo migrar") de
   cada versión: son obligatorias en los cambios MAYOR y recomendadas en los demás.
4. Cambia el submódulo a la versión nueva:

   ```bash
   git -C agents/marco checkout vX.Y.Z
   ```

5. Haz commit en el repositorio del ecosistema: así queda fijada la nueva versión del
   marco. El mensaje sigue la regla 005: `chore(marco): actualiza el marco a vX.Y.Z`.

Los cambios de una versión nueva en `agents/marco/005-proyecto-inicial/` no llegan solos a
`agents/proyecto/`: si hace falta aplicarlos, el CHANGELOG lo indica.

## Cambiar la URL del marco

Si el repositorio de la plantilla se mueve (por ejemplo, a otro servidor git), hay que
actualizar la URL en el repositorio de la plantilla y en cada ecosistema que lo use.

### En el repositorio de la plantilla

1. Crea el repositorio en el destino nuevo, vacío. Si el servidor ofrece importar o
   hacer un mirror desde el anterior, también sirve: copia las ramas y los tags.
2. Cambia el remoto de tu copia local, lo hayas importado o no:

   ```bash
   git remote set-url origin <url-nueva>
   ```

   Si no lo importaste, sube todo, incluidos los tags:

   ```bash
   git push -u origin main --follow-tags
   ```

3. Comprueba que el destino nuevo tiene todos los tags `vX.Y.Z`:

   ```bash
   git ls-remote --tags origin
   ```

4. Reemplaza la URL oficial en este README: en la sección "Instalación", en el pedido de
   la instalación asistida y en el comando `git submodule add` de la instalación manual.
5. Publica una versión con ese cambio (regla 005), para que los ecosistemas nuevos se
   instalen desde la URL nueva.

### En cada ecosistema

1. Cambia la URL del submódulo. El comando actualiza `.gitmodules` y la configuración
   local:

   ```bash
   git submodule set-url agents/marco <url-nueva>
   ```

   Requiere git 2.25 o posterior. Con una versión anterior, edita la línea `url` de
   `agents/marco` en `.gitmodules` y ejecuta `git submodule sync`.

2. Comprueba que el submódulo llega a la URL nueva y encuentra la versión que usa:

   ```bash
   git -C agents/marco fetch --tags
   git -C agents/marco describe --tags
   ```

3. Haz commit de `.gitmodules` en el repositorio del ecosistema. El mensaje sigue la
   regla 005: `chore(marco): actualiza la URL del marco`.

Quien ya tenga el ecosistema clonado, después de traer ese commit, ejecuta
`git submodule sync` para que su copia local use la URL nueva.

## Adaptar el marco a un ecosistema

`agents/marco/` no se modifica desde un ecosistema. Lo que se agregue o cambie va en
`agents/proyecto/006-extensiones/`, según la
[regla 004](002-reglas/004-extensiones.md). Si se modifica el submódulo, git lo muestra
como un cambio pendiente en `agents/marco`, y la próxima actualización puede fallar.

Los cambios que deban servir para todos los ecosistemas se hacen en el repositorio de la
plantilla.
