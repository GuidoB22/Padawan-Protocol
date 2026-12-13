---
name: retomar
description: "Retoma un proyecto ordenado (caso de uso 07) en una conversacion nueva, leyendo solo su estado.md, decisiones.md y biblia.md. Usalo cuando la persona escriba 'retomar <proyecto>' o 'retomemos <proyecto>'."
license: MIT
metadata:
  author: padawan-protocol
  version: "1.0"
---

> [!WARNING]
> Este skill esta en prueba (🧪 en prueba), igual que el caso 07.

## 1. Encontrar el proyecto

La carpeta actual (o una de arriba) tiene que tener `estado.md`. `<proyecto>` es el nombre de esa carpeta.

- Si el nombre que escribio la persona no coincide, deciselo en una linea y pregunta cual quiere. Despues frena.
- Si no hay `estado.md`, no asumas que se perdio el trabajo. Decile: *"no veo `estado.md` en esta carpeta — puede que estemos en una carpeta distinta a la del proyecto. ¿Podés confirmar la ruta?"* Si estas en una carpeta de arriba (por ejemplo, la carpeta raiz), lista las subcarpetas que tienen `estado.md`, sin leerlas, para que elija. Despues frena: tiene que abrir el agente en la carpeta del proyecto.

## 2. Leer solo esto

1. `estado.md` y las ultimas 5 entradas de `decisiones.md` (o todas, si hay menos). La fecha sale de la linea `Última sesión:`; si no esta, pone `sin fecha ⚠️`.
2. `biblia.md`: tene en cuenta lo ✅ y **no propongas nada marcado ❌ o 🚫**.

No leas otros proyectos.

## 3. Chequear antes de afirmar

Si `estado.md` nombra un archivo o una carpeta, fijate que siga existiendo. Si todavia no existe porque el proximo paso lo va a crear, es "pendiente", no un error. Lo que no puedas chequear va con ⚠️.

## 4. Responder

```
▶ <proyecto> — última vez: <fecha>
- Dónde quedamos: ...
- Bloqueos: ...
- Próximo paso: <UNA acción>
```

Pregunta si arranca con el proximo paso y frena.

## Nota — esto es especifico de Claude Code

Este archivo (`.claude/skills/`) solo lo reconocen agentes compatibles con Skills de Claude Code. Si estas en otro agente: pedile en conversacion que lea `estado.md`, `decisiones.md` y `biblia.md` de la carpeta y te diga donde quedaste.
