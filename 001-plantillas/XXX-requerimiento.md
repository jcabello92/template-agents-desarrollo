---
tipo: requerimiento
id: <NNN>
nombre: <nombre-del-requerimiento>
estado: pendiente
---

# Requerimiento <NNN>: <Nombre legible del requerimiento>

<!--
Plantilla de requerimiento. Lo escribe el humano (secciones 1 a 6), o el agente a partir
de lo que el humano dicta en el chat, con su confirmación (captura asistida, flujo 001).
El agente completa las secciones 7 a 9 durante el flujo.
- Nombre del archivo: <NNN>-<nombre-del-requerimiento>.md (correlativo de 3 dígitos).
- Estados válidos: ver marco/003-flujos/001-requerimiento-a-implementacion.md, sección 5.
- Reemplaza todo lo que esté entre < >.
- Borra estos comentarios de guía al terminar.
- Si una sección no aplica, escribe "No aplica" en vez de borrarla.
-->

## 1. Descripción

<!-- Qué se necesita, en lenguaje simple. -->

## 2. Motivo

<!-- Por qué se necesita: el problema que resuelve o el beneficio que entrega. -->

## 3. Alcance

- **Incluye:**
  - <qué sí forma parte de este requerimiento>
- **No incluye:**
  - <qué queda explícitamente fuera>

## 4. Resultado esperado

<!--
Cómo sabrá el humano que el requerimiento está cumplido. El agente usa esta sección
para escribir los criterios de aceptación de la bitácora.
-->

- <resultado observable>

## 5. Restricciones

<!-- Condiciones que la solución debe respetar: técnicas, de plazo, de compatibilidad, etc. -->

## 6. Referencias

<!-- Links relativos a decisiones, interfaces, componentes u otros requerimientos relacionados. -->

- <[Nombre](ruta-relativa)>

## 7. Componentes afectados

<!--
Lo completa el agente en la etapa de revisión: los componentes del ecosistema que el
requerimiento afecta, con link a su documento de arquitectura. Si requiere un componente
que aún no existe, se indica como "nuevo".
-->

| Componente | Cómo lo afecta |
|---|---|
| <[Componente](../001-arquitectura/NNN-categoria/NNN-componente.md)> | <qué cambia en él> |

## 8. Observaciones

<!--
Lo completa el agente en la etapa de revisión si encuentra dudas, y el humano responde
en la misma tabla. Con todas las respuestas, el humano devuelve el estado a `pendiente`.
-->

| # | Observación | Respuesta |
|---|---|---|
| 1 | <pregunta o ambigüedad> | <respuesta del humano> |

## 9. Bitácoras

<!-- Lo completa el agente: link a cada bitácora generada a partir de este requerimiento. -->

- <[YYYYMMDD-HHMMSS-tema](../004-bitacoras/YYYYMMDD-HHMMSS-tema.md)>
