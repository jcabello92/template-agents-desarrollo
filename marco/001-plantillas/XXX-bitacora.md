---
tipo: bitacora
id: <YYYYMMDD-HHMMSS>
nombre: <tema>
estado: planificada
---

# Bitácora <YYYYMMDD-HHMMSS>: <Tema legible>

<!--
Plantilla de bitácora. La crea y la mantiene el agente.
- Nombre del archivo: <YYYYMMDD-HHMMSS>-<tema>.md, con la hora en UTC obtenida del sistema.
- Estados válidos: ver marco/003-flujos/001-requerimiento-a-implementacion.md, sección 5.
- El campo `estado:` del encabezado se actualiza en cada cambio de estado.
- Reemplaza todo lo que esté entre < >.
- Borra estos comentarios de guía al terminar.
- Si una sección no aplica, escribe "No aplica" en vez de borrarla.
-->

## 1. Origen

<!-- Link relativo a lo que originó esta bitácora. Obligatorio. -->

- <[Requerimiento NNN: Nombre](../003-requerimientos/NNN-nombre.md)>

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
Si el plan implica decisiones relevantes, se describen aquí: al aprobar el plan, el
humano las aprueba también.
El humano aprueba este plan antes de pasar a ejecución.
-->

- [ ] 1. [<componente>] <paso>

**Aprobación del plan:** <pendiente / aprobado el YYYYMMDD-HHMMSS>

## 4. Criterios de aceptación

<!--
Derivados del "Resultado esperado" del origen. Incluye la documentación del producto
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

## 8. Bloqueos

<!--
Se completa cuando la bitácora queda `bloqueada`: qué se necesita del humano y por qué.
Al resolverse, se registra la respuesta y no se borra la entrada.
-->

| Fecha (UTC) | Qué se necesita | Respuesta |
|---|---|---|
| <YYYYMMDD-HHMMSS> | <pregunta o acción requerida> | <respuesta del humano> |

## 9. Verificación

<!-- Pruebas ejecutadas y su resultado. El detalle por criterio va en la sección 4. -->

- <prueba ejecutada>: <resultado>

## 10. Cierre

### Checklist de consistencia

- [ ] Las decisiones tomadas están en `proyecto/002-decisiones/` y enlazadas en la sección 6.
- [ ] `proyecto/005-interfaces/` refleja lo que realmente quedó implementado.
- [ ] `proyecto/001-arquitectura/` y su índice reflejan lo que realmente quedó implementado.
- [ ] La documentación del producto exigida en los criterios está actualizada.

### Resumen final

<!-- Qué se entregó. Si la bitácora quedó `cancelada`, el motivo de la cancelación. -->

**Aceptación del humano:** <pendiente / aceptado el YYYYMMDD-HHMMSS>
