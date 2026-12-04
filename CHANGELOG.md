# Cambios del marco

Registro de los cambios de la plantilla, de la versión más reciente a la más antigua.
La versión vigente está en [VERSION](VERSION).

Cada versión sigue el formato `MAYOR.MENOR.PARCHE`:

- **MAYOR:** cambios que obligan a adaptar los ecosistemas existentes (por ejemplo, un estado que se elimina o una carpeta que cambia de nombre).
- **MENOR:** se agrega algo nuevo sin romper lo existente (una regla, un flujo, un perfil).
- **PARCHE:** correcciones y aclaraciones que no cambian el comportamiento.

El incremento de cada versión se determina a partir de los tipos de commit, según la
[regla 005](002-reglas/005-commits.md).

Al actualizar un ecosistema, revisa las entradas posteriores a la versión que tenía.
Cualquier versión puede incluir una nota "Al actualizar" (o una sección "Cómo migrar") con ajustes para los ecosistemas
existentes: es obligatoria en los cambios MAYOR y recomendada en los demás.

Los cambios que todavía no forman parte de una versión publicada se registran en la
sección "Sin publicar". Al publicar, esa sección pasa a llevar el número de la versión.

## Sin publicar

Correcciones de inconsistencias en la documentación, sin cambios de comportamiento.

- README, "Cambiar la URL del marco": el remoto local se cambia siempre, aunque el repositorio se haya importado con un mirror. Al mover el repositorio, se reemplaza la URL oficial en las tres partes de la instalación y se publica una versión.
- `AGENTS.md`: la tabla "Pedidos del humano" incluye mantener el marco (actualizar su versión o su URL), que sigue el README y no cuenta como modificar el marco.

## 1.8.0

- README: nueva "Instalación asistida". Un pedido listo para pegarle al agente en la raíz del ecosistema: agrega el marco como submódulo, copia el esqueleto, crea los archivos de entrada sin sobrescribir los que existan, propone el `.gitignore` y la arquitectura, hace commit sin push y deja al agente rigiéndose por `agents/marco/AGENTS.md`. La instalación de siempre pasa a llamarse "Instalación manual".
- README: el repositorio oficial del marco es `https://github.com/jcabello92/template-agents-desarrollo.git`, y el comando de instalación lo usa en vez de `<url-de-la-plantilla>`.
- Regla 005 (1.10): la instalación del marco se commitea como `chore(marco): instala el marco vX.Y.Z`. El README lo indica en el último paso de la instalación manual.
- `GUIA.md`: "Antes de empezar" remite a la instalación asistida.

## 1.7.0

- `GUIA.md`: nueva guía de uso para la persona que trabaja con el marco: qué pedirle al agente en cada momento, cómo escribir o dictar un requerimiento, cómo retomar el trabajo y qué te pregunta siempre el agente. El README la enlaza y la regla 002 (1.8) la suma a los nombres de la raíz del marco. La regla 005 (1.9) agrega el alcance `guia`.
- Flujo 001 (1.9) y perfil analista (1.1): captura asistida. El humano puede describir en el chat lo que necesita; el analista redacta el requerimiento con la plantilla, pregunta lo que falta, muestra el borrador y lo guarda como `pendiente` solo con la confirmación del humano. Después pasa igual por la revisión. La plantilla de requerimiento lo menciona.
- `AGENTS.md`: nueva sección "Pedidos del humano", que indica qué hacer según el tipo de pedido: consultar lo pendiente, registrar algo nuevo, un cambio menor, continuar o cancelar un trabajo, o una consulta que no cambia nada, que se responde sin flujo ni bitácora.

## 1.6.1

Correcciones de inconsistencias en la documentación.

- Regla 006 (1.10) y flujo 001 (1.8): al cancelar una bitácora en un ecosistema, sus decisiones se actualizan según su estado: las `aceptada` pasan a `obsoleta` (salvo que el humano indique conservarlas), las `propuesta` pasan a `rechazada` y las `rechazada` no cambian. Antes todas pasaban a `obsoleta`, incluso las que nunca estuvieron vigentes.

## 1.6.0

- Plantilla de decisión: nuevo estado `rechazada`, para una propuesta que el humano no aprueba. Se conserva como historia, con el motivo, y no reemplaza a la decisión indicada en `reemplaza`.
- Flujo 001 (1.7) y perfil implementador (1.5): si el humano rechaza una decisión `propuesta`, se marca como `rechazada` y la ejecución sigue con otra alternativa, o vuelve a planificación si ninguna cabe en el plan. Antes no se indicaba qué hacer, y la bitácora podía quedar bloqueada sin salida.

## 1.5.6

Correcciones de inconsistencias en la documentación.

- Regla 006 (1.9), "Documentación de una bitácora cancelada": las interfaces y la arquitectura se revierten editando los documentos y dejando una entrada en su "Historial de cambios", no con `git revert`, que podía deshacer también avances de la bitácora y borraba el historial. Un documento creado por la bitácora pasa a `retirada` o `retirado` en vez de borrarse.
- Regla 006 (1.9): si una decisión marcada como `obsoleta` reemplazaba a otra, la anterior vuelve a `aceptada`. El humano puede indicar conservar las decisiones que siguen siendo válidas.

## 1.5.5

Correcciones de inconsistencias en la documentación.

- Regla 006 (1.8) y flujo 001 (1.6): nueva sección "Documentación de una bitácora cancelada". En un ecosistema, si una bitácora se cancela y ninguna otra continúa el trabajo, el agente revierte, con la aprobación del humano, los cambios que hizo en interfaces y arquitectura, y marca sus decisiones como `obsoleta`. Antes quedaban en la rama principal describiendo un trabajo que no se integró. En un proyecto individual ya no llegaban a la rama principal.
- Regla 002 (1.7): una ruta que empieza con `agents/` se lee desde la raíz del ecosistema. Así se usa en las reglas para la carpeta misma, el submódulo, lo que se commitea y los comandos.

Al actualizar, si el ecosistema tiene bitácoras canceladas sin continuación que dejaron interfaces, arquitectura o decisiones en la rama principal, aplica la sección "Documentación de una bitácora cancelada" de la regla 006.

## 1.5.4

Correcciones de inconsistencias en la documentación.

- Regla 006 (1.7), sección "Proyecto individual": cuando una bitácora termina sin merge (se cancela o el humano indica cerrarla sin mergear), el agente commitea su estado final en la rama de la bitácora y lleva ese mismo archivo a la rama principal. Antes se commiteaba en la rama principal una versión sin los avances registrados en la rama, que se perdían al borrarla, y una bitácora que continuara el trabajo chocaba en ese archivo al mergear.
- Regla 006 (1.7): en un repositorio sin remoto, una bitácora que termina sin merge registra su rama como `cerrado`.

Al actualizar, en un proyecto individual con una bitácora cancelada cuya rama todavía exista, lleva a la rama principal la versión de la bitácora que está en la rama, con su estado `cancelada`.

## 1.5.3

Correcciones de inconsistencias en la documentación, sin cambios de comportamiento.

- Regla 001 (1.2): en un proyecto individual, todos los mensajes de commit, también los de `agents/proyecto/`, siguen la convención de idioma del repositorio. Antes chocaban la norma del repositorio del ecosistema (en español) y la del componente (su convención), que en ese caso son el mismo repositorio.
- README: el commit de la instalación incluye el `.gitignore` que crea el paso 5.

## 1.5.2

Correcciones de inconsistencias en la documentación, sin cambios de comportamiento.

- Regla 002 (1.6): la excepción de rutas relativas a la raíz del ecosistema queda para `AGENTS.md`, `README.md` y los archivos de entrada. En `CHANGELOG.md`, los elementos del marco se nombran por su ruta dentro del marco, como ya se hacía.
- README: en "Actualizar el marco", la carpeta del esqueleto se escribe `agents/marco/005-proyecto-inicial/`, según la regla 002.
- Flujo 001 (1.5): al cancelar, primero se pregunta si el requerimiento se vuelve a planificar, y las ramas se conservan si la nueva bitácora va a continuar el trabajo, como indica la regla 006. Antes se borraban antes de preguntar.

## 1.5.1

Correcciones de inconsistencias en la documentación, sin cambios de comportamiento.

- Regla 006 (1.6), flujo 001 (1.4) y flujo 002 (1.6): al cancelar una bitácora, en cualquier repositorio, el PR se cierra sin merge y la rama se borra, con la aprobación del humano, salvo que otra bitácora vaya a continuar el trabajo. Antes solo lo indicaba la sección "Proyecto individual". La tabla "Ciclo de una rama" incluye la cancelación.
- Plantilla de bitácora: la fila de ejemplo de "Ramas y PR" escribe el nombre de la rama como `bitacora/<YYYYMMDD-HHMMSS-tema>`, igual que la regla 006.
- Regla 004 (1.4): una extensión que usa la plantilla de su tipo lleva como `id` su código `EXT-NNN`, como ya exigía la regla 002.
- Regla 002 (1.5): los índices `000-indice.md` no llevan `id`, y su `nombre` indica qué indexan, como ya hacen los del esqueleto.

## 1.5.0

- README: nueva sección "Cambiar la URL del marco".
  - En el repositorio de la plantilla: cambiar el remoto, subir la rama y los tags, y comprobar que llegaron.
  - En cada ecosistema: `git submodule set-url`, comprobar que el submódulo encuentra su versión, y hacer commit de `.gitmodules`.
  - Quien ya tenga el ecosistema clonado ejecuta `git submodule sync`.
- Regla 005 (1.8): el cambio de URL del submódulo se commitea en el repositorio del ecosistema como `chore(marco): actualiza la URL del marco`.
- `AGENTS.md`: el mapa menciona el cambio de URL entre los contenidos del README.

## 1.4.2

Correcciones de inconsistencias en la documentación, sin cambios de comportamiento.

- Regla 006 (1.5) y flujo 002 (1.5): cuando una bitácora nueva continúa una cancelada, el PR anterior se cierra sin merge al cancelar, pero la rama anterior se conserva hasta que la nueva bitácora crea la suya a partir de ella. Recién entonces se borra, con la aprobación del humano. Antes, la rama podía borrarse antes de usarla. "Cerrar una rama" pasa a decir "borrar la rama", que es lo que ocurre en git.
- Regla 006 (1.5): la tabla "Ciclo de una rama" incluye el caso de la bitácora que continúa una cancelada.

## 1.4.1

Correcciones de inconsistencias en la documentación, sin cambios de comportamiento.

- Regla 006 (1.4), sección "Proyecto individual": lo que se registra después del merge (PR `mergeado` y bitácora `finalizada`), o al cerrar sin merge, se commitea en la rama principal, porque la rama de la bitácora ya está integrada.
- Regla 006 (1.4) y flujo 002 (1.4): una rama pertenece a una sola bitácora. Al pasar del flujo 002 al 001, la nueva bitácora ya no reutiliza la rama anterior: crea la suya a partir de ella, y la rama y el PR anteriores se cierran sin merge, con la aprobación del humano.

## 1.4.0

- Regla 006 (1.3): nueva sección "Proyecto individual", para cuando documentación y código comparten repositorio.
  - Todo lo anterior a la ejecución, incluida la bitácora recién creada, se commitea en la rama principal.
  - Desde que se crea la rama de la bitácora, su documentación se commitea en esa rama junto con el código y llega a la rama principal con el merge.
  - Al retomar, si existe la rama de una bitácora pendiente, su estado actualizado está en esa rama.
  - Si la bitácora se cancela, su estado `cancelada` se commitea en la rama principal.
- `AGENTS.md` y README: reflejan el caso del proyecto individual.
- Plantilla de componente: la carpeta del componente no se excluye en el `.gitignore` en un proyecto individual, como ya indicaba el README.
- CHANGELOG, README y `AGENTS.md`: cualquier versión puede incluir una nota "Al actualizar". Es obligatoria en los cambios MAYOR y recomendada en los demás. Antes se decía que solo había que adaptar lo indicado en los MAYOR.

Al actualizar, en un proyecto individual con bitácoras en curso, sigue la sección
"Proyecto individual" de la regla 006 desde el próximo commit.

## 1.3.2

Correcciones de inconsistencias en la documentación, sin cambios de comportamiento.

- Regla 002 (1.4) y regla 004 (1.3): la regla general de correlativos (el mayor de la carpeta más uno) excluye las carpetas de tipos nuevos en `006-extensiones/`, que se numeran desde `101`. Además, el correlativo `EXT-NNN` es único para todo `006-extensiones/`, no para cada subcarpeta.
- Flujo 002 (1.3): el checklist de cierre incluye que la rama y el PR estén registrados, como la plantilla de bitácora.
- Perfil implementador (1.4): lee lo enlazado en la bitácora y en su origen, que en el flujo 002 no es un requerimiento.

Al actualizar, si el ecosistema tiene extensiones con el mismo `EXT-NNN` en distintas
subcarpetas, renumera las repetidas con el siguiente número libre y actualiza el índice y
los links.

## 1.3.1

Correcciones de inconsistencias en la documentación, sin cambios de comportamiento.

- Plantilla de bitácora: el checklist de cierre pide que las ramas y los PR estén registrados con su orden de merge, igual que el flujo 001. Antes pedía que estuvieran mergeados, algo que en el flujo ocurre después del checklist.
- Regla 006 (1.2) y perfil implementador (1.3): borrar una rama ya subida requiere la aprobación del humano, como todo push.
- Regla 005 (1.7): los alcances del marco reemplazan `arquitectura`, que el marco ya no tiene, por `proyecto-inicial`, y agregan `changelog`.
- Regla 001 (1.1): los mensajes de commit del repositorio del ecosistema y del marco van en español, salvo otra indicación del humano.
- Regla 002 (1.3): la ubicación de las extensiones en la tabla indica la subcarpeta por tipo, como en la regla 004.

## 1.3.0

- Regla 005 (1.6): define los commits del repositorio del ecosistema.
  - La documentación de `agents/proyecto/` usa `docs`, con el tipo de documento como alcance: `requerimiento`, `bitacora`, `decision`, `arquitectura`, `interfaz` o `extension`.
  - La actualización del submódulo del marco usa `chore(marco)`.
  - `agents/proyecto/` se commitea al menos en cada cambio de estado de un requerimiento o de una bitácora.
- README: la actualización del marco indica el mensaje del commit.

## 1.2.1

Correcciones de inconsistencias en la documentación, sin cambios de comportamiento.

- Flujos 001 (1.3) y 002 (1.2):
  - Las tablas de estados de la bitácora incluyen las transiciones que ya usaban las excepciones: `en-ejecucion` → `planificada` (plan inviable), `bloqueada` → `planificada` y `en-verificacion` → `cancelada`. Las dos tablas quedan iguales.
  - Las tablas de participantes incluyen la aprobación para subir ramas y abrir PR, y el merge.
  - La verificación y el cierre contemplan los repositorios sin remoto.
  - El flujo 002 agrega la excepción "un paso del plan resulta inviable".
  - El flujo 001 ya no repite la búsqueda de trabajo pendiente: remite a `AGENTS.md`.
- Regla 005 (1.5): la línea `Bitácora:` de los commits usa el nombre del archivo de la bitácora sin `.md` (`YYYYMMDD-HHMMSS-tema`), igual que el ejemplo de formato y que la rama.
- Regla 006 (1.1): la rama se nombra con ese mismo formato, y se indica cómo registrar en la bitácora un repositorio sin remoto.
- Regla 004 (1.2) y plantilla de extensión: las carpetas de tipos nuevos en `006-extensiones/` se numeran desde `101`, porque `005` choca con `005-proyecto-inicial/` del marco.
- Regla 002 (1.2) y `AGENTS.md`: se documenta la convención de rutas. En los documentos de las carpetas del marco y del proyecto, las rutas en texto son relativas a `agents/`; en los archivos de la raíz del marco, a la raíz del ecosistema.
- `AGENTS.md`: el mapa ubica la guía de migración en el CHANGELOG, no en el README.

Al actualizar, si el ecosistema creó una carpeta `005-<tipo>/` en `006-extensiones/`, puede
mantenerla o renombrarla a `101-<tipo>/`, actualizando los links que apunten a ella.

## 1.2.0

- Regla 006: ramas y PR.
  - En los componentes, cada bitácora trabaja en una rama `bitacora/<id>-<tema>`, con el mismo nombre en todos los componentes afectados.
  - Hay un PR por repositorio, con link a la bitácora. Subir la rama y abrir el PR requieren la aprobación del humano.
  - El agente no hace el merge salvo pedido expreso, y el orden de merge respeta las dependencias entre componentes.
  - La documentación de `agents/proyecto/` va directo a la rama principal del ecosistema.
  - Si el repositorio de un componente tiene su propia convención, prevalece la del repositorio.
- Plantilla de bitácora: nueva sección 8 "Ramas y PR" (orden, componente, rama, PR y estado); las secciones siguientes pasan a 9, 10 y 11. El plan indica el orden de merge si afecta a varios componentes, y el checklist de cierre verifica que los PR estén mergeados.
- Flujos 001 (1.2) y 002 (1.1):
  - La ejecución crea las ramas y termina abriendo los PR, con la aprobación del humano.
  - La verificación se hace sobre las ramas.
  - El cierre mergea los PR en orden, y la bitácora se finaliza con los PR mergeados.
  - Nueva excepción: si la revisión de un PR pide cambios, se vuelve a ejecución.
- Perfiles planificador, implementador y verificador (1.2): incorporan las ramas y los PR.
- Regla 005 (1.4): los commits del plan van en la rama de la bitácora.
- Plantilla de componente: las ramas de cada bitácora parten de la "Rama principal".
- README: explica el manejo de ramas y PR.

Al actualizar, las bitácoras en curso pueden seguir como estaban. Para registrar sus ramas
y PR, agrega la sección "Ramas y PR" antes de "Bloqueos".

## 1.1.0

- Flujo 002: cambio menor. Es un camino liviano para cambios pequeños y acotados que el humano pide directamente, sin requerimiento ni revisión. Define seis condiciones que deben cumplirse todas; si alguna falla, corresponde el flujo 001.
- Plantilla de bitácora: nuevo campo `flujo:` en el encabezado (`001` o `002`), que indica cómo retomarla. "Origen" admite el pedido del humano transcrito, y la aprobación del plan admite `aprobado en el pedido` (solo flujo 002).
- Flujo 001 (1.1): remite al flujo 002 para los cambios menores, y la bitácora se crea con `flujo: 001`.
- Perfiles planificador, implementador y verificador (1.1): participan en el flujo 002.
- Regla 005 (1.3): el commit por paso del plan aplica también al flujo 002, y al publicar, la sección "Sin publicar" del CHANGELOG pasa a la versión nueva.
- `AGENTS.md` y README: incluyen el flujo 002. Ante la duda entre los dos flujos, se usa el 001.

Al actualizar, agrega `flujo: 001` al encabezado de las bitácoras existentes que no estén
`finalizada` ni `cancelada`. Las que no tienen el campo se consideran del flujo 001.

## 1.0.0

**Cambio MAYOR:** el marco se instala como submódulo y la documentación del ecosistema se
versiona en el repositorio del ecosistema.

- La raíz del ecosistema es un repositorio git propio. Lo que antes era la carpeta `marco/` de la plantilla ahora es la raíz de este repositorio, y se incorpora al ecosistema como submódulo en `agents/marco/`.
- `proyecto/` deja de estar en la plantilla. Su esqueleto está en `005-proyecto-inicial/` y se copia una sola vez a `agents/proyecto/`, que se versiona en el repositorio del ecosistema. Así, actualizar el marco ya no genera conflictos con los índices del ecosistema.
- `AGENTS.md`, `README.md`, `CHANGELOG.md` y `VERSION` pasan a `agents/marco/`. Los archivos de entrada de la raíz apuntan ahora a `agents/marco/AGENTS.md`.
- Se eliminan `CLAUDE.md` y `GEMINI.md` de la plantilla: los de la raíz del ecosistema bastan.
- Los links de `AGENTS.md` pasan a ser relativos a su ubicación en `agents/marco/`.
- Regla 002 (1.1): se listan los archivos de entrada del marco y del ecosistema, y los archivos de configuración de git.
- Regla 004 (1.1): el marco es un submódulo; un cambio local en él se informa al humano.
- Regla 005 (1.2): qué se commitea en cada repositorio (ecosistema, componente o plantilla), y cómo publicar una versión con un tag anotado `vX.Y.Z`.
- Cada versión publicada tiene un tag. El ecosistema fija el submódulo en un tag, tanto al instalar como al actualizar, en vez de seguir la rama principal.
- Plantilla de componente: la carpeta del componente se excluye en el `.gitignore` del ecosistema.
- Índice de arquitectura inicial: el ejemplo de organización de carpetas incluye `agents/`.

### Cómo migrar desde 0.1.0

Desde la raíz del ecosistema:

1. Si la raíz todavía no es un repositorio git, ejecuta `git init`.
2. Verifica con `git -C agents status` que el marco no tenga cambios locales: si los tiene, pásalos antes a extensiones.
3. Saca la documentación del ecosistema del clon anterior: mueve `agents/proyecto/` a una carpeta temporal fuera de `agents/`, por ejemplo `proyecto-temporal/`.
4. Borra la carpeta `agents/` (el clon anterior de la plantilla).
5. Agrega el marco como submódulo y fíjalo en esta versión: `git submodule add <url-de-la-plantilla> agents/marco` y luego `git -C agents/marco checkout v1.0.0`.
6. Mueve la carpeta temporal a `agents/proyecto/`.
7. En `AGENTS.md`, `CLAUDE.md` y `GEMINI.md` de la raíz, reemplaza `agents/AGENTS.md` por `agents/marco/AGENTS.md` y agrega la línea ``Si agents/marco/ está vacía, ejecuta primero `git submodule update --init`.``
8. Agrega al `.gitignore` de la raíz las carpetas de los componentes.
9. En `agents/proyecto/001-arquitectura/000-indice.md`, si la sección "Organización de carpetas" está completa, agrega la carpeta `agents/`.
10. Haz commit en el repositorio del ecosistema.

El historial que `agents/proyecto/` haya tenido en el clon anterior no se traslada. Si
hace falta conservarlo, guarda una copia de ese clon antes del paso 4.

## 0.1.0

Primera versión de la plantilla.

- Pensada para un ecosistema de varios componentes, cada uno con su repositorio; un proyecto individual es un ecosistema de un componente.
- Plantillas: bitácora, componente, decisión, extensión, flujo, interfaz propia, interfaz de tercero, perfil, regla y requerimiento.
- Reglas: 001 idioma, 002 nombres de archivos, 003 fecha y hora, 004 extensiones, 005 commits.
- Flujo 001: requerimiento a implementación.
- Perfiles: 001 analista, 002 planificador, 003 implementador, 004 verificador.
- Arquitectura por categorías: aplicaciones, servicios e infraestructura.
- Interfaces clasificadas en propias y de terceros.
- Punto de entrada para agentes (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`) e instalación con `git clone`.
