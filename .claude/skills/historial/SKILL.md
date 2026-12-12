---
name: historial
description: "Arma una salida a partir del historial de un proyecto ordenado (caso de uso 07): resumen, linea de tiempo, documento para otra persona o tablero de todos los proyectos. Usalo con /historial o cuando la persona pida 'en que esta cada proyecto' o 'documenta lo que hicimos'."
license: MIT
metadata:
  author: padawan-protocol
  version: "1.0"
---

> [!WARNING]
> Este skill esta en prueba (🧪 en prueba), igual que el caso 07.

Uso: `/historial [<proyecto>] [resumen | linea-de-tiempo | documento | tablero]`. Por defecto: `resumen`.

## 1. Fuentes

- **Un proyecto**: su `estado.md`, `decisiones.md` y `biblia.md`. Nada de otros proyectos.
- **Tablero**: busca los `estado.md` debajo de la carpeta actual, hasta 4 carpetas de profundidad, salteando `.git` y `node_modules`. De cada proyecto lee solo `estado.md`.

La fecha de cada proyecto sale de la linea `Última sesión:` de su `estado.md` (si no esta: `sin fecha ⚠️`). "Esperando a la persona" = lo que dice Bloqueos. Cada afirmacion sale de una fuente. Lo deducido, o lo que tiene mas de 30 dias sin chequear, va con ⚠️ y el motivo.

## 2. Formatos

| Formato | Para que | Forma |
|---|---|---|
| `resumen` | Ponerse al dia | Una pagina: objetivo, estado, ultimas 3 decisiones, proximo paso, bloqueos |
| `linea-de-tiempo` | Ver como llegamos aca | `AAAA-MM-DD — decision o hito`, en orden |
| `documento` | Para otra persona (jefe, equipo) | Contexto, que se hizo, resultados, decisiones y por que, proximos pasos. Sin jerga ni rutas privadas. Antes, pregunta quien lo va a leer |
| `tablero` | Cambiar entre proyectos | Tabla: Proyecto · Estado · Última vez · Próximo paso · Esperando a la persona. Al pie: los que llevan mas de 14 dias sin movimiento |

## 3. Entregar

- Escribilo en un .md dentro de la carpeta `historial/` del proyecto (creala si no existe): `historial/<AAAA-MM-DD>-<formato>.md`. El tablero va en la carpeta actual: `tablero-<AAAA-MM-DD>.md`.
- En el chat: un resumen de 3 puntos y el link al archivo.

## Reglas

- Solo lees los archivos del proyecto; escribis unicamente el archivo de salida. Nada de envios.

## Nota — esto es especifico de Claude Code

Este archivo (`.claude/skills/`) solo lo reconocen agentes compatibles con Skills de Claude Code. Si estas en otro agente: pedile en conversacion el formato que quieras (resumen, linea de tiempo, documento o tablero) a partir de los archivos del caso 07.
