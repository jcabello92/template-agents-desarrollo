# Guía de uso

Cómo se trabaja con el marco día a día: qué pedirle al agente en cada momento y qué
te va a pedir él a ti. Para instalarlo o actualizarlo, ver el [README](README.md). El
detalle de cada paso está en los [flujos](003-flujos/), y el agente lo sigue solo: no
hace falta que lo leas para usarlo.

## Antes de empezar

- Si el marco todavía no está instalado, la forma más simple es pedírselo al agente: el
  [README](README.md#instalación-asistida) trae el pedido listo para copiar y pegar.

- Abre la sesión del agente en la raíz del ecosistema (donde está `AGENTS.md`), no dentro
  de la carpeta de un componente.
- Al empezar, el agente revisa solo si hay trabajo pendiente, te lo muestra y te pregunta
  con qué seguir. Puedes pedírselo en cualquier momento: **"¿Qué hay pendiente?"**.

## El ciclo normal: de un pedido a su implementación

Es el [flujo 001](003-flujos/001-requerimiento-a-implementacion.md). Todo pedido que no
sea un cambio pequeño pasa por aquí.

### 1. Pide lo que necesitas

Tienes dos formas de hacerlo.

**Contárselo al agente (lo más simple).** Descríbelo en el chat, por ejemplo:

> Quiero que los usuarios puedan iniciar sesión con Google. Regístralo como requerimiento.

El agente redacta el requerimiento con la plantilla, te pregunta lo que falte y te
muestra el borrador. Lo guarda solo cuando le confirmas que está bien ("Sí, guárdalo").

**Escribirlo tú.** Copia la plantilla en la carpeta de requerimientos, con el siguiente
número libre y un nombre corto en minúsculas, sin tildes, separado por guiones:

```bash
cp agents/marco/001-plantillas/XXX-requerimiento.md agents/proyecto/003-requerimientos/003-login-con-google.md
```

```powershell
Copy-Item agents/marco/001-plantillas/XXX-requerimiento.md agents/proyecto/003-requerimientos/003-login-con-google.md
```

Completa las secciones 1 a 6 (descripción, motivo, alcance, resultado esperado,
restricciones y referencias) y deja `estado: pendiente` en el encabezado. Lo más
importante es el "Resultado esperado": es lo que después se usa para comprobar que
quedó bien hecho.

### 2. Revisión

> Revisa el requerimiento 003.

El agente lo lee, identifica qué componentes afecta y busca dudas. Si las encuentra, las
anota en la sección "Observaciones" del requerimiento y lo deja `observado`. Respóndelas en
esa misma tabla y cambia el estado a `pendiente`, o díselas en el chat para que las anote
y lo deje `pendiente`. Luego pídele que lo revise de nuevo.

### 3. Plan

> Planifica el requerimiento 003.

El agente crea una bitácora con el plan paso a paso y los criterios de aceptación. Léelo
y respóndele **"Aprobado"**, o pídele cambios. Si el plan incluye decisiones relevantes,
al aprobarlo las apruebas también.

### 4. Ejecución

> Ejecuta el plan.

El agente implementa paso a paso, en una rama de cada componente afectado, y deja
registrado cada avance. Se detiene y te pregunta cuando necesita algo de ti: por ejemplo,
aprobar una decisión importante. Al terminar, te pide permiso para subir las ramas y
abrir los PR.

### 5. Verificación y cierre

El agente comprueba cada criterio de aceptación y te presenta el resultado. Si lo
aceptas, mergea los PR tú, o pídele que lo haga ("Mergea los PR"). Con todo integrado,
cierra la bitácora.

## Cambios pequeños

Para algo pequeño y acotado (corregir un error puntual, cambiar un texto, agregar una
prueba) no hace falta un requerimiento. Es el [flujo 002](003-flujos/002-cambio-menor.md):

> Corrige el texto del botón "Enviar" en la pantalla de contacto: debe decir "Enviar mensaje". Hazlo directamente.

Con "hazlo directamente", el agente no espera que apruebes el plan. Sin esa frase, te lo
muestra primero. Si el pedido no es tan pequeño como parece (afecta a varios
componentes, cambia una interfaz, implica una decisión…), te lo dice y te propone el
ciclo normal.

## Retomar el trabajo

Cada paso queda registrado, así que puedes cerrar la sesión, cambiar de agente o volver
días después. En la sesión nueva:

> ¿Qué hay pendiente?

> Continúa con la bitácora de login con Google.

## Qué decirle en cada momento

| Quiero… | Le digo |
|---|---|
| Saber qué hay pendiente | "¿Qué hay pendiente?" |
| Pedir algo nuevo | "Quiero que… Regístralo como requerimiento." |
| Que revise un requerimiento | "Revisa el requerimiento 003." |
| Que planifique | "Planifica el requerimiento 003." |
| Aprobar el plan | "Aprobado." |
| Que ejecute | "Ejecuta el plan." |
| Un cambio pequeño sin revisar el plan | "… Hazlo directamente." |
| Retomar algo | "Continúa con la bitácora de …" |
| Abandonar un trabajo | "Cancela la bitácora de …" |
| Preguntar algo sin cambiar nada | La pregunta, tal cual: el agente responde sin abrir ningún flujo. |

## Lo que el agente siempre te pregunta antes de hacer

- Subir commits, ramas o tags (push).
- Abrir, cerrar o mergear un PR.
- Borrar una rama.
- Tomar una decisión que condiciona trabajo futuro, cambia una interfaz o reemplaza otra decisión.
- Cualquier acción destructiva que el plan no indique.

## Dónde queda cada cosa

| Qué | Dónde |
|---|---|
| Lo que pediste | `agents/proyecto/003-requerimientos/` |
| El plan y el avance de cada trabajo | `agents/proyecto/004-bitacoras/` |
| Las decisiones y su porqué | `agents/proyecto/002-decisiones/` |
| Los componentes y cómo se relacionan | `agents/proyecto/001-arquitectura/` |
| Los contratos entre componentes y con terceros | `agents/proyecto/005-interfaces/` |
