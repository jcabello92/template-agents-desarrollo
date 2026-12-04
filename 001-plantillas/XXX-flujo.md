---
tipo: flujo
id: <NNN>
nombre: <nombre-del-flujo>
version: <1.0>
---

# Flujo: <Nombre legible del flujo>

<!--
Plantilla de flujo. Un flujo describe un proceso paso a paso que los agentes siguen.
- Reemplaza todo lo que esté entre < >.
- Borra estos comentarios de guía al terminar.
- Si una sección no aplica, escribe "No aplica" en vez de borrarla.
-->

## 1. Propósito

<!-- Qué resuelve este flujo, en dos o tres líneas. -->

## 2. Cuándo aplica

<!-- El disparador: qué situación hace que se inicie este flujo. -->

- **Se inicia cuando:** <situación>
- **No aplica cuando:** <situación en la que corresponde otro flujo, o ninguno>

## 3. Participantes

<!-- Quién interviene. Los perfiles se definen en marco/004-perfiles/. -->

| Participante | Perfil | Responsabilidad en este flujo |
|---|---|---|
| Humano | — | <qué decide o aprueba> |
| Agente | <perfil> | <qué hace> |

## 4. Artefactos

<!-- Los documentos que el flujo crea o modifica, y la plantilla que usa cada uno. -->

| Artefacto | Ubicación | Plantilla | Lo crea / lo modifica |
|---|---|---|---|
| <artefacto> | <carpeta> | <XXX-plantilla.md> | <crea / modifica> |

## 5. Estados

<!--
Los estados posibles de cada artefacto en este flujo. El estado se registra en el
encabezado (campo `estado:`) de cada artefacto. Esta tabla es la fuente de verdad
de los estados válidos.
-->

### <Artefacto>

| Estado | Significado | Siguiente estado posible |
|---|---|---|
| `<estado>` | <qué significa> | `<estado>` |

## 6. Resumen de etapas

| # | Etapa | Perfil | Estado resultante | Punto de control humano |
|---|---|---|---|---|
| 1 | <etapa> | <perfil> | `<estado>` | <sí / no> |

## 7. Detalle de etapas

<!-- Repite este bloque por cada etapa. -->

### Etapa <N>: <Nombre>

- **Objetivo:** <qué se logra en esta etapa>
- **Perfil:** <perfil que la ejecuta>
- **Entrada:** <qué debe existir, y en qué estado, para comenzar>
- **Pasos:**
  1. <paso>
- **Documenta:** <qué se escribe y dónde, durante esta etapa>
- **Salida:** <qué queda hecho y en qué estado>
- **Punto de control humano:** <qué debe aprobar el humano antes de avanzar, o "Ninguno">

## 8. Interrupción y retoma

<!--
Qué hacer si la sesión se corta (fin de cuota, error, cambio de agente) y cómo la
siguiente sesión o el siguiente agente identifica dónde quedó y continúa.
-->

## 9. Excepciones

<!-- Situaciones fuera del camino normal: bloqueos, cancelaciones, retrocesos de etapa. -->

| Situación | Qué hacer | Estado resultante |
|---|---|---|
| <situación> | <acción> | `<estado>` |

## 10. Referencias

<!-- Reglas, perfiles, plantillas u otros flujos relacionados, como links relativos. -->

- <[Nombre](ruta-relativa)>
