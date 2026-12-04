---
tipo: regla
id: 005
nombre: commits
version: 1.10
---

# Regla 005: Commits

## 1. Propósito

Que el historial de cada repositorio se pueda leer y recorrer sin abrir los cambios: qué
se hizo, dónde, por qué y a qué trabajo corresponde. Un formato común permite además
saber, a partir de los commits, qué tipo de versión corresponde publicar.

## 2. Regla

- Todo mensaje de commit debe seguir el formato de Conventional Commits: `tipo(alcance): descripción`.
- El título no debe superar los 72 caracteres, va en imperativo y sin punto final.
- Si el commit necesita explicación, el cuerpo va separado del título por una línea en blanco y explica por qué se hizo el cambio.
- Cada commit debe contener un solo cambio lógico. En los flujos 001 y 002, lo habitual es un commit por paso del plan, en la rama de la bitácora (regla 006).
- Si el commit corresponde a una bitácora, debe llevar al final la línea `Bitácora: <YYYYMMDD-HHMMSS-tema>`: el nombre del archivo de la bitácora sin `.md`, que es también el nombre de su rama (regla 006).
- El idioma de la descripción sigue la regla 001: la convención del repositorio, o la que indique el humano.
- Nunca debe incluir credenciales, tokens, claves ni archivos con secretos.
- El agente no debe hacer push sin la aprobación del humano. Esto incluye subir tags.
- Toda versión publicada debe marcarse con un tag anotado `vMAYOR.MENOR.PARCHE` sobre el commit que la publica. El agente solo crea tags cuando el humano decide publicar.
- Cada cambio se commitea en el repositorio al que pertenece: la documentación de `agents/proyecto/` en el repositorio del ecosistema, y el código en el repositorio de su componente.

## 3. Detalle

### Tipos

| Tipo | Cuándo se usa |
|---|---|
| `feat` | Agrega una funcionalidad o un elemento nuevo (en el marco: una regla, flujo, perfil o plantilla) |
| `fix` | Corrige un error o un comportamiento incorrecto |
| `docs` | Solo documentación: aclaraciones, redacción, README |
| `refactor` | Cambia la estructura del código sin cambiar su comportamiento |
| `test` | Agrega o corrige pruebas |
| `perf` | Mejora el rendimiento |
| `build` | Cambia dependencias, la compilación o las imágenes de contenedor |
| `ci` | Cambia la integración o el despliegue continuo |
| `chore` | Mantenimiento que no encaja en los anteriores (configuración, versión, limpieza) |

### Repositorio de cada commit

| Qué cambia | Repositorio |
|---|---|
| `agents/proyecto/` (requerimientos, bitácoras, decisiones, arquitectura, interfaces, extensiones) | El del ecosistema |
| La versión del marco que usa el ecosistema (puntero del submódulo `agents/marco`) y su URL (`.gitmodules`) | El del ecosistema |
| El código de un componente | El del componente |
| El marco mismo | El de la plantilla, nunca desde un ecosistema |

Un paso del plan que toca varios repositorios genera un commit en cada uno, todos con la
misma línea `Bitácora:`.

### Commits del repositorio del ecosistema

Lo que se commitea en el repositorio del ecosistema es documentación, aunque cambie el
estado de un trabajo, así que usa el tipo `docs`, con el tipo de documento como alcance.
La única excepción son la instalación del marco y los cambios de su submódulo (su versión o su URL), que son mantenimiento: `chore(marco)`.

| Qué cambia | Tipo y alcance | Ejemplo |
|---|---|---|
| Requerimiento | `docs(requerimiento)` | `docs(requerimiento): agrega el requerimiento 003 de login con Google` |
| Bitácora | `docs(bitacora)` | `docs(bitacora): registra el avance del paso 2 del login con Google` |
| Decisión | `docs(decision)` | `docs(decision): registra el uso de PostgreSQL` |
| Componente o índice de arquitectura | `docs(arquitectura)` | `docs(arquitectura): agrega el componente api-pagos` |
| Interfaz propia o de tercero | `docs(interfaz)` | `docs(interfaz): documenta la versión 2 de la API de pagos` |
| Extensión o su índice | `docs(extension)` | `docs(extension): agrega el perfil dba` |
| Instalación del marco (submódulo, `agents/proyecto/` inicial y archivos de entrada) | `chore(marco)` | `chore(marco): instala el marco v1.7.0` |
| Puntero del submódulo `agents/marco` | `chore(marco)` | `chore(marco): actualiza el marco a v1.2.1` |
| URL del submódulo `agents/marco` (`.gitmodules`) | `chore(marco)` | `chore(marco): actualiza la URL del marco` |

- Si un commit toca varios tipos de documento por un mismo motivo (por ejemplo, la bitácora y la decisión que registra), el alcance es el del documento principal del cambio, normalmente la bitácora.
- Si el cambio corresponde a una bitácora, lleva la línea `Bitácora:`, igual que los commits de código.
- `agents/proyecto/` se commitea al menos en cada cambio de estado de un requerimiento o de una bitácora, para que el historial refleje el avance. Subir esos commits requiere la aprobación del humano, como todo push.
- El repositorio del ecosistema normalmente no publica versiones. Si lo hace, estos commits suben solo el PARCHE, porque son todos `docs` o `chore`.

### Alcance

Es opcional e indica la parte afectada. En un componente, el módulo o área del código
(`auth`, `pagos`, `api`). En el marco, el tipo de documento (`regla`, `flujo`, `perfil`,
`plantilla`, `proyecto-inicial`, `readme`, `guia`, `changelog`). En el repositorio del ecosistema, el tipo de
documento, según la tabla anterior.

### Cambios que rompen la compatibilidad

Se marcan con `!` después del tipo o alcance (`feat(api)!: …`) y se explican en el cuerpo
con una línea `BREAKING CHANGE: <qué se rompe y cómo adaptarse>`.

### Formato completo

```
tipo(alcance): descripción en imperativo

Por qué se hizo el cambio, en líneas de hasta 72 caracteres.

BREAKING CHANGE: <solo si rompe la compatibilidad>
Bitácora: <YYYYMMDD-HHMMSS-tema>
```

### Versiones

Un commit o un push no cambian la versión. La versión cambia cuando el humano decide
publicar, y el incremento lo determina el commit de mayor impacto desde la versión
anterior:

| Si entre los commits hay… | Incremento |
|---|---|
| Al menos uno con `!` o `BREAKING CHANGE` | MAYOR |
| Al menos un `feat` | MENOR |
| Solo otros tipos | PARCHE |

### Publicar una versión

Cuando el humano decide publicar:

1. Determinar el incremento con la tabla anterior.
2. Actualizar el archivo donde el repositorio declara su versión (en el marco, `VERSION`) y el `CHANGELOG`, si el repositorio tiene uno (la sección "Sin publicar" pasa a llevar el número de la versión), en un commit `chore: publica la versión X.Y.Z`.
3. Crear un tag anotado sobre ese commit, con un resumen de la versión como mensaje:

   ```
   git tag -a vX.Y.Z -m "Versión X.Y.Z: <resumen>"
   ```

4. Con la aprobación del humano, subir el commit y el tag con `git push --follow-tags`. Un `git push` solo no sube los tags.

El tag permite ubicar en el historial el commit de cada versión, y que quien use el
repositorio se fije en una versión publicada en vez de seguir la rama principal. Un tag
publicado no se mueve ni se borra: si la versión tiene un error, se publica otra.

## 4. Ejemplos

| Correcto | Incorrecto |
|---|---|
| `feat(auth): agrega inicio de sesión con Google` | `cambios varios` |
| `fix(pagos): corrige redondeo en el total con descuento` | `fix: arreglé el bug.` (pasado, punto final, sin decir qué) |
| `feat(api)!: cambia el formato de fechas a ISO 8601` con `BREAKING CHANGE` en el cuerpo | Un cambio que rompe compatibilidad sin `!` |
| Un commit por paso del plan | Un solo commit con todos los pasos de la bitácora |
| Tag anotado `v1.2.0` sobre el commit que actualiza `VERSION` a `1.2.0` | Tag liviano (`git tag v1.2.0`, sin `-a`), sin mensaje ni autor |
| `docs(bitacora): marca en verificación el login con Google` en el repositorio del ecosistema | `feat(bitacora): …` para un cambio de documentación del ecosistema |

## 5. Excepciones

- Si el repositorio ya tiene una convención de commits distinta, se sigue la del repositorio y se informa al humano.
- Los commits que genera una herramienta automáticamente (por ejemplo, un merge) conservan su mensaje por defecto.

## 6. Referencias

- [Regla 001: Idioma](001-idioma.md)
- [Flujo 001: Requerimiento a implementación](../003-flujos/001-requerimiento-a-implementacion.md)
- [Flujo 002: Cambio menor](../003-flujos/002-cambio-menor.md)
- [Regla 006: Ramas y PR](006-ramas-y-pr.md)
- [Especificación de Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/)
