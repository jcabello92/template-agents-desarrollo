---
tipo: bitacora
id: <YYYYMMDD-HHMMSS>
nombre: <tema>
flujo: <001 | 002>
estado: planificada
---

# Bitácora <YYYYMMDD-HHMMSS>: <Tema legible>

<!--
Plantilla de bitácora. La crea y la mantiene el agente.
- Nombre del archivo: <YYYYMMDD-HHMMSS>-<tema>.md, con la hora en UTC obtenida del sistema.
- Campo `flujo:` el flujo que sigue la bitácora: 001 (requerimiento a implementación) o 002 (cambio menor). Indica cómo retomarla.
- Estados válidos: ver la sección 5 del flujo indicado en `flujo:`, en marco/003-flujos/.
- El campo `estado:` del encabezado se actualiza en cada cambio de estado.
- Reemplaza todo lo que esté entre < >.
- Borra estos comentarios de guía al terminar.
- Si una sección no aplica, escribe "No aplica" en vez de borrarla.
-->

## 1. Origen

<!--
Lo que originó esta bitácora. Obligatorio.
- Flujo 001: link relativo al requerimiento.
- Flujo 002: el pedido del humano, transcrito textualmente, con su fecha (UTC).
-->

- <[Requerimiento NNN: Nombre](../003-requerimientos/NNN-nombre.md)>
- <Pedido del humano, YYYYMMDD-HHMMSS: "texto del pedido">

## 2. Punto de retoma

<!--
Se actualiza al terminar cada paso, no al final de la sesión. Debe permitir que otra
sesión u otro agente continúe sin leer el resto de la bitácora.
-->

- **Completado:** <qué está hecho>
- **Pendiente:** <qué falta>
- **Siguiente paso:** <acción concreta con la que se continúa>

## 3. Plan

<!--
Pasos concretos y verificables. Se marcan con [x] a medida que se completan.
Cada paso indica entre corchetes el componente en que se ejecuta.
Si el trabajo afecta a más de un componente, el plan indica el orden de merge de los PR
(regla 006).
Si el plan implica decisiones relevantes, se describen aquí: al aprobar el plan, el
humano las aprueba también.
El humano aprueba este plan antes de pasar a ejecución.
-->

- [ ] 1. [<componente>] <paso>

**Aprobación del plan:** <pendiente / aprobado el YYYYMMDD-HHMMSS / aprobado en el pedido (solo flujo 002)>

## 4. Criterios de aceptación

<!--
Derivados del "Resultado esperado" del requerimiento (flujo 001) o del pedido del humano
(flujo 002). Incluye la documentación del producto
que deba actualizarse. Las columnas "Cumple" y "Evidencia" se completan en la verificación.
-->

| # | Criterio | Cumple | Evidencia |
|---|---|---|---|
| 1 | <criterio verificable> | <sí / no> | <prueba, archivo o resultado que lo demuestra> |

## 5. Registro de avances

<!--
Una entrada por cada avance relevante o cambio de estado, en orden cronológico.
La hora en UTC, obtenida del sistema.
-->

| Fecha (UTC) | Estado | Avance |
|---|---|---|
| <YYYYMMDD-HHMMSS> | `<estado>` | <qué se hizo> |

## 6. Decisiones

<!-- Links a las decisiones registradas en proyecto/002-decisiones/ durante este trabajo. -->

- <[Decisión NNN: Nombre](../002-decisiones/NNN-nombre.md)>

## 7. Arquitectura e interfaces modificadas

<!--
Links a los componentes creados o modificados en proyecto/001-arquitectura/ y a las
interfaces creadas o modificadas en proyecto/005-interfaces/.
-->

- <[Componente](../001-arquitectura/NNN-categoria/NNN-componente.md)>
- <[Interfaz](../005-interfaces/NNN-tipo/NNN-nombre.md)>

## 8. Ramas y PR

<!--
Una fila por cada componente afectado, según la regla 006. La rama se llama
bitacora/<YYYYMMDD-HHMMSS-tema>, igual en todos los componentes. El "Orden" es el orden de merge
indicado en el plan. Estados del PR: sin-pr, abierto, mergeado, cerrado.
-->

| Orden | Componente | Rama | PR | Estado |
|---|---|---|---|---|
| 1 | <componente> | `bitacora/<YYYYMMDD-HHMMSS>-<tema>` | <link al PR> | `<estado>` |

## 9. Bloqueos

<!--
Se completa cuando la bitácora queda `bloqueada`: qué se necesita del humano y por qué.
Al resolverse, se registra la respuesta y no se borra la entrada.
-->

| Fecha (UTC) | Qué se necesita | Respuesta |
|---|---|---|
| <YYYYMMDD-HHMMSS> | <pregunta o acción requerida> | <respuesta del humano> |

## 10. Verificación

<!-- Pruebas ejecutadas y su resultado. El detalle por criterio va en la sección 4. -->

- <prueba ejecutada>: <resultado>

## 11. Cierre

### Checklist de consistencia

- [ ] Las decisiones tomadas están en `proyecto/002-decisiones/` y enlazadas en la sección 6.
- [ ] `proyecto/005-interfaces/` refleja lo que realmente quedó implementado.
- [ ] `proyecto/001-arquitectura/` y su índice reflejan lo que realmente quedó implementado.
- [ ] La documentación del producto exigida en los criterios está actualizada.
- [ ] Cada rama y cada PR están registrados en la sección 8, con el orden de merge. Que estén mergeados se comprueba después, antes de marcar la bitácora como `finalizada`.

### Resumen final

<!-- Qué se entregó. Si la bitácora quedó `cancelada`, el motivo de la cancelación. -->

**Aceptación del humano:** <pendiente / aceptado el YYYYMMDD-HHMMSS>
