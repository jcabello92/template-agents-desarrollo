---
tipo: componente
id: <NNN>
nombre: <nombre-del-componente>
categoria: <aplicacion | servicio | infraestructura>
clase: <ver la lista de clases según la categoría>
estado: <planificado | activo | deprecado | retirado>
---

# Componente <NNN>: <Nombre legible del componente>

<!--
Plantilla de componente de arquitectura. Un componente es una pieza del ecosistema que
se construye, se ejecuta o se despliega por separado: una app, un servicio, una base de
datos, una caché, un proxy, etc.

Ubicación según la categoría:
- `aplicacion` → proyecto/001-arquitectura/001-aplicaciones/
  Lo que usa una persona directamente. Clases: web, mobile, desktop, autocontenida.
- `servicio` → proyecto/001-arquitectura/002-servicios/
  Backend que otros componentes usan. Clases: api, microservicio, worker, cron.
- `infraestructura` → proyecto/001-arquitectura/003-infraestructura/
  Piezas de soporte, normalmente de terceros, que el ecosistema configura y ejecuta.
  Clases: base-de-datos, cache, almacenamiento, proxy, mensajeria.

Si una clase no está en la lista, usa el nombre más claro posible y regístralo en el
índice de arquitectura.

Estados:
- `planificado`: definido, aún no existe.
- `activo`: existe y está en uso.
- `deprecado`: sigue funcionando, pero se está reemplazando o dejando de usar.
- `retirado`: ya no existe. El documento se conserva como historia.

- Registra cada componente en proyecto/001-arquitectura/000-indice.md.
- Nunca escribas credenciales, tokens ni claves: solo nombres de variables.
- Reemplaza todo lo que esté entre < >.
- Borra estos comentarios de guía al terminar.
- Si una sección no aplica, escribe "No aplica" en vez de borrarla.
-->

## 1. Responsabilidad

<!-- Qué hace este componente dentro del ecosistema y qué NO hace, en pocas líneas. -->

## 2. Tecnología

- **Base:** <lenguaje, framework o motor, por ejemplo Go 1.23, React 19, PostgreSQL 17>
- **Dependencias principales:** <librerías o herramientas relevantes>

## 3. Ubicación

- **Repositorio:** <URL del repositorio>
- **Carpeta en el ecosistema:** <ruta desde la raíz del ecosistema, por ejemplo service/pagos; debe estar excluida en el .gitignore del repositorio del ecosistema, salvo en un proyecto individual, donde el componente es el propio repositorio>
- **Rama principal:** <main> (de aquí parten las ramas de cada bitácora, según la regla 006)

## 4. Ejecución

<!-- Cómo se ejecuta. Si no corre en contenedor, describe el equivalente. -->

- **Imagen o Dockerfile:** <imagen o ruta del Dockerfile>
- **Puertos:** <puerto interno → puerto expuesto, y para qué>
- **Volúmenes:** <qué datos persisten y dónde>
- **Red:** <red de Docker u otra a la que se conecta>
- **Requiere para arrancar:** <componentes que deben estar arriba antes, con link>
- **Levantar en local:** <comando>

## 5. Relaciones

<!-- Con otros componentes del ecosistema. Cada fila enlaza al componente. -->

### Depende de

| Componente | Para qué | A través de |
|---|---|---|
| <[Componente](../NNN-categoria/NNN-componente.md)> | <propósito> | <interfaz, conexión directa, archivo…> |

### Usado por

| Componente | Para qué |
|---|---|
| <[Componente](../NNN-categoria/NNN-componente.md)> | <propósito> |

## 6. Interfaces

- **Ofrece:** <[Interfaz propia](../../005-interfaces/001-propias/NNN-nombre.md)>
- **Usa de otros componentes:** <[Interfaz propia](../../005-interfaces/001-propias/NNN-nombre.md)>
- **Usa de terceros:** <[Interfaz de tercero](../../005-interfaces/002-terceros/NNN-nombre.md)>

## 7. Configuración

<!-- Variables de entorno u otros parámetros. Solo nombres, nunca valores secretos. -->

| Variable | Para qué | Obligatoria |
|---|---|---|
| <NOMBRE_VARIABLE> | <propósito> | <sí / no> |

## 8. Entornos

<!-- Diferencias entre desarrollo, pruebas y producción, si las hay. -->

## 9. Detalle según categoría

<!--
Completa lo que corresponda según la categoría y la clase.

aplicacion:
- Plataforma y forma de distribución (navegador, tienda de apps, instalador).
- Pantallas o secciones principales.
- Autenticación y manejo de sesión.
- Si es autocontenida: dónde guarda sus datos.

servicio:
- Procesos en segundo plano y tareas programadas.
- Qué datos le pertenecen (es el único que los escribe).
- Cómo escala (réplicas, colas).

infraestructura / base-de-datos:
- Bases o esquemas, y qué componente es dueño de cada uno.
- Migraciones: dónde están y cómo se ejecutan.
- Respaldos: frecuencia, ubicación y cómo restaurar.

infraestructura / cache:
- Qué se guarda, formato de las claves y tiempo de expiración.
- Cómo se invalida.
- Si persiste a disco o se puede perder sin consecuencias.

infraestructura / almacenamiento:
- Buckets o carpetas, y qué se guarda en cada uno.
- Acceso público o privado, y cómo se entregan los archivos.
- Retención y respaldos.

infraestructura / proxy:
- Dominios y rutas, y a qué componente apunta cada uno.
- Certificados TLS: cómo se obtienen y renuevan.
-->

## 10. Decisiones relacionadas

- <[Decisión NNN: Nombre](../../002-decisiones/NNN-nombre.md)>

## 11. Historial de cambios

<!-- Una entrada por cada cambio relevante. Hora en UTC, según la regla 003. -->

| Fecha (UTC) | Cambio | Bitácora |
|---|---|---|
| <YYYYMMDD-HHMMSS> | <qué cambió> | <[link](../../004-bitacoras/YYYYMMDD-HHMMSS-tema.md)> |
