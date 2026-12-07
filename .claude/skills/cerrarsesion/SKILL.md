---
name: cerrarsesion
description: "Cierra el dia de trabajo de un proyecto ordenado (caso de uso 07): guarda donde quedamos en estado.md, decisiones.md y biblia.md para que un agente nuevo retome con 'retomar <proyecto>'. Usalo con /cerrarsesion o cuando la persona diga 'cerramos por hoy'."
license: MIT
metadata:
  author: padawan-protocol
  version: "1.0"
---

> [!WARNING]
> Este skill esta en prueba (🧪 en prueba), igual que el caso 07.

Objetivo: que un agente NUEVO, abierto en la misma carpeta, retome sin esta conversacion. En un proyecto ordenado estos 3 archivos reemplazan a la `memoria.md` del Nivel 02.

## 1. Encontrar el proyecto

Subi desde la carpeta actual hasta la primera que tenga `estado.md`. Si no hay ninguna, o la carpeta tiene varios proyectos, pregunta cual es (una sola pregunta) y frena.

## 2. Guardar

Solo lo que paso en ESTA conversacion. No inventes. Lo que no verificaste va con ⚠️ y el motivo.

- **`estado.md`**: reescribilo entero, con la fecha de hoy:
  ```
  ## Hecho hoy
  ## Próximo paso      (UNA accion concreta)
  ## Bloqueos          (o "ninguno")
  ## Archivos tocados
  ```
- **`decisiones.md`**: solo agregar. Un `D-NNN (<fecha>) <titulo>` por cada decision que tomo la persona. Nunca edites las viejas. Si no hubo decisiones, no lo toques.
- **`biblia.md`**: solo agregar en `## Aprendizajes`: `✅` lo que funciono, `❌` lo que no (y por que), `🚫` lo que no le sirve. Si no hubo aprendizajes, no lo toques.
- Si dudas de que algo se haya decidido, ponelo en Bloqueos con ⚠️, no en decisiones.

## 3. Cerrar

Resumen en 3 puntos como maximo y despues, exacto:

> Listo. Cerrá esta conversación para empezar limpio. La próxima vez: abrí el agente en `<ruta del proyecto>` y escribí `retomar <nombre de la carpeta>`.

## Reglas

- Solo escribis los 3 archivos de arriba. Nada de commits, envios ni otros proyectos.

## Nota — esto es especifico de Claude Code

Este archivo (`.claude/skills/`) solo lo reconocen agentes compatibles con Skills de Claude Code. Si estas en otro agente: pedile en conversacion que actualice `estado.md`, `decisiones.md` y `biblia.md` como describe el caso 07.
