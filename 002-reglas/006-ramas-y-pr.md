---
tipo: regla
id: 006
nombre: ramas-y-pr
version: 1.10
---

# Regla 006: Ramas y PR

## 1. Propósito

Que el trabajo de cada bitácora llegue a la rama principal de cada componente de forma
revisable y en un orden seguro, y que desde la bitácora se pueda saber en qué rama y en
qué PR está cada cambio. En un ecosistema, un mismo trabajo puede tocar varios
repositorios: esta regla define cómo coordinarlos.

## 2. Regla

- En el repositorio de un componente, el agente no debe commitear directamente en la rama principal: cada bitácora trabaja en su propia rama.
- La rama se llama `bitacora/<YYYYMMDD-HHMMSS-tema>`, con el nombre del archivo de la bitácora sin `.md`, y debe partir de la rama principal actualizada del componente, salvo cuando continúa una bitácora cancelada (ver más abajo).
- Si la bitácora afecta a varios componentes, la rama debe tener el mismo nombre en todos.
- Si una bitácora se cancela, su PR se cierra sin merge y su rama se borra, ambos con la aprobación del humano, salvo que otra bitácora vaya a continuar el trabajo. Lo mismo vale para la documentación que la bitácora cambió en `agents/proyecto/` (ver "Documentación de una bitácora cancelada").
- Una rama pertenece a una sola bitácora. Si una bitácora nueva continúa el trabajo de otra que se canceló (por ejemplo, al pasar del flujo 002 al 001), crea su propia rama a partir de la anterior. Al cancelar la bitácora anterior, su PR se cierra sin merge, pero su rama se conserva hasta que la nueva bitácora crea la suya a partir de ella; recién entonces se borra, con la aprobación del humano.
- Al terminar la ejecución, se debe abrir un PR por cada repositorio afectado, con link a la bitácora. Subir la rama y abrir el PR requieren la aprobación del humano (regla 005).
- El agente no debe hacer el merge de un PR, salvo que el humano se lo pida expresamente para ese PR.
- Si hay varios PR, el orden de merge debe respetar las dependencias: primero el componente que ofrece un contrato, después los que lo consumen.
- Cada rama y cada PR deben registrarse en la sección "Ramas y PR" de la bitácora, con su estado.
- El agente no debe reescribir el historial de una rama ya subida (`push --force`, `rebase`) ni borrarla sin la aprobación del humano.
- La documentación de `agents/proyecto/` se commitea directamente en la rama principal del repositorio del ecosistema, sin ramas ni PR. En un proyecto individual se aplica la variante de la sección "Proyecto individual".
- Si el repositorio de un componente ya tiene su propia convención de ramas o PR, se sigue la del repositorio y se informa al humano.

## 3. Detalle

### Por qué la documentación va directo a la rama principal

Al iniciar una sesión, el agente busca el trabajo pendiente en `agents/proyecto/`. Si una
bitácora viviera en una rama, una sesión nueva no la encontraría y el trabajo no se
podría retomar. Por eso el estado del trabajo siempre está en la rama principal del
repositorio del ecosistema, aunque el código esté en una rama del componente.

### Documentación de una bitácora cancelada

Durante la ejecución, el implementador actualiza interfaces y arquitectura, y registra
decisiones, en el momento en que ocurren. En un ecosistema, esos cambios llegan a la rama
principal del repositorio del ecosistema antes de que el código se integre. Si la
bitácora se cancela y ninguna otra va a continuar el trabajo, describen algo que no
existe. Por eso, con la aprobación del humano, el agente:

- Revierte en `proyecto/005-interfaces/` y `proyecto/001-arquitectura/` los cambios que hizo la bitácora, editando los documentos para devolverlos a su estado anterior, y agrega en el "Historial de cambios" de cada uno una entrada que diga que se revirtió, con link a la bitácora cancelada. Un documento que la bitácora creó no se borra: pasa a `retirada` (interfaz) o `retirado` (componente), y el índice de arquitectura refleja ese estado. No se usa `git revert`, porque un commit puede incluir también la bitácora (regla 005) y porque borraría las entradas del historial.
- Actualiza las decisiones que registró la bitácora según su estado, con el motivo en su historial:
  - `aceptada`: pasa a `obsoleta`, salvo que el humano indique conservarla porque sigue siendo válida. Si reemplazaba a otra, la anterior vuelve a `aceptada`, con `reemplazada-por: ninguna` y una nota en su historial.
  - `propuesta`: pasa a `rechazada`, con la cancelación como motivo.
  - `rechazada`: no cambia.
- Commitea esos cambios con la línea `Bitácora:` de la bitácora cancelada, y registra en ella qué revirtió y qué decisiones marcó o conservó.

Si otra bitácora va a continuar el trabajo, esos documentos se conservan y la bitácora
nueva los toma como punto de partida.

En un proyecto individual no hace falta revertir: esos documentos están en la rama de la
bitácora y no llegan a la rama principal (ver la sección siguiente).

### Proyecto individual

En un proyecto individual, la documentación y el código comparten repositorio. Mientras
la rama de una bitácora está activa, commitear su documentación en la rama principal
obligaría a cambiar de rama en cada paso. Por eso:

- Hasta que empieza la ejecución, todo se commitea en la rama principal: el requerimiento, sus revisiones y la bitácora recién creada, en estado `planificada`. Así, una sesión nueva la encuentra como pendiente.
- Desde que se crea la rama de la bitácora y hasta su merge, los cambios de `agents/proyecto/` que corresponden a esa bitácora (la propia bitácora, sus decisiones, interfaces y arquitectura) se commitean en esa rama, junto con el código, y llegan a la rama principal con el merge.
- Lo que se registra después del merge (el estado `mergeado` del PR y la bitácora `finalizada`) ya no puede viajar en la rama: se commitea en la rama principal.
- Los cambios de `agents/proyecto/` que no corresponden a esa bitácora (por ejemplo, otro requerimiento) se siguen commiteando en la rama principal.
- Al retomar, si existe la rama `bitacora/<YYYYMMDD-HHMMSS-tema>` de una bitácora pendiente, el estado actualizado está en esa rama: el agente la abre antes de leer el "Punto de retoma".
- Si la bitácora termina sin merge (se cancela, o el humano indica cerrarla sin mergear), su registro completo está en la rama y la rama principal tiene una versión anterior. Para que no se pierda ni quede como pendiente:
  1. Si corresponde, con la aprobación del humano, el agente cierra el PR sin merge.
  2. Commitea en la rama de la bitácora su estado final (`cancelada` y el motivo, o `finalizada` y la indicación del humano) y el estado del PR.
  3. Lleva ese mismo archivo a la rama principal, sin cambios, y lo commitea ahí: `git checkout bitacora/<YYYYMMDD-HHMMSS-tema> -- agents/proyecto/004-bitacoras/<YYYYMMDD-HHMMSS-tema>.md`. Como el archivo queda idéntico en las dos ramas, un merge posterior de una rama que parta de esta no choca en él.
  4. Con la aprobación del humano, borra la rama, salvo que otra bitácora vaya a continuar el trabajo: en ese caso la rama se conserva hasta que la nueva bitácora crea la suya (ver la sección 2).

  Las decisiones, interfaces y arquitectura commiteadas en la rama no se llevan a la rama principal, porque describen un trabajo que no se integró. Si una bitácora nueva continúa el trabajo, las recibe con su rama.

### Ciclo de una rama

| Momento | Qué se hace | Quién |
|---|---|---|
| Inicio de la ejecución | Crear la rama en cada componente afectado, desde su rama principal actualizada o, si la bitácora continúa una cancelada, desde la rama de esa bitácora | Agente |
| Durante la ejecución | Commits en la rama, según la regla 005 | Agente |
| Fin de la ejecución | Subir la rama y abrir el PR en cada repositorio afectado | Agente, con aprobación del humano |
| Verificación | Verificar sobre la rama, incluido el resultado de la integración continua si existe | Agente |
| Revisión del PR | Si hay comentarios que requieren cambios, la bitácora vuelve a ejecución y los cambios se commitean en la misma rama | Humano y agente |
| Cierre | Merge de cada PR en el orden indicado en el plan | Humano, o el agente si el humano se lo pide |
| Después del merge | Borrar la rama, salvo que el repositorio indique otra cosa | Humano, o el agente con la aprobación del humano (borrar una rama remota es un push, regla 005) |
| Cancelación | Cerrar el PR sin merge y borrar la rama. Si otra bitácora va a continuar el trabajo, la rama se conserva hasta que esa bitácora crea la suya a partir de ella | Agente, con aprobación del humano |

La rama principal de cada componente está en su documento de arquitectura (sección
"Ubicación", campo "Rama principal").

### Contenido del PR

- **Título:** en el formato de la regla 005, resumiendo el cambio (`feat(auth): agrega inicio de sesión con Google`).
- **Descripción:**
  - El nombre de la bitácora (`YYYYMMDD-HHMMSS-tema`) y su ruta en el repositorio del ecosistema (o su URL, si el repositorio está publicado).
  - Un resumen de lo que cambia en este componente.
  - Los criterios de aceptación que corresponden a este componente.
  - Si hay PR relacionados en otros repositorios: su link y el orden de merge.

### Varios repositorios

- El planificador indica en el plan el orden de merge cuando el trabajo afecta a más de un componente.
- Si un componente consume un contrato que todavía no está mergeado, su PR se deja como borrador, o se indica en la descripción que depende del otro.
- Si un cambio de contrato rompe la compatibilidad, el plan debe contemplar cómo evitar que un componente quede roto entre un merge y el siguiente (por ejemplo, mantener temporalmente las dos versiones del contrato).

### Estados de un PR en la bitácora

| Estado | Significado |
|---|---|
| `sin-pr` | La rama existe, pero todavía no tiene PR (o el repositorio no tiene remoto) |
| `abierto` | El PR está abierto, esperando revisión o merge |
| `mergeado` | El PR se integró a la rama principal |
| `cerrado` | El PR se cerró sin merge (o, sin remoto, la rama se descartó sin merge); el motivo queda en el registro de avances |

## 4. Ejemplos

| Correcto | Incorrecto |
|---|---|
| Rama `bitacora/20261204-153012-login-con-google` en `service/auth` y en `app/web` | Commits del plan directamente en `main` del componente |
| PR de `service/auth` mergeado antes que el de `app/web`, que consume su nuevo endpoint | Mergear primero el consumidor, dejando la app web llamando a un endpoint que no existe |
| La bitácora de `agents/proyecto/` commiteada en `main` del repositorio del ecosistema | La bitácora en una rama del repositorio del ecosistema, invisible para una sesión nueva |
| En un proyecto individual, la bitácora creada en `main` y sus avances en la rama `bitacora/...` | En un proyecto individual, cambiar a `main` en cada paso para commitear la bitácora |
| El agente abre el PR después de que el humano aprueba subir la rama | El agente sube la rama y mergea el PR por su cuenta |

## 5. Excepciones

- Si el repositorio de un componente tiene su propia convención (por ejemplo, git flow con rama `develop`, o nombres de rama obligatorios), se sigue la del repositorio y se informa al humano.
- Si el repositorio no tiene remoto, no hay PR: se trabaja igual en una rama, el humano la revisa localmente y aprueba el merge. En "Ramas y PR" de la bitácora, la columna PR dice `sin remoto` y el estado pasa de `sin-pr` a `mergeado`, o a `cerrado` si la bitácora termina sin merge.
- Si el humano indica expresamente que un cambio se haga en la rama principal (por ejemplo, en un repositorio personal sin revisión), se registra esa indicación en la bitácora.

## 6. Referencias

- [Regla 005: Commits](005-commits.md)
- [Flujo 001: Requerimiento a implementación](../003-flujos/001-requerimiento-a-implementacion.md)
- [Flujo 002: Cambio menor](../003-flujos/002-cambio-menor.md)
- [Plantilla de bitácora](../001-plantillas/XXX-bitacora.md)
- [Plantilla de componente](../001-plantillas/XXX-componente.md)
