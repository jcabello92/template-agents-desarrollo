---
tipo: flujo
id: 002
nombre: cambio-menor
version: 1.6
---

# Flujo: Cambio menor

## 1. Propósito

Resolver un cambio pequeño y acotado sin pasar por un requerimiento ni por una revisión.
Mantiene lo que hace retomable el trabajo (una bitácora con su punto de retoma) y la
aceptación del humano, y elimina lo demás.

## 2. Cuándo aplica

- **Se inicia cuando:** el humano pide directamente un cambio, y el cambio cumple **todas** las condiciones de cambio menor.
- **No aplica cuando:** no se cumple alguna condición. En ese caso corresponde el [flujo 001](001-requerimiento-a-implementacion.md).

### Condiciones de cambio menor

| # | Condición |
|---|---|
| 1 | Qué hay que hacer y cuándo está terminado se entiende del pedido, sin dudas que aclarar |
| 2 | Afecta a un solo componente |
| 3 | No crea ni modifica interfaces, propias o de terceros |
| 4 | No crea componentes ni cambia la arquitectura (tecnología, ejecución, relaciones, configuración) |
| 5 | No implica decisiones relevantes, según la [plantilla de decisión](../001-plantillas/XXX-decision.md) |
| 6 | Cabe en un plan corto (como referencia, hasta cinco pasos) que se completa en una sola sesión |

Algunos ejemplos son corregir un error acotado, cambiar un texto o un estilo, agregar una
prueba que falta o actualizar una dependencia a una versión de parche.

Si el agente duda de si una condición se cumple, se considera que no se cumple: lo dice y
pregunta al humano qué flujo seguir. Si el humano pide expresamente este flujo para algo
que no cumple las condiciones, el agente le indica cuál no se cumple antes de seguir.

## 3. Participantes

| Participante | Perfil | Responsabilidad en este flujo |
|---|---|---|
| Humano | — | Pide el cambio, aprueba el plan, aprueba que se suba la rama y se abra el PR, acepta el resultado y mergea el PR (o le pide al agente que lo haga) |
| Agente | `planificador` | Confirma que es un cambio menor y crea la bitácora con el plan |
| Agente | `implementador` | Ejecuta el plan y registra avances |
| Agente | `verificador` | Comprueba el resultado y cierra |

Lo habitual es que un mismo agente asuma los tres perfiles en una sola sesión.

## 4. Artefactos

| Artefacto | Ubicación | Plantilla | Lo crea / lo modifica |
|---|---|---|---|
| Bitácora | `proyecto/004-bitacoras/` | `XXX-bitacora.md` | Lo crea y lo modifica el agente, con `flujo: 002` |

No hay requerimiento: el pedido del humano se transcribe en la sección "Origen" de la
bitácora. Por las condiciones 3, 4 y 5, este flujo no crea decisiones ni modifica
interfaces o arquitectura.

## 5. Estados

### Bitácora

Usa los mismos estados y transiciones que el flujo 001, para que la búsqueda de trabajo pendiente al
iniciar una sesión los encuentre igual.

| Estado | Significado | Siguiente estado posible |
|---|---|---|
| `planificada` | Tiene plan y criterios de aceptación; espera aprobación del humano | `en-ejecucion`, `cancelada` |
| `en-ejecucion` | El plan se está ejecutando | `bloqueada`, `en-verificacion`, `planificada` (si el plan resulta inviable), `cancelada` |
| `bloqueada` | Necesita una respuesta o acción del humano para continuar | `en-ejecucion`, `planificada` (si hay que rehacer el plan), `cancelada` |
| `en-verificacion` | La implementación terminó y se está comprobando | `en-ejecucion` (si falla o la revisión de un PR pide cambios), `finalizada`, `cancelada` |
| `finalizada` | Verificada, aceptada por el humano y cerrada | — |
| `cancelada` | Se abandonó o se pasó al flujo 001; el motivo queda registrado | — |

## 6. Resumen de etapas

| # | Etapa | Perfil | Estado resultante | Punto de control humano |
|---|---|---|---|---|
| 1 | Registro | `planificador` | Bitácora `planificada` | Sí: aprobar el plan, salvo que el pedido ya lo apruebe |
| 2 | Ejecución | `implementador` | Bitácora `en-ejecucion` | Sí: aprobar que se suba la rama y se abra el PR, salvo que el pedido ya lo apruebe |
| 3 | Verificación y cierre | `verificador` | Bitácora `en-verificacion` y luego `finalizada` | Sí: aceptar el resultado y mergear el PR |

## 7. Detalle de etapas

### Etapa 1: Registro

- **Objetivo:** confirmar que es un cambio menor y dejar el plan por escrito.
- **Perfil:** `planificador`.
- **Entrada:** un pedido directo del humano.
- **Pasos:**
  1. Leer el índice de arquitectura y el código afectado.
  2. Revisar las condiciones de cambio menor. Si alguna no se cumple, decirlo al humano y proponer escribir un requerimiento para el flujo 001. No se crea la bitácora.
  3. Crear la bitácora a partir de `XXX-bitacora.md`, con el nombre `YYYYMMDD-HHMMSS-<tema>.md` y `flujo: 002` en el encabezado.
  4. En "Origen", transcribir el pedido del humano con su fecha (UTC).
  5. Escribir un plan corto, indicando en cada paso el componente.
  6. Escribir los criterios de aceptación a partir del pedido, incluida la documentación del producto que deba actualizarse.
  7. Marcar la bitácora como `planificada` y presentar el plan al humano.
- **Documenta:** el origen, el plan y los criterios, en la bitácora.
- **Salida:** bitácora `planificada`.
- **Punto de control humano:** el humano aprueba el plan. Si el pedido ya indicaba avanzar sin revisión ("hazlo directamente"), en "Aprobación del plan" se registra `aprobado en el pedido` y se pasa a la etapa 2 sin esperar.

### Etapa 2: Ejecución

- **Objetivo:** implementar el plan aprobado.
- **Perfil:** `implementador`.
- **Entrada:** bitácora `planificada` con el plan aprobado.
- **Pasos:**
  1. Marcar la bitácora como `en-ejecucion`.
  2. Crear la rama de trabajo en el componente y registrarla en "Ramas y PR" (regla 006).
  3. Ejecutar los pasos del plan en orden, con commits en esa rama.
  4. Al terminar cada paso, registrar el avance y actualizar el "Punto de retoma".
  5. Si alguna condición de cambio menor deja de cumplirse, detenerse: ver la sección 9.
  6. Con todos los pasos completos y la aprobación del humano, subir la rama y abrir el PR. Registrarlo en "Ramas y PR".
- **Documenta:** avances, punto de retoma, rama y PR, a medida que ocurren.
- **Salida:** todos los pasos del plan ejecutados y el PR abierto.
- **Punto de control humano:** aprobar que se suba la rama y se abra el PR. Si el pedido ya lo indicaba expresamente ("hazlo y abre el PR"), se registra en "Registro de avances" y no se espera. Fuera de eso, ninguno, salvo que la bitácora quede `bloqueada`.

### Etapa 3: Verificación y cierre

- **Objetivo:** comprobar el resultado y cerrar el trabajo.
- **Perfil:** `verificador`.
- **Entrada:** bitácora `en-ejecucion` con todos los pasos completados y el PR abierto (en un repositorio sin remoto, la rama lista para revisar; ver la regla 006).
- **Pasos:**
  1. Marcar la bitácora como `en-verificacion`.
  2. Ejecutar las pruebas que correspondan sobre la rama, y revisar el resultado de la integración continua del PR si existe.
  3. Revisar cada criterio de aceptación y registrar si se cumple, con su evidencia. Si alguno falla, registrar qué falla y volver a la etapa 2.
  4. Revisar el checklist de consistencia: confirmar que no se tocaron interfaces, arquitectura ni decisiones, que la documentación del producto exigida está actualizada, y que la rama y el PR están registrados en "Ramas y PR".
  5. Escribir el resumen final y presentar el resultado al humano, con el PR a mergear.
  6. Con la aceptación del humano, mergear el PR: lo mergea el humano, o el agente si el humano se lo pide expresamente (regla 006). Registrar el merge en "Ramas y PR".
  7. Con el PR mergeado (o la rama mergeada localmente, en un repositorio sin remoto), o con la indicación del humano de cerrar igual, marcar la bitácora como `finalizada`.
- **Documenta:** el resultado de las pruebas y de cada criterio, el checklist, el resumen final y el estado del PR, en la bitácora.
- **Salida:** bitácora `finalizada`.
- **Punto de control humano:** el humano acepta el resultado. Si no lo acepta, registrar el motivo y volver a la etapa que corresponda.

A diferencia del flujo 001, la verificación puede hacerse en la misma sesión que la
ejecución.

## 8. Interrupción y retoma

- Igual que en el flujo 001: el "Punto de retoma" se actualiza al terminar cada paso.
- Al iniciar una sesión, la búsqueda de bitácoras pendientes incluye las de este flujo. El campo `flujo:` del encabezado indica qué flujo seguir al retomarlas.

## 9. Excepciones

| Situación | Qué hacer | Estado resultante |
|---|---|---|
| El pedido no cumple las condiciones de cambio menor | Decirlo al humano y proponer el flujo 001. No crear la bitácora | — |
| Durante la ejecución, una condición de cambio menor deja de cumplirse | Detenerse, registrar en "Bloqueos" qué condición dejó de cumplirse y preguntar al humano si se pasa al flujo 001 o se reduce el alcance | Bitácora `bloqueada` |
| El humano decide pasar al flujo 001 | Registrar el motivo y lo hecho hasta ahí. El humano escribe el requerimiento, que en "Referencias" enlaza esta bitácora. Si ya hay una rama, la nueva bitácora creará la suya a partir de ella al empezar su ejecución, para conservar lo hecho. El PR se cierra sin merge, con la aprobación del humano; la rama se conserva hasta entonces y luego se borra, también con su aprobación (regla 006) | Bitácora `cancelada` |
| El humano decide reducir el alcance | Rehacer el plan dentro de las condiciones y pedir de nuevo la aprobación | Bitácora `planificada` |
| Un paso del plan resulta inviable | Registrar el motivo y volver a la etapa 1 para rehacer el plan, dentro de las condiciones de cambio menor | Bitácora `planificada` (con plan nuevo) |
| Se necesita una respuesta o acción del humano | Registrar en "Bloqueos" qué se necesita y por qué | Bitácora `bloqueada` |
| Un criterio de aceptación falla | Registrar qué falla y volver a la etapa 2 | Bitácora `en-ejecucion` |
| La revisión del PR pide cambios | Registrar los comentarios y volver a la etapa 2; los cambios se commitean en la misma rama | Bitácora `en-ejecucion` |
| El humano no acepta el resultado | Registrar el motivo y volver a la etapa que corresponda | Según la etapa |
| El humano cancela el trabajo | Registrar el motivo en la bitácora y, con la aprobación del humano, cerrar el PR sin merge si está abierto y borrar la rama (regla 006) | Bitácora `cancelada` |

## 10. Referencias

- [Flujo 001: Requerimiento a implementación](001-requerimiento-a-implementacion.md)
- [Plantilla de bitácora](../001-plantillas/XXX-bitacora.md)
- [Plantilla de decisión](../001-plantillas/XXX-decision.md)
- [Perfil 002: Planificador](../004-perfiles/002-planificador.md)
- [Perfil 003: Implementador](../004-perfiles/003-implementador.md)
- [Perfil 004: Verificador](../004-perfiles/004-verificador.md)
- [Regla 003: Fecha y hora](../002-reglas/003-fecha-y-hora.md)
- [Regla 005: Commits](../002-reglas/005-commits.md)
- [Regla 006: Ramas y PR](../002-reglas/006-ramas-y-pr.md)
