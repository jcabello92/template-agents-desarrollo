---
tipo: interfaz-tercero
id: <NNN>
nombre: <nombre-de-la-interfaz>
estado: <en-evaluacion | en-uso | deprecada | retirada>
proveedor: <nombre del proveedor>
---

# Interfaz de tercero <NNN>: <Nombre legible de la interfaz>

<!--
Plantilla de interfaz de tercero. Documenta algo externo al ecosistema de lo que uno o
más componentes dependen: una API de terceros, un servicio de otra organización, una
librería con contrato propio, archivos que se reciben, etc.

Lo que ofrece un componente del propio ecosistema NO va aquí, aunque otro componente lo
use: va en 001-propias/ con la plantilla XXX-interfaz-propia.md.

Estados:
- `en-evaluacion`: se está probando, aún no hay código productivo que dependa de ella.
- `en-uso`: algún componente depende de ella.
- `deprecada`: el ecosistema la está dejando de usar.
- `retirada`: ningún componente la usa. El documento se conserva como historia.

- Documenta solo lo que el ecosistema usa, no la interfaz completa del proveedor: para
  eso se enlaza la documentación oficial.
- Nunca escribas credenciales, tokens ni claves: solo dónde se configuran (por ejemplo,
  el nombre de la variable de entorno).
- Reemplaza todo lo que esté entre < >.
- Borra estos comentarios de guía al terminar.
- Si una sección no aplica, escribe "No aplica" en vez de borrarla.
-->

## 1. Descripción

<!-- Qué se usa de esta interfaz y para qué la necesita el ecosistema. -->

## 2. Proveedor

- **Nombre:** <proveedor>
- **Documentación oficial:** <URL>
- **Contacto o soporte:** <canal, si aplica>

## 3. Tipo

<!-- API REST, GraphQL, gRPC, eventos o mensajes, webhook, SDK, archivo, etc. -->

## 4. Acceso

- **Ubicación:** <URL base, tema o cola, paquete…>
- **Autenticación:** <mecanismo>
- **Configuración de credenciales:** <dónde se configuran, por ejemplo la variable de entorno `NOMBRE_VARIABLE`. Sin valores reales>
- **Entornos:** <sandbox o pruebas, producción, y cómo se elige cada uno>

## 5. Operaciones utilizadas

<!-- Solo las que usa el ecosistema: qué componente las usa y dónde, en su código. -->

| Operación | Para qué se usa | Componente | Dónde se usa en el código |
|---|---|---|---|
| <operación> | <propósito> | <[Componente](../../001-arquitectura/NNN-categoria/NNN-componente.md)> | <ruta del archivo o módulo> |

## 6. Restricciones del proveedor

<!-- Límites de uso, cuotas, costos, tiempos de respuesta, disponibilidad comprometida. -->

## 7. Manejo de fallas

<!-- Qué hace cada componente si la interfaz falla o no responde: reintentos, alternativa, degradación, aviso. -->

## 8. Decisiones relacionadas

<!-- Por ejemplo, la decisión de elegir este proveedor. -->

- <[Decisión NNN: Nombre](../../002-decisiones/NNN-nombre.md)>

## 9. Historial de cambios

<!--
Una entrada por cada cambio relevante: de estado, de versión del proveedor o de uso.
Hora en UTC, según la regla 003.
-->

| Fecha (UTC) | Cambio | Bitácora |
|---|---|---|
| <YYYYMMDD-HHMMSS> | <qué cambió> | <[link](../../004-bitacoras/YYYYMMDD-HHMMSS-tema.md)> |
