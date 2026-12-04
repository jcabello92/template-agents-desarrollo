---
tipo: flujo
id: 001
nombre: requerimiento-a-implementacion
version: 1.9
---

# Flujo: Requerimiento a implementación

## 1. Propósito

Llevar un requerimiento del humano, escrito por él o dictado al agente, hasta su implementación verificada.
Cada paso queda documentado de forma que cualquier sesión o agente pueda retomar el
trabajo en el punto exacto donde quedó.

## 2. Cuándo aplica

- **Se inicia cuando:** existe un requerimiento en estado `pendiente` en `proyecto/003-requerimientos/`, o el humano describe en el chat algo nuevo que necesita y que no es un cambio menor (captura asistida, etapa 1).
- **No aplica cuando:** el pedido no es algo que haya que construir o cambiar con un requerimiento. Si es un cambio pequeño y acotado pedido directamente por el humano, corresponde el [flujo 002](002-cambio-menor.md); en otros casos (por ejemplo, un procedimiento operativo), otro flujo.

## 3. Participantes

| Participante | Perfil | Responsabilidad en este flujo |
|---|---|---|
| Humano | — | Escribe el requerimiento, o lo dicta y confirma el borrador; responde observaciones, aprueba el plan, aprueba que se suban las ramas y se abran los PR, acepta el resultado y mergea los PR (o le pide al agente que lo haga) |
| Agente | `analista` | Redacta el requerimiento que dicta el humano (captura asistida), lo revisa y detecta ambigüedades |
| Agente | `planificador` | Crea la bitácora con el plan y los criterios de aceptación |
| Agente | `implementador` | Ejecuta el plan y registra avances |
| Agente | `verificador` | Comprueba el resultado contra los criterios de aceptación |

Un mismo agente puede asumir varios perfiles, uno por etapa.

## 4. Artefactos

| Artefacto | Ubicación | Plantilla | Lo crea / lo modifica |
|---|---|---|---|
| Requerimiento | `proyecto/003-requerimientos/` | `XXX-requerimiento.md` | Lo crea el humano, o el agente a partir de lo que dicta el humano y con su confirmación. El agente lo modifica (estado, observaciones) |
| Bitácora | `proyecto/004-bitacoras/` | `XXX-bitacora.md` | Lo crea y lo modifica el agente |
| Decisión | `proyecto/002-decisiones/` | `XXX-decision.md` | Lo crea el agente cuando toma una decisión relevante |
| Interfaz | `proyecto/005-interfaces/001-propias/` o `002-terceros/` | `XXX-interfaz-propia.md` / `XXX-interfaz-tercero.md` | Lo crea o modifica el agente cuando cambia un contrato |
| Componente | `proyecto/001-arquitectura/<categoría>/` | `XXX-componente.md` | Lo crea o modifica el agente cuando cambia la arquitectura |

## 5. Estados

### Requerimiento

| Estado | Significado | Siguiente estado posible |
|---|---|---|
| `pendiente` | Escrito o confirmado por el humano, aún no revisado | `observado`, `revisado` |
| `observado` | Tiene dudas o ambigüedades que el humano debe responder | `pendiente` (tras responder) |
| `revisado` | Está claro y listo para planificar; aún no tiene bitácora | `planificado` |
| `planificado` | Ya tiene bitácora; su avance se sigue en ella | `revisado` (si la bitácora se cancela y se vuelve a planificar), `descartado` |
| `descartado` | No se implementará; el motivo queda en la bitácora cancelada | — |

### Bitácora

| Estado | Significado | Siguiente estado posible |
|---|---|---|
| `planificada` | Tiene plan y criterios de aceptación; espera aprobación del humano | `en-ejecucion`, `cancelada` |
| `en-ejecucion` | El plan se está ejecutando | `bloqueada`, `en-verificacion`, `planificada` (si el plan resulta inviable), `cancelada` |
| `bloqueada` | Necesita una respuesta o acción del humano para continuar | `en-ejecucion`, `planificada` (si hay que rehacer el plan), `cancelada` |
| `en-verificacion` | La implementación terminó y se está comprobando | `en-ejecucion` (si falla o la revisión de un PR pide cambios), `finalizada`, `cancelada` |
| `finalizada` | Verificada, aceptada por el humano y cerrada | — |
| `cancelada` | Se abandonó; el motivo queda registrado en la bitácora | — |

## 6. Resumen de etapas

| # | Etapa | Perfil | Estado resultante | Punto de control humano |
|---|---|---|---|---|
| 1 | Captura | Humano, o `analista` (captura asistida) | Requerimiento `pendiente` | Sí, en la captura asistida: confirmar el borrador |
| 2 | Revisión | `analista` | Requerimiento `observado` o `revisado` | Sí, si queda `observado` |
| 3 | Planificación | `planificador` | Requerimiento `planificado` y bitácora `planificada` | Sí: aprobar el plan |
| 4 | Ejecución | `implementador` | Bitácora `en-ejecucion` | Sí: aprobar que se suban las ramas y se abran los PR |
| 5 | Verificación | `verificador` | Bitácora `en-verificacion` | No |
| 6 | Cierre | `verificador` | Bitácora `finalizada` | Sí: aceptar el resultado y mergear los PR |

## 7. Detalle de etapas

### Etapa 1: Captura

- **Objetivo:** dejar por escrito qué se necesita.
- **Perfil:** humano, o `analista` en la captura asistida.
- **Entrada:** una necesidad.
- **Pasos:** el requerimiento se captura de una de estas dos formas.
  - **El humano lo escribe:**
    1. Crear el requerimiento a partir de la plantilla `XXX-requerimiento.md`, con el siguiente correlativo (regla 002).
    2. Dejarlo con estado `pendiente`.
  - **Captura asistida** (el humano describe en el chat lo que necesita):
    1. Revisar los requerimientos de `proyecto/003-requerimientos/`, para no duplicar uno que ya exista. Si hay uno parecido, preguntar al humano si es el mismo.
    2. Redactar las secciones 1 a 6 de la plantilla a partir de lo que dijo el humano, con sus palabras en lo posible. No completar con supuestos: si falta algo para el "Resultado esperado" o el alcance, preguntarlo antes de seguir.
    3. Mostrar el borrador al humano y aplicar sus correcciones.
    4. Con la confirmación del humano, crear el archivo con estado `pendiente` y commitearlo (regla 005).
- **Documenta:** el requerimiento.
- **Salida:** requerimiento `pendiente`.
- **Punto de control humano:** en la captura asistida, el humano confirma el borrador antes de que se guarde. Si lo escribe el humano, ninguno.

La captura asistida no reemplaza la revisión: el requerimiento confirmado pasa igual por la
etapa 2, que lo lee como quedó escrito.

### Etapa 2: Revisión

- **Objetivo:** confirmar que el requerimiento se entiende y se puede implementar.
- **Perfil:** `analista`.
- **Entrada:** requerimiento `pendiente`.
- **Pasos:**
  1. Leer el requerimiento.
  2. Leer el índice de arquitectura e identificar qué componentes afecta el requerimiento.
  3. Leer el contexto relacionado: esos componentes, y las decisiones e interfaces que los afecten.
  4. Identificar ambigüedades, contradicciones o información faltante.
  5. Registrar en el requerimiento los componentes afectados.
  6. Si hay dudas: registrarlas en el requerimiento y marcarlo `observado`.
  7. Si está claro: marcarlo `revisado`.
- **Documenta:** los componentes afectados, y las preguntas y luego las respuestas del humano, en el propio requerimiento.
- **Salida:** requerimiento `observado` o `revisado`.
- **Punto de control humano:** si queda `observado`, el humano responde y lo devuelve a `pendiente` para una nueva revisión.

### Etapa 3: Planificación

- **Objetivo:** definir cómo se implementará y cómo se sabrá que está bien hecho.
- **Perfil:** `planificador`.
- **Entrada:** requerimiento `revisado`.
- **Pasos:**
  1. Crear la bitácora a partir de `XXX-bitacora.md`, con el nombre `YYYYMMDD-HHMMSS-<tema>.md` y `flujo: 001` en el encabezado.
  2. Completar la sección "Origen" con un link relativo al requerimiento, agregar en la sección "Bitácoras" del requerimiento un link de vuelta a la bitácora y marcar el requerimiento como `planificado`.
  3. Escribir el plan como pasos concretos y verificables, indicando en cada paso el componente en que se ejecuta. Si afecta a más de un componente, indicar el orden de merge de los PR (regla 006).
  4. Escribir los criterios de aceptación. Incluir la documentación del producto que deba actualizarse (README, documentación de API, etc.).
  5. Si el plan implica decisiones relevantes, describirlas en el plan. Al aprobar el plan, el humano las aprueba también, y se registran como `aceptada`.
  6. Marcar la bitácora como `planificada`.
- **Documenta:** el plan y los criterios de aceptación, en la bitácora; el link a la bitácora y el nuevo estado, en el requerimiento.
- **Salida:** requerimiento `planificado` y bitácora `planificada`.
- **Punto de control humano:** el humano aprueba el plan, o pide cambios, antes de ejecutar.

### Etapa 4: Ejecución

- **Objetivo:** implementar el plan aprobado.
- **Perfil:** `implementador`.
- **Entrada:** bitácora `planificada` con el plan aprobado.
- **Pasos:**
  1. Marcar la bitácora como `en-ejecucion`.
  2. Crear la rama de trabajo en cada componente afectado y registrarla en "Ramas y PR" (regla 006).
  3. Ejecutar los pasos del plan en orden, con commits en esa rama.
  4. Al terminar cada paso, registrar el avance y actualizar el "Punto de retoma".
  5. Cuando se tome una decisión relevante, crear la decisión en `proyecto/002-decisiones/` en ese momento y enlazarla desde la bitácora. Si la decisión requiere aprobación del humano (ver la plantilla de decisión), queda `propuesta` y la bitácora pasa a `bloqueada` hasta que el humano responda. Si la aprueba, pasa a `aceptada`; si la rechaza, pasa a `rechazada` (ver la sección 9).
  6. Cuando cambie un contrato, actualizar `proyecto/005-interfaces/` en ese momento.
  7. Cuando cambie un componente (tecnología, ejecución, relaciones, configuración) o se cree uno nuevo, actualizar `proyecto/001-arquitectura/` y su índice en ese momento.
  8. Si el plan resulta inviable, registrar el motivo y volver a la etapa 3.
  9. Con todos los pasos completos y la aprobación del humano, subir las ramas y abrir un PR por componente afectado. Registrarlos en "Ramas y PR".
- **Documenta:** avances, punto de retoma, decisiones, interfaces, arquitectura, ramas y PR, a medida que ocurren.
- **Salida:** todos los pasos del plan ejecutados y un PR abierto por componente afectado.
- **Punto de control humano:** aprobar que se suban las ramas y se abran los PR. Fuera de eso, ninguno, salvo que la bitácora quede `bloqueada`.

### Etapa 5: Verificación

- **Objetivo:** comprobar que el resultado cumple los criterios de aceptación.
- **Perfil:** `verificador`.
- **Entrada:** bitácora `en-ejecucion` con todos los pasos completados y sus PR abiertos (en un repositorio sin remoto, la rama lista para revisar; ver la regla 006).
- **Pasos:**
  1. Marcar la bitácora como `en-verificacion`.
  2. Ejecutar las pruebas que correspondan sobre la rama de cada componente, y revisar el resultado de la integración continua de cada PR si existe.
  3. Revisar cada criterio de aceptación y registrar si se cumple.
  4. Si algún criterio falla: registrar qué falla y volver a la etapa 4.
- **Documenta:** el resultado de las pruebas y de cada criterio, en la bitácora.
- **Salida:** todos los criterios cumplidos.
- **Punto de control humano:** ninguno.

### Etapa 6: Cierre

- **Objetivo:** confirmar que todo quedó documentado y cerrar el trabajo.
- **Perfil:** `verificador`.
- **Entrada:** bitácora `en-verificacion` con todos los criterios cumplidos.
- **Pasos:**
  1. Revisar el checklist de consistencia:
     - Las decisiones tomadas están en `proyecto/002-decisiones/` y enlazadas desde la bitácora.
     - `proyecto/005-interfaces/` refleja lo que realmente quedó implementado.
     - `proyecto/001-arquitectura/` y su índice reflejan lo que realmente quedó implementado.
     - La documentación del producto exigida en los criterios está actualizada.
     - Cada rama y cada PR están registrados en "Ramas y PR", con el orden de merge.
  2. Completar lo que falte.
  3. Escribir el resumen final en la bitácora.
  4. Presentar el resultado al humano, con los PR a mergear y su orden.
  5. Con la aceptación del humano, mergear los PR en el orden del plan: los mergea el humano, o el agente si el humano se lo pide expresamente (regla 006). Registrar cada merge en "Ramas y PR".
  6. Con todos los PR mergeados (o las ramas mergeadas localmente, en repositorios sin remoto), o con la indicación del humano de cerrar igual, marcar la bitácora como `finalizada`.
- **Documenta:** el resumen final, lo que se haya completado en el checklist y el estado de cada PR.
- **Salida:** bitácora `finalizada`.
- **Punto de control humano:** el humano acepta el resultado. Si no lo acepta, registrar el motivo y volver a la etapa que corresponda.

## 8. Interrupción y retoma

- El "Punto de retoma" de la bitácora se actualiza al terminar cada paso, no al final de la sesión. Así, una interrupción inesperada pierde como máximo el paso en curso.
- El "Punto de retoma" indica qué se completó, qué falta y cuál es el siguiente paso concreto.
- Al iniciar una sesión, el agente busca el trabajo pendiente como indica `marco/AGENTS.md` ("Al iniciar cada sesión"): primero las bitácoras empezadas, cuyo "Punto de retoma" lee, y después los requerimientos `revisado`, `pendiente` y `observado`, en ese orden. Los requerimientos `planificado` no se listan: su avance se sigue en su bitácora.

## 9. Excepciones

| Situación | Qué hacer | Estado resultante |
|---|---|---|
| Se necesita una respuesta o acción del humano durante la ejecución | Registrar en la bitácora qué se necesita y por qué | Bitácora `bloqueada` |
| Una decisión requiere aprobación del humano | Registrarla como `propuesta`, anotar en "Bloqueos" qué se necesita y esperar. Al aprobarse, pasa a `aceptada` | Bitácora `bloqueada`, luego `en-ejecucion` |
| El humano rechaza una decisión `propuesta` | Marcarla como `rechazada`, con el motivo en su historial, y registrar la respuesta en "Bloqueos". Seguir con otra alternativa; si ninguna cabe en el plan, registrar el motivo y volver a la etapa 3 | Bitácora `en-ejecucion`, o `planificada` (con plan nuevo) |
| El plan resulta inviable durante la ejecución | Registrar el motivo y volver a la etapa 3 | Bitácora `planificada` (con plan nuevo) |
| Un criterio de aceptación falla | Registrar qué falla y volver a la etapa 4 | Bitácora `en-ejecucion` |
| La revisión de un PR pide cambios | Registrar los comentarios y volver a la etapa 4; los cambios se commitean en la misma rama | Bitácora `en-ejecucion` |
| El humano no acepta el resultado | Registrar el motivo y volver a la etapa que corresponda | Según la etapa |
| El humano cancela el trabajo | Registrar el motivo en la bitácora y preguntar al humano si el requerimiento se volverá a planificar o se descarta. Con su aprobación, cerrar sin merge los PR abiertos, borrar las ramas, revertir las interfaces y la arquitectura que cambió la bitácora, y actualizar sus decisiones según su estado, salvo que la nueva bitácora vaya a continuar el trabajo: en ese caso las ramas y esos documentos se conservan (regla 006) | Bitácora `cancelada`; requerimiento `revisado` (se vuelve a planificar) o `descartado` |

## 10. Referencias

- [Plantilla de requerimiento](../001-plantillas/XXX-requerimiento.md)
- [Flujo 002: Cambio menor](002-cambio-menor.md)
- [Plantilla de bitácora](../001-plantillas/XXX-bitacora.md)
- [Plantilla de decisión](../001-plantillas/XXX-decision.md)
- [Plantilla de interfaz propia](../001-plantillas/XXX-interfaz-propia.md)
- [Plantilla de interfaz de tercero](../001-plantillas/XXX-interfaz-tercero.md)
- [Plantilla de componente](../001-plantillas/XXX-componente.md)
- [Índice de arquitectura](../../proyecto/001-arquitectura/000-indice.md)
- [Regla 006: Ramas y PR](../002-reglas/006-ramas-y-pr.md)
