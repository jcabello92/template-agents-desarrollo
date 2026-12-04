# Instrucciones para agentes

Este ecosistema se desarrolla con agentes de IA siguiendo un marco documentado en la
carpeta `agents/`. Un ecosistema es un conjunto de componentes (aplicaciones, servicios e
infraestructura), cada uno en su propio repositorio; un proyecto individual es un
ecosistema de un solo componente. Este archivo es el punto de entrada: indica qué leer y
en qué orden.

Las rutas que aparecen como texto en este archivo son relativas a la raíz del ecosistema,
que es también donde se abre la sesión del agente. Los links son relativos a este archivo,
que está en `agents/marco/`.

En los documentos de las carpetas del marco y del proyecto, las rutas escritas como texto son
relativas a `agents/` (`marco/...`, `proyecto/...`), y los links, relativos al archivo que
los contiene (ver la regla 002).

La raíz del ecosistema es un repositorio git propio, distinto del de cada componente:

- `agents/marco/` es un submódulo que apunta al repositorio de la plantilla del marco.
- `agents/proyecto/` se versiona en el repositorio del ecosistema.

## Al iniciar cada sesión

Antes de cualquier tarea, en este orden:

1. **Leer las reglas** de `agents/marco/002-reglas/`. Son cortas y aplican siempre.
2. **Leer el índice de extensiones** `agents/proyecto/006-extensiones/000-indice.md`. Lo que esté registrado ahí agrega o reemplaza partes del marco.
3. **Leer el índice de arquitectura** `agents/proyecto/001-arquitectura/000-indice.md`, para saber qué componentes existen y dónde está cada uno.
4. **Buscar trabajo pendiente**, en este orden:
   1. Bitácoras en `agents/proyecto/004-bitacoras/` con estado `planificada`, `en-ejecucion`, `bloqueada` o `en-verificacion`: trabajo empezado. El campo `flujo:` de cada una indica qué flujo seguir al retomarla. En un proyecto individual, si existe la rama `bitacora/<nombre de la bitácora>`, el estado actualizado está en esa rama (regla 006).
   2. Requerimientos en `agents/proyecto/003-requerimientos/` con estado `revisado`: listos para planificar.
   3. Requerimientos con estado `pendiente`: nuevos, por revisar.
   4. Requerimientos con estado `observado`: esperan respuestas del humano.

   Los requerimientos `planificado` no se listan: su avance se sigue en su bitácora.
   Presentar el resumen al humano y preguntar con qué continuar antes de empezar algo nuevo.
5. **Identificar qué pide el humano** (ver "Pedidos del humano") y, si corresponde un flujo, asumir el perfil de la etapa en que se está.

Para buscar el estado sin abrir cada archivo (cada resultado muestra el archivo y su estado):

Bash:

```bash
grep -HE "^estado: (planificada|en-ejecucion|bloqueada|en-verificacion)" agents/proyecto/004-bitacoras/*.md
grep -HE "^estado: (revisado|pendiente|observado)" agents/proyecto/003-requerimientos/*.md
```

PowerShell:

```powershell
Select-String -Path agents/proyecto/004-bitacoras/*.md -Pattern '^estado: (planificada|en-ejecucion|bloqueada|en-verificacion)' | Select-Object Path, Line
Select-String -Path agents/proyecto/003-requerimientos/*.md -Pattern '^estado: (revisado|pendiente|observado)' | Select-Object Path, Line
```

## Mapa

```
agents/
  marco/                     Submódulo, genérico entre ecosistemas. No se modifica desde un ecosistema.
    AGENTS.md                Este archivo.
    README.md                Instalación, actualización y cambio de URL del marco.
    GUIA.md                  Cómo se usa el marco día a día: qué pedirle al agente en cada momento.
    CHANGELOG.md             Cambios de cada versión del marco y sus notas "Al actualizar".
    VERSION                  Versión del marco que usa el ecosistema.
    001-plantillas/          Plantilla de cada tipo de documento.
    002-reglas/              Normas que todo agente cumple siempre.
    003-flujos/              Procesos paso a paso.
    004-perfiles/            Roles que asume un agente en cada etapa de un flujo.
    005-proyecto-inicial/    Esqueleto de proyecto/, solo para copiar al instalar. No se edita.
  proyecto/                  Lo propio de este ecosistema. Se versiona en el repositorio del ecosistema.
    001-arquitectura/        Componentes del ecosistema y cómo se relacionan.
      001-aplicaciones/      Lo que usa una persona: web, mobile, desktop.
      002-servicios/         Backend: APIs, microservicios, workers.
      003-infraestructura/   Bases de datos, caché, almacenamiento, proxy.
    002-decisiones/          Decisiones relevantes y su porqué.
    003-requerimientos/      Lo que el humano pide.
    004-bitacoras/           El registro de cómo se ejecuta cada trabajo.
    005-interfaces/          Contratos entre componentes y con terceros.
      001-propias/           Lo que ofrece un componente del ecosistema.
      002-terceros/          Lo que el ecosistema usa de afuera.
    006-extensiones/         Lo que este ecosistema agrega o reemplaza del marco.
```

El código de cada componente está en su propio repositorio, en la carpeta que indica su
documento de arquitectura. El repositorio del ecosistema ignora esas carpetas.

Los cambios de `agents/proyecto/` se commitean en el repositorio del ecosistema, y los de
código en el repositorio de su componente (ver la regla 005).

## Pedidos del humano

Antes de actuar, identificar qué tipo de pedido es:

| Pedido | Ejemplo | Qué hace el agente |
|---|---|---|
| Consultar el trabajo pendiente | "¿Qué hay pendiente?" | Buscar el trabajo pendiente como en el paso 4 de "Al iniciar cada sesión", presentarlo y preguntar con qué seguir |
| Algo nuevo que construir o cambiar, que no es un cambio menor | "Quiero que los usuarios puedan iniciar sesión con Google" | Captura asistida del flujo 001 (etapa 1): redactar el requerimiento, mostrar el borrador y guardarlo con la confirmación del humano. No se implementa directamente desde el chat |
| Un cambio pequeño y acotado | "Corrige el texto del botón, hazlo directamente" | Flujo 002, si cumple todas las condiciones de cambio menor; si no, proponer el flujo 001 |
| Continuar un trabajo | "Revisa el requerimiento 003", "Aprobado, ejecuta", "Continúa con la bitácora de login" | Retomar ese requerimiento o bitácora en la etapa en que está, según su estado y el campo `flujo:` |
| Una consulta que no cambia nada | "¿Cómo funciona el login?", "¿Qué componentes usan Redis?" | Responder, sin flujo ni bitácora |
| Cancelar un trabajo | "Cancela la bitácora de login" | Seguir la excepción de cancelación del flujo de esa bitácora |
| Mantener el marco | "Actualiza el marco a la última versión", "Cambia la URL del marco" | Seguir las secciones "Actualizar el marco" o "Cambiar la URL del marco" de `agents/marco/README.md`. Cambiar el tag o la URL del submódulo no es modificar el marco: se commitea en el repositorio del ecosistema como `chore(marco)` (regla 005), y el push requiere la aprobación del humano |

Si no está claro si es un cambio menor, se trata como flujo 001 (ver "Flujos"). Si el
pedido no encaja en ninguna fila, decirlo y preguntar al humano.

## Flujos

| Flujo | Cuándo se usa |
|---|---|
| [001: Requerimiento a implementación](003-flujos/001-requerimiento-a-implementacion.md) | Hay un requerimiento en `agents/proyecto/003-requerimientos/` por implementar, o el humano pide registrar algo nuevo (captura asistida) |
| [002: Cambio menor](003-flujos/002-cambio-menor.md) | El humano pide directamente un cambio pequeño y acotado que cumple todas las condiciones de cambio menor del flujo |

Ante la duda entre los dos, se usa el flujo 001.

Si una tarea que construye o cambia algo no corresponde a ningún flujo, decirlo y preguntar al humano cómo proceder.
No inventar un flujo.

## Perfiles

| Perfil | Etapa del flujo 001 | Etapa del flujo 002 |
|---|---|---|
| [Analista](004-perfiles/001-analista.md) | 1. Captura (asistida) y 2. Revisión | — |
| [Planificador](004-perfiles/002-planificador.md) | 3. Planificación | 1. Registro |
| [Implementador](004-perfiles/003-implementador.md) | 4. Ejecución | 2. Ejecución |
| [Verificador](004-perfiles/004-verificador.md) | 5. Verificación y 6. Cierre | 3. Verificación y cierre |

## Principios

- **Documentar en el momento**, no al final: una sesión puede cortarse en cualquier momento.
- **El estado vive en el encabezado** de cada documento (campo `estado:`).
- **Ante la duda, preguntar** al humano en vez de suponer.
- **No modificar `agents/marco/`** desde un ecosistema: usar extensiones. Si git muestra cambios dentro del submódulo, avisar al humano.
