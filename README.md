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

```
agents/
  AGENTS.md        Punto de entrada para los agentes: qué leer y en qué orden.
  CLAUDE.md        Importa AGENTS.md para Claude Code.
  GEMINI.md        Importa AGENTS.md para Gemini CLI.
  CHANGELOG.md     Cambios de cada versión del marco.
  marco/           Genérico entre ecosistemas: plantillas, reglas, flujos y perfiles.
  proyecto/        Lo propio de cada ecosistema: arquitectura, requerimientos, bitácoras, etc.
```

El detalle de cada carpeta está en [AGENTS.md](AGENTS.md).

## Instalación

La plantilla se clona en una carpeta `agents/` en la raíz del ecosistema:

```
<ecosistema>/
  AGENTS.md              puntero a agents/AGENTS.md
  CLAUDE.md              puntero a agents/AGENTS.md
  GEMINI.md              puntero a agents/AGENTS.md
  agents/                esta plantilla
  app/  service/  infra/ (ejemplo) los componentes, cada uno con su repositorio
```

1. **Clona la plantilla** desde la raíz del ecosistema, **con el nombre `agents`**:

   ```bash
   git clone <url-del-repositorio> agents
   ```

   Si es un proyecto individual (un solo repositorio), clónala en la raíz de ese
   repositorio.

2. **Crea los archivos de entrada** en la raíz. Las herramientas de IA los buscan ahí,
   no dentro de `agents/`. Son solo punteros a `agents/AGENTS.md`, así que no hay que
   actualizarlos cuando cambia el marco.

   Bash:

   ```bash
   echo "Lee y sigue las instrucciones de agents/AGENTS.md." >> AGENTS.md
   echo "@agents/AGENTS.md" >> CLAUDE.md
   echo "@agents/AGENTS.md" >> GEMINI.md
   ```

   PowerShell:

   ```powershell
   Add-Content -Path AGENTS.md -Value "Lee y sigue las instrucciones de agents/AGENTS.md." -Encoding utf8
   Add-Content -Path CLAUDE.md -Value "@agents/AGENTS.md" -Encoding utf8
   Add-Content -Path GEMINI.md -Value "@agents/AGENTS.md" -Encoding utf8
   ```

   Los comandos agregan la línea al final, así que sirven tanto si los archivos no
   existen como si ya hay otros.

3. **Documenta la arquitectura**: completa
   `agents/proyecto/001-arquitectura/000-indice.md` y crea un documento por componente
   con la [plantilla de componente](marco/001-plantillas/XXX-componente.md). Es lo que
   permite a los agentes saber qué existe y dónde está.

**Abre siempre las sesiones de los agentes desde la raíz del ecosistema.** Si abres una
sesión dentro de la carpeta de un componente, que es su propio repositorio, algunas
herramientas no verán el `AGENTS.md` de la raíz.

## Uso

El ciclo normal es el del [flujo 001](marco/003-flujos/001-requerimiento-a-implementacion.md):

1. Escribe un requerimiento en `agents/proyecto/003-requerimientos/`, a partir de la
   [plantilla de requerimiento](marco/001-plantillas/XXX-requerimiento.md), con estado `pendiente`.
2. Pídele al agente que lo revise. Identifica los componentes afectados y, si tiene
   dudas, las deja en el requerimiento para que las respondas.
3. El agente crea una bitácora con el plan. Revísalo y apruébalo.
4. El agente implementa, verifica y te presenta el resultado para tu aceptación.

En cualquier momento puedes iniciar una sesión nueva, o cambiar de agente: lo primero
que hace es buscar las bitácoras pendientes y retomar desde su "Punto de retoma".

## Actualizar el marco

1. Revisa en `agents/marco/VERSION` qué versión tiene el ecosistema.
2. Trae la versión nueva de la plantilla:

   ```bash
   cd agents
   git pull
   ```

3. Lee en `agents/CHANGELOG.md` las entradas posteriores a la versión que tenías. Si
   alguna es un cambio MAYOR, adapta lo que indique.

Si `agents/marco/` se modificó localmente, habrá conflictos al actualizar: por eso las
adaptaciones van siempre en extensiones.

## Adaptar el marco a un ecosistema

`agents/marco/` no se modifica desde un ecosistema. Lo que se agregue o cambie va en
`agents/proyecto/006-extensiones/`, según la
[regla 004](marco/002-reglas/004-extensiones.md).

Los cambios que deban servir para todos los ecosistemas se hacen en el repositorio de la
plantilla.

## Pendiente

- **Versionado de `agents/proyecto/`:** el clon de `agents/` apunta al repositorio de la
  plantilla, así que la documentación propia del ecosistema no debe subirse ahí. Falta
  definir dónde se versiona, junto con los repositorios de código e infraestructura.
