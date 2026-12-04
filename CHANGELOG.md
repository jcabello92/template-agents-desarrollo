# Cambios del marco

Registro de los cambios de la plantilla, de la versión más reciente a la más antigua.
La versión vigente está en [VERSION](VERSION).

Cada versión sigue el formato `MAYOR.MENOR.PARCHE`:

- **MAYOR:** cambios que obligan a adaptar los ecosistemas existentes (por ejemplo, un estado que se elimina o una carpeta que cambia de nombre).
- **MENOR:** se agrega algo nuevo sin romper lo existente (una regla, un flujo, un perfil).
- **PARCHE:** correcciones y aclaraciones que no cambian el comportamiento.

El incremento de cada versión se determina a partir de los tipos de commit, según la
[regla 005](002-reglas/005-commits.md).

Al actualizar un ecosistema, revisa las entradas posteriores a la versión que tenía.

Los cambios que todavía no forman parte de una versión publicada se registran en la
sección "Sin publicar". Al publicar, esa sección pasa a llevar el número de la versión.

## Sin publicar

- Flujo 002: cambio menor. Es un camino liviano para cambios pequeños y acotados que el humano pide directamente, sin requerimiento ni revisión. Define seis condiciones que deben cumplirse todas; si alguna falla, corresponde el flujo 001.
- Plantilla de bitácora: nuevo campo `flujo:` en el encabezado (`001` o `002`), que indica cómo retomarla. "Origen" admite el pedido del humano transcrito, y la aprobación del plan admite `aprobado en el pedido` (solo flujo 002).
- Flujo 001 (1.1): remite al flujo 002 para los cambios menores, y la bitácora se crea con `flujo: 001`.
- Perfiles planificador, implementador y verificador (1.1): participan en el flujo 002.
- Regla 005 (1.3): el commit por paso del plan aplica también al flujo 002, y al publicar, la sección "Sin publicar" del CHANGELOG pasa a la versión nueva.
- `AGENTS.md` y README: incluyen el flujo 002. Ante la duda entre los dos flujos, se usa el 001.

Al actualizar, agrega `flujo: 001` al encabezado de las bitácoras existentes que no estén
`finalizada` ni `cancelada`. Las que no tienen el campo se consideran del flujo 001.

## 1.0.0

**Cambio MAYOR:** el marco se instala como submódulo y la documentación del ecosistema se
versiona en el repositorio del ecosistema.

- La raíz del ecosistema es un repositorio git propio. Lo que antes era la carpeta `marco/` de la plantilla ahora es la raíz de este repositorio, y se incorpora al ecosistema como submódulo en `agents/marco/`.
- `proyecto/` deja de estar en la plantilla. Su esqueleto está en `005-proyecto-inicial/` y se copia una sola vez a `agents/proyecto/`, que se versiona en el repositorio del ecosistema. Así, actualizar el marco ya no genera conflictos con los índices del ecosistema.
- `AGENTS.md`, `README.md`, `CHANGELOG.md` y `VERSION` pasan a `agents/marco/`. Los archivos de entrada de la raíz apuntan ahora a `agents/marco/AGENTS.md`.
- Se eliminan `CLAUDE.md` y `GEMINI.md` de la plantilla: los de la raíz del ecosistema bastan.
- Los links de `AGENTS.md` pasan a ser relativos a su ubicación en `agents/marco/`.
- Regla 002 (1.1): se listan los archivos de entrada del marco y del ecosistema, y los archivos de configuración de git.
- Regla 004 (1.1): el marco es un submódulo; un cambio local en él se informa al humano.
- Regla 005 (1.2): qué se commitea en cada repositorio (ecosistema, componente o plantilla), y cómo publicar una versión con un tag anotado `vX.Y.Z`.
- Cada versión publicada tiene un tag. El ecosistema fija el submódulo en un tag, tanto al instalar como al actualizar, en vez de seguir la rama principal.
- Plantilla de componente: la carpeta del componente se excluye en el `.gitignore` del ecosistema.
- Índice de arquitectura inicial: el ejemplo de organización de carpetas incluye `agents/`.

### Cómo migrar desde 0.1.0

Desde la raíz del ecosistema:

1. Si la raíz todavía no es un repositorio git, ejecuta `git init`.
2. Verifica con `git -C agents status` que el marco no tenga cambios locales: si los tiene, pásalos antes a extensiones.
3. Saca la documentación del ecosistema del clon anterior: mueve `agents/proyecto/` a una carpeta temporal fuera de `agents/`, por ejemplo `proyecto-temporal/`.
4. Borra la carpeta `agents/` (el clon anterior de la plantilla).
5. Agrega el marco como submódulo y fíjalo en esta versión: `git submodule add <url-de-la-plantilla> agents/marco` y luego `git -C agents/marco checkout v1.0.0`.
6. Mueve la carpeta temporal a `agents/proyecto/`.
7. En `AGENTS.md`, `CLAUDE.md` y `GEMINI.md` de la raíz, reemplaza `agents/AGENTS.md` por `agents/marco/AGENTS.md` y agrega la línea ``Si agents/marco/ está vacía, ejecuta primero `git submodule update --init`.``
8. Agrega al `.gitignore` de la raíz las carpetas de los componentes.
9. En `agents/proyecto/001-arquitectura/000-indice.md`, si la sección "Organización de carpetas" está completa, agrega la carpeta `agents/`.
10. Haz commit en el repositorio del ecosistema.

El historial que `agents/proyecto/` haya tenido en el clon anterior no se traslada. Si
hace falta conservarlo, guarda una copia de ese clon antes del paso 4.

## 0.1.0

Primera versión de la plantilla.

- Pensada para un ecosistema de varios componentes, cada uno con su repositorio; un proyecto individual es un ecosistema de un componente.
- Plantillas: bitácora, componente, decisión, extensión, flujo, interfaz propia, interfaz de tercero, perfil, regla y requerimiento.
- Reglas: 001 idioma, 002 nombres de archivos, 003 fecha y hora, 004 extensiones, 005 commits.
- Flujo 001: requerimiento a implementación.
- Perfiles: 001 analista, 002 planificador, 003 implementador, 004 verificador.
- Arquitectura por categorías: aplicaciones, servicios e infraestructura.
- Interfaces clasificadas en propias y de terceros.
- Punto de entrada para agentes (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`) e instalación con `git clone`.
