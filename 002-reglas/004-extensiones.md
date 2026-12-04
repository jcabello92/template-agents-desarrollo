---
tipo: regla
id: 004
nombre: extensiones
version: 1.4
---

# Regla 004: Extensiones

## 1. Propósito

El marco es genérico entre ecosistemas y de solo lectura. Las extensiones permiten que un
ecosistema agregue o reemplace reglas, perfiles, flujos o plantillas sin modificar el marco.

## 2. Regla

- El agente no debe modificar archivos de `marco/` desde un ecosistema.
- Todo lo que un ecosistema agregue o cambie respecto del marco debe ir en `proyecto/006-extensiones/`.
- Al iniciar una sesión, si existe `proyecto/006-extensiones/000-indice.md`, el agente debe leerlo.
- Una extensión puede **agregar** algo nuevo o **reemplazar** un elemento del marco.
- Una extensión que reemplaza debe declararlo en su encabezado con el campo `reemplaza`.
- Si una extensión y el marco se contradicen, prevalece la extensión, siempre que lo haya declarado con `reemplaza`.
- Si hay una contradicción no declarada, el agente debe detenerse y preguntar al humano.
- Toda extensión nueva debe registrarse en el índice.

## 3. Detalle

### El marco es un submódulo

En el ecosistema, `marco/` es un submódulo git que apunta al repositorio de la plantilla.
Un cambio local en él aparece en git como modificación del submódulo `agents/marco`: si el
agente lo detecta, debe avisar al humano en vez de commitearlo.

### Estructura

La carpeta de extensiones replica las carpetas de documentos del marco (001 a 004), y
agrega una carpeta por cada tipo de documento nuevo:

```
proyecto/006-extensiones/
  000-indice.md
  001-plantillas/
  002-reglas/
  003-flujos/
  004-perfiles/
  101-<tipo-nuevo>/    # solo si el ecosistema agrega un tipo que el marco no tiene
```

Las carpetas de tipos nuevos se numeran desde `101` (`101-`, `102-`…), para no chocar
con las carpetas que tiene o pueda agregar el marco (por ejemplo, `005-proyecto-inicial/`).

El código `EXT-NNN` de cada extensión es único en todo `006-extensiones/`, aunque las
extensiones estén en subcarpetas distintas (ver la regla 002).

### Qué plantilla usar

| Qué se extiende | Plantilla | Campo `tipo` |
|---|---|---|
| Regla, perfil, flujo o plantilla del marco | La plantilla de ese tipo | El de ese tipo (`regla`, `perfil`…) |
| Un tipo de documento que el marco no tiene | `XXX-extension.md` | `extension` |

### Encabezado de una extensión

Una extensión usa la plantilla del tipo que extiende (regla, perfil, flujo…) y agrega
dos campos al encabezado:

```yaml
extension: agrega            # agrega | reemplaza
reemplaza: <ruta del elemento del marco>   # solo si extension: reemplaza
```

El campo `id` es el código de la extensión (`EXT-NNN`), no el correlativo `NNN` que
trae la plantilla, porque debe coincidir con el prefijo del archivo (regla 002).

### Índice

`000-indice.md` contiene una tabla con una fila por extensión:

| Extensión | Tipo | Acción | Reemplaza | Motivo |
|---|---|---|---|---|
| [EXT-001-perfil-dba](004-perfiles/EXT-001-perfil-dba.md) | perfil | agrega | — | El ecosistema usa una base de datos que requiere un rol especializado |

## 4. Ejemplos

| Correcto | Incorrecto |
|---|---|
| Crear `EXT-002-idioma.md` con `extension: reemplaza` y `reemplaza: marco/002-reglas/001-idioma.md` | Editar directamente `marco/002-reglas/001-idioma.md` |
| Registrar cada extensión en `000-indice.md` | Crear una extensión sin agregarla al índice |

## 5. Excepciones

- Los cambios al marco mismo (para todos los ecosistemas) se hacen en el repositorio de la plantilla, no desde un ecosistema.

## 6. Referencias

- [Regla 002: Nombres de archivos](002-nombres-de-archivos.md)
