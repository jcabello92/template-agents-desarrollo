---
tipo: regla
id: 001
nombre: idioma
version: 1.2
---

# Regla 001: Idioma

## 1. Propósito

Mantener un idioma consistente en la documentación y en la comunicación con el humano,
y separar ese idioma del que se usa en el código.

## 2. Regla

- La documentación de `agents/` (marco y proyecto) debe escribirse en español.
- La comunicación con el humano debe ser en español.
- El código (nombres de variables, funciones, clases, archivos de código, mensajes de commit y comentarios) debe seguir la convención de idioma que ya use el repositorio del componente.
- Si el repositorio no tiene una convención de idioma para el código, el agente debe preguntar al humano antes de escribir código.
- Los mensajes de commit del repositorio del ecosistema y del repositorio del marco deben escribirse en español, como su documentación, salvo que el humano indique otra cosa.
- En un proyecto individual, donde la documentación y el código comparten repositorio, todos los mensajes de commit (también los de `agents/proyecto/`) siguen la convención de idioma del repositorio, para que el historial quede en un solo idioma. La documentación de `agents/` sigue en español.

## 3. Detalle

- Los nombres de archivo de `agents/` están en español, pero sin tildes ni ñ (ver la regla 002).
- Los títulos y el contenido de los documentos sí llevan tildes y ñ.
- Los términos técnicos sin traducción establecida se dejan en su idioma original (por ejemplo: commit, branch, endpoint, cache).

## 4. Ejemplos

| Correcto | Incorrecto |
|---|---|
| Archivo `003-login-con-google.md` con el título "Login con Google" | Archivo `003-login-con-google.md` con el contenido en inglés |
| Código en inglés en un repositorio cuyo código ya está en inglés | Mezclar nombres en español y en inglés dentro del mismo código |

## 5. Excepciones

- Las citas textuales (mensajes de error, salidas de comandos, extractos de documentación externa) se mantienen en su idioma original.

## 6. Referencias

- [Regla 002: Nombres de archivos](002-nombres-de-archivos.md)
- [Regla 005: Commits](005-commits.md)
