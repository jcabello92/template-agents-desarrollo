---
tipo: regla
id: 002
nombre: nombres-de-archivos
version: 1.8
---

# Regla 002: Nombres de archivos

## 1. Propósito

Que cualquier agente pueda crear, encontrar y enlazar archivos sin ambigüedad, en
cualquier sistema operativo, y que el nombre indique de qué tipo es cada documento.

## 2. Regla

- Todo nombre de archivo y carpeta debe tener la forma `<prefijo>-<sufijo>`.
- El prefijo depende del tipo de documento (ver la tabla de la sección 3).
- El sufijo debe estar en minúsculas, con palabras separadas por guiones, sin espacios, sin tildes y sin ñ.
- Los documentos deben tener extensión `.md`.
- En el encabezado del documento, el campo `id` debe coincidir con el prefijo y el campo `nombre` con el sufijo.
- Un archivo no debe renombrarse después de creado, porque se rompen los links que apuntan a él.

## 3. Detalle

### Prefijo y sufijo por tipo de documento

| Documento | Ubicación | Prefijo | Sufijo | Ejemplo |
|---|---|---|---|---|
| Plantilla | `marco/001-plantillas/` | `XXX` | tipo de documento | `XXX-bitacora.md` |
| Regla | `marco/002-reglas/` | correlativo `NNN` | tema | `002-nombres-de-archivos.md` |
| Flujo | `marco/003-flujos/` | correlativo `NNN` | nombre del flujo | `001-requerimiento-a-implementacion.md` |
| Perfil | `marco/004-perfiles/` | correlativo `NNN` | nombre del perfil | `001-analista.md` |
| Componente | `proyecto/001-arquitectura/<categoría>/` | correlativo `NNN` | nombre del componente | `001-api-pagos.md` |
| Decisión | `proyecto/002-decisiones/` | correlativo `NNN` | tema | `004-usar-postgresql.md` |
| Requerimiento | `proyecto/003-requerimientos/` | correlativo `NNN` | tema | `003-login-con-google.md` |
| Bitácora | `proyecto/004-bitacoras/` | timestamp `YYYYMMDD-HHMMSS` | tema | `20261204-153012-login-con-google.md` |
| Interfaz | `proyecto/005-interfaces/001-propias/` o `002-terceros/` | correlativo `NNN` | nombre de la interfaz | `001-api-pagos-v1.md` |
| Extensión | `proyecto/006-extensiones/<NNN>-<tipo>/` (por ejemplo `004-perfiles/` o `101-<tipo-nuevo>/`, ver la regla 004) | `EXT-NNN` | tema | `EXT-001-perfil-dba.md` |
| Carpeta | cualquiera | correlativo `NNN` | contenido | `003-requerimientos` |

### Correlativo `NNN`

- Tres dígitos, con ceros a la izquierda: `001`, `002`, … `999`.
- El siguiente correlativo es el mayor existente en esa carpeta más uno. No se reutilizan números de archivos eliminados.
- Excepción en `proyecto/006-extensiones/`: las carpetas `001` a `004` replican las del marco, y las carpetas de tipos nuevos se numeran desde `101` (la primera es `101`, y después el mayor existente desde `101` más uno), según la regla 004.

### Correlativo `EXT-NNN`

- Es único para todo `proyecto/006-extensiones/`, no para cada subcarpeta: el siguiente es el mayor `EXT-NNN` existente en cualquiera de sus subcarpetas, más uno. Así, cada extensión tiene un código que no se repite en el índice.
- Tres dígitos, con ceros a la izquierda, y no se reutilizan números de extensiones eliminadas.

### Timestamp `YYYYMMDD-HHMMSS`

- Se obtiene según la regla 003.

### Sufijo

- Corto y descriptivo: de dos a cinco palabras.
- Las tildes se reemplazan por la vocal sin tilde y la ñ por `n`.

### Rutas dentro de los documentos

- Las rutas escritas como texto en los documentos de `marco/` y `proyecto/` son relativas a `agents/`: `marco/002-reglas/`, `proyecto/004-bitacoras/`. Así se usan, por ejemplo, en la tabla de esta sección y en el campo `reemplaza` de una extensión.
- Una ruta que empieza con `agents/` se lee desde la raíz del ecosistema. Se usa para la carpeta `agents/` misma, para el submódulo `agents/marco`, para hablar de lo que se commitea en un repositorio (`agents/proyecto/`) y en los comandos, que se ejecutan desde la raíz.
- Los links son relativos al archivo que los contiene: `[Regla 003](003-fecha-y-hora.md)`, `[Índice](../../proyecto/001-arquitectura/000-indice.md)`.
- Excepción: en `AGENTS.md`, `README.md` y `GUIA.md` de la raíz del marco, y en los archivos de entrada de la raíz del ecosistema, las rutas escritas como texto son relativas a la raíz del ecosistema (`agents/marco/...`), porque es desde donde se abre la sesión y se ejecutan los comandos.
- En `CHANGELOG.md`, que registra los cambios del marco, los elementos del marco se nombran por su ruta dentro del marco (`005-proyecto-inicial/`).

## 4. Ejemplos

| Correcto | Incorrecto |
|---|---|
| `003-login-con-google.md` | `003 - Login con Google.md` |
| `004-migracion-de-sesion.md` | `004-migración-de-sesión.md` |
| `20261204-153012-login-con-google.md` | `20261204-153012-bitacora.md` (el sufijo no describe el tema) |
| `EXT-001-perfil-dba.md` | `001-perfil-dba.md` en extensiones (choca con la numeración del marco) |

## 5. Excepciones

- Los archivos de entrada mantienen su nombre convencional: `AGENTS.md`, `CLAUDE.md` y `GEMINI.md` en la raíz del ecosistema; `AGENTS.md`, `README.md`, `GUIA.md`, `CHANGELOG.md` y `VERSION` en la raíz del marco.
- Los archivos de configuración de git mantienen su nombre: `.gitignore`, `.gitmodules`, `.gitattributes` y `.gitkeep`.
- Los índices de carpeta se llaman `000-indice.md`. Su encabezado no lleva `id`, y su campo `nombre` indica qué indexan (por ejemplo, `arquitectura`), no el sufijo del archivo.

## 6. Referencias

- [Regla 001: Idioma](001-idioma.md)
- [Regla 003: Fecha y hora](003-fecha-y-hora.md)
- [Regla 004: Extensiones](004-extensiones.md)
