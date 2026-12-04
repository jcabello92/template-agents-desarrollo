---
tipo: decision
id: <NNN>
nombre: <nombre-de-la-decision>
estado: <propuesta | aceptada>
reemplaza: <ruta de la decisión que reemplaza, o "ninguna">
reemplazada-por: ninguna
---

# Decisión <NNN>: <Nombre legible de la decisión>

<!--
Plantilla de decisión. Registra una decisión relevante del ecosistema, en el momento en
que se toma, junto con su contexto y las alternativas descartadas.

Cuándo una decisión es relevante (basta con una):
- Había más de una alternativa razonable.
- Revertirla más adelante sería costoso.
- Afecta a otros componentes del ecosistema, a sus interfaces o a futuros requerimientos.
- Alguien podría preguntar después "¿por qué se hizo así?".

Estados:
- `propuesta`: el agente la plantea y espera la aprobación del humano.
- `aceptada`: vigente.
- `reemplazada`: una decisión posterior la reemplaza (ver `reemplazada-por`).
- `obsoleta`: dejó de aplicar sin que otra la reemplace (por ejemplo, se eliminó lo que afectaba).
- `rechazada`: el humano no aprobó la propuesta. Se conserva como historia, con el motivo
  en el historial. No reemplaza a ninguna decisión: la indicada en `reemplaza` sigue
  `aceptada`.

Cuándo la decisión requiere aprobación del humano (queda `propuesta`), si se cumple una:
- Condiciona decisiones o trabajos futuros (el campo "Condiciona" de la sección 4 no está vacío).
- Crea o modifica una interfaz (propia o de tercero).
- Reemplaza una decisión aceptada.
En cualquier otro caso, el agente la registra directamente como `aceptada`.
Si la decisión ya estaba descrita en un plan que el humano aprobó, se registra como
`aceptada`: la aprobación del plan la incluye.

Una decisión aceptada no se edita. Si cambia, se crea una decisión nueva con `reemplaza`,
y en la anterior solo se actualizan `estado`, `reemplazada-por` y el historial.

- Reemplaza todo lo que esté entre < >.
- Borra estos comentarios de guía al terminar.
- Si una sección no aplica, escribe "No aplica" en vez de borrarla.
-->

## 1. Contexto

<!-- La situación que obligó a decidir: el problema, las restricciones y lo que estaba en juego. -->

## 2. Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| <opción> | <ventajas> | <desventajas> |

## 3. Decisión

<!-- La opción elegida y por qué, en pocas líneas. -->

## 4. Consecuencias

- **Positivas:** <qué se gana>
- **Negativas:** <qué se sacrifica o qué costo se asume>
- **Condiciona:** <qué decisiones o trabajos futuros quedan limitados por esta, o "Nada">

## 5. Origen

<!-- Link relativo a la bitácora o al requerimiento donde se tomó la decisión. -->

- <[Bitácora YYYYMMDD-HHMMSS-tema](../004-bitacoras/YYYYMMDD-HHMMSS-tema.md)>

## 6. Afecta a

<!-- Links a componentes, interfaces u otras decisiones afectadas. -->

- <[Nombre](ruta-relativa)>

## 7. Historial

<!-- Una entrada por cada cambio de estado. Hora en UTC, según la regla 003. -->

| Fecha (UTC) | Estado | Nota |
|---|---|---|
| <YYYYMMDD-HHMMSS> | `<estado>` | <motivo del cambio> |
