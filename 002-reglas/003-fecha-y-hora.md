---
tipo: regla
id: 003
nombre: fecha-y-hora
version: 1.0
---

# Regla 003: Fecha y hora

## 1. Propósito

Los modelos de IA no conocen la fecha ni la hora actual y pueden inventar valores
creíbles pero falsos. Esta regla asegura que toda fecha registrada sea real y que
todas usen la misma zona horaria, aunque trabajen agentes en máquinas distintas.

## 2. Regla

- Toda fecha y hora debe obtenerse del sistema ejecutando un comando. No debe inventarse ni deducirse.
- Toda fecha y hora debe registrarse en UTC.
- El formato debe ser `YYYYMMDD-HHMMSS`, tanto en nombres de archivo como dentro de los documentos.
- Si el agente no puede ejecutar comandos, debe pedirle la fecha y hora al humano.

## 3. Detalle

### Comandos

| Entorno | Comando |
|---|---|
| Bash (Linux, macOS, Git Bash) | `date -u +%Y%m%d-%H%M%S` |
| PowerShell (Windows) | `(Get-Date).ToUniversalTime().ToString('yyyyMMdd-HHmmss')` |

### Por qué UTC

Un agente local registra la hora de su máquina y un agente en la nube suele registrar
UTC. Si se mezclan, el orden de las bitácoras deja de ser cronológico. Usar siempre
UTC lo evita.

## 4. Ejemplos

| Correcto | Incorrecto |
|---|---|
| `20261204-153012` | `2026-12-04 15:30:12` (los `:` no se permiten en nombres de archivo en Windows) |
| `20261204-153012`, obtenido con `date -u` | Un valor escrito por el agente sin ejecutar un comando |

## 5. Excepciones

No aplica.

## 6. Referencias

- [Regla 002: Nombres de archivos](002-nombres-de-archivos.md)
