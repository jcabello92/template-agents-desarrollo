# Cambios del marco

Registro de los cambios de la plantilla, de la versión más reciente a la más antigua.
La versión vigente está en [marco/VERSION](marco/VERSION).

Cada versión sigue el formato `MAYOR.MENOR.PARCHE`:

- **MAYOR:** cambios que obligan a adaptar los ecosistemas existentes (por ejemplo, un estado que se elimina o una carpeta que cambia de nombre).
- **MENOR:** se agrega algo nuevo sin romper lo existente (una regla, un flujo, un perfil).
- **PARCHE:** correcciones y aclaraciones que no cambian el comportamiento.

El incremento de cada versión se determina a partir de los tipos de commit, según la
[regla 005](marco/002-reglas/005-commits.md).

Al actualizar un ecosistema, revisa las entradas posteriores a la versión que tenía.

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
