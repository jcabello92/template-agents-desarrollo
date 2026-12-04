---
tipo: interfaz-propia
id: <NNN>
nombre: <nombre-de-la-interfaz>
estado: <borrador | vigente | deprecada | retirada>
alcance: <interna | publica>
version: <versión del contrato, por ejemplo 1.0>
---

# Interfaz propia <NNN>: <Nombre legible de la interfaz>

<!--
Plantilla de interfaz propia. Documenta algo que ofrece un componente del ecosistema:
una API, eventos, una CLI, una librería, archivos que genera, etc.

Una interfaz propia se documenta una sola vez, aunque la usen varios componentes. Los
componentes que la usan se listan como consumidores; no se crea otro documento por cada uno.

Alcance:
- `interna`: solo la usan componentes del ecosistema.
- `publica`: también la usan sistemas o clientes fuera del ecosistema.

Estados:
- `borrador`: en diseño, aún no la usa nadie.
- `vigente`: en uso; los cambios deben respetar la sección 8.
- `deprecada`: sigue funcionando, pero no debe usarse en desarrollos nuevos.
- `retirada`: ya no existe. El documento se conserva como historia.

- Si existe un contrato formal en el código (OpenAPI, JSON Schema, .proto, tipos
  exportados…), ese contrato es la fuente de verdad: este documento lo resume y lo
  enlaza, sin copiarlo completo.
- Nunca escribas credenciales, tokens ni claves en este documento.
- Reemplaza todo lo que esté entre < >.
- Borra estos comentarios de guía al terminar.
- Si una sección no aplica, escribe "No aplica" en vez de borrarla.
-->

## 1. Descripción

<!-- Qué ofrece esta interfaz y para qué sirve, en dos o tres líneas. -->

- **Ofrecida por:** <[Componente](../../001-arquitectura/NNN-categoria/NNN-componente.md)>

## 2. Tipo

<!-- API REST, GraphQL, gRPC, eventos o mensajes, webhook, CLI, librería, archivo, etc. -->

## 3. Consumidores

<!--
Quién la usa, en la medida en que se sepa. Sirve para medir el impacto de un cambio.
Los consumidores internos se enlazan a su componente de arquitectura.
-->

| Consumidor | Interno / externo | Qué operaciones usa |
|---|---|---|
| <[Componente](../../001-arquitectura/NNN-categoria/NNN-componente.md), o nombre del sistema o cliente externo> | <interno / externo> | <operaciones> |

## 4. Acceso

- **Ubicación:** <URL base, tema o cola, nombre del paquete, comando…>
- **Autenticación:** <mecanismo, por ejemplo token en cabecera. Sin valores reales>
- **Entornos:** <desarrollo, pruebas, producción, y su ubicación si cambia>

## 5. Operaciones

| Operación | Descripción | Entrada | Salida |
|---|---|---|---|
| <operación> | <qué hace> | <parámetros o mensaje> | <respuesta o efecto> |

### <Operación>

<!-- Repite este bloque solo para las operaciones que necesiten más detalle que la tabla. -->

- **Entrada:** <campos, tipos, obligatoriedad>
- **Salida:** <campos y tipos>
- **Errores:** <códigos o casos de error y su significado>

## 6. Modelos de datos

<!-- Las estructuras que aparecen en entradas y salidas, si no están en el contrato formal. -->

## 7. Contrato formal

<!-- Link relativo al archivo de contrato en el código, si existe. -->

- <[Contrato](ruta-relativa)>

## 8. Compatibilidad

<!--
Qué se considera un cambio que rompe la compatibilidad y cómo se maneja:
versionado, plazo de deprecación, aviso a consumidores.
-->

## 9. Restricciones

<!-- Límites de uso, tamaños máximos, tiempos de respuesta comprometidos, etc. -->

## 10. Decisiones relacionadas

- <[Decisión NNN: Nombre](../../002-decisiones/NNN-nombre.md)>

## 11. Historial de cambios

<!-- Una entrada por cada cambio del contrato. Hora en UTC, según la regla 003. -->

| Fecha (UTC) | Versión | Cambio | Rompe compatibilidad | Bitácora |
|---|---|---|---|---|
| <YYYYMMDD-HHMMSS> | <versión> | <qué cambió> | <sí / no> | <[link](../../004-bitacoras/YYYYMMDD-HHMMSS-tema.md)> |
