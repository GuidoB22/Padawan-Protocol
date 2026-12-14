---
name: alta-proyecto
description: "Da de alta un proyecto nuevo ordenado (caso de uso 07): hace preguntas en 2 rondas y arma la carpeta del proyecto con CLAUDE.md, estado.md, decisiones.md y biblia.md. Usalo con /alta-proyecto o cuando la persona diga 'proyecto nuevo' o 'arrancar algo nuevo'."
license: MIT
metadata:
  author: padawan-protocol
  version: "1.0"
---

> [!WARNING]
> Este skill esta en prueba (🧪 en prueba), igual que el caso 07.

## 1. Preguntas

Como maximo 4 preguntas por ronda, con la opcion recomendada primero. Nunca inventes una respuesta: lo que la persona saltee queda "a definir".

**Ronda 1**
1. **Nombre y categoría.** Ej.: "reportes-ventas" en *Proyectos*. Ofrecele las categorias que ya existen como carpetas. El nombre de la carpeta es el que despues usa con `retomar`.
2. **¿Una vez o se repite?** Si se repite: cada cuanto.
3. **Rol.** Que hace y donde (equipo, herramientas).
4. **Objetivo con ejemplo.** Entrada → salida, mas un ejemplo de lo que quiere recibir. Un ejemplo fija el formato; si quiere que el agente generalice, mejor 3 a 5 distintos. Si no tiene ejemplo, pediselo; si igual no hay, anota `⚠️ sin ejemplo`.

**Ronda 2**
5. **Accesos.** Que necesita conectar la tarea (correo, una carpeta compartida, una planilla). Si no sabe, deducilos del objetivo y proponelos.
6. **Como sabemos que salio bien.** Un archivo, un numero o una lista que se pueda revisar.
7. **Donde va la carpeta.** Por defecto `<carpeta actual>/<Categoria>/<nombre>`. Mostrale la ruta completa. Si la carpeta actual es la de esta guia (tiene `INSTRUCCIONES-AGENTE.md`), frena: los proyectos van en una carpeta raiz aparte, por ejemplo `TrabajoConIA/` (caso 07).

## 2. Armar la carpeta

1. Si la carpeta ya existe y tiene algo, frena y pregunta. Nunca pises nada.
2. Crea estos 4 archivos:
   - `CLAUDE.md`: objetivo, rol, entrada → salida con el ejemplo, criterio de "salio bien", accesos (ok o pendiente), una seccion `## No aplica` (lo heredado que no usa) y las reglas del caso 07 (si el `CLAUDE.md` de la raiz ya las tiene, no las repitas): respuestas cortas, ⚠️ en lo no seguro, pedir ejemplo, nunca enviar a personas, no proponer lo marcado ❌ o 🚫 en `biblia.md`, proponer mover lo procesado a `Trabajados/`, `Filtrado-IA/` o `Para-revisar/` (solo con su si, nunca borrar), consultarle a la persona lo que exceda el proyecto.
   - `estado.md`: primera linea `Última sesión: AAAA-MM-DD` (hoy) y despues `## Hecho hoy`, `## Próximo paso`, `## Bloqueos`, `## Archivos tocados`.
   - `decisiones.md`: `## D-001 (AAAA-MM-DD) Objetivo y alcance`, con lo respondido.
   - `biblia.md`: leyenda ✅ ❌ 🚫 y una seccion `## Aprendizajes` vacia.
3. Por cada acceso que falte: una guia corta (que es, donde se configura, que permiso pide) y una linea `⚠️ acceso pendiente: <nombre>` en Bloqueos. Sacala de la documentacion oficial de esa herramienta o de los casos 03 y 04 (https://github.com/GuidoB22/Padawan-Protocol/tree/master/casos-de-uso); si no la tenes, decilo con ⚠️ y pedile el link oficial. No inventes pasos. No configures nada y no escribas claves: eso lo hace la persona.
4. **Bloquear enviar y borrar con un permiso.** El `CLAUDE.md` es una guia que el agente puede pasar por alto; un permiso de Claude Code, no. Si un acceso puede mandar cosas a personas (por ejemplo, un MCP de correo), propone agregar en `.claude/settings.json` del proyecto una regla `deny` para **cada** herramienta que envia, borra, marca como spam o crea reglas o respuestas automaticas, con el nombre exacto que ves en tu lista de herramientas, mas `Edit(/.claude/settings.json)` para que nadie toque el bloqueo: `{"permissions": {"deny": ["mcp__<servidor>__<herramienta>", ..., "Edit(/.claude/settings.json)"]}}`. Si el archivo ya existe, suma sin pisar. Detalle y prueba: caso 08. Antes, mostrale el archivo exacto, que cambia y que se deshace borrando esa linea o el archivo, y espera su si. Decile el limite: vale solo en Claude Code, solo si abre el agente en esa carpeta, y solo para las herramientas listadas. Si el acceso todavia no esta conectado, anota en Bloqueos: `⚠️ al conectar <acceso>: bloquear sus herramientas de enviar y borrar`.
5. Faltan `CLAUDE.md` mas arriba → ofrece crearlos. Antes, mostrale el texto exacto y que se deshace borrando el archivo, y espera su si:
   - **La raiz** (por ejemplo `TrabajoConIA/`): las reglas de siempre del caso 07 (las mismas que van en el del proyecto).
   - **La categoria**: dos lineas, nombre y para que es (ej.: "Proyectos: lo que hago en mi puesto de ventas").

## 3. Cerrar

Mostrale el arbol de carpetas y el primer paso. Termina con:

> Para trabajar: cerrá esta conversación y abrí el agente en `<ruta>`. Al terminar el día: `/cerrarsesion`. Al volver: `retomar <nombre>`.

## Reglas

- Escribi solo dentro de la carpeta nueva (y en la categoria o la raiz, si dijo que si).
- Si el objetivo implica mandar algo a personas, el proyecto deja borradores y nunca envia. Escribilo en D-001.
- Nada de instalar programas ni descargar cosas.

## Nota — esto es especifico de Claude Code

Este archivo (`.claude/skills/`) solo lo reconocen agentes compatibles con Skills de Claude Code. Si estas en otro agente: el caso 07 (`casos-de-uso/07-proyectos-ordenados.md`) describe la misma carpeta y las mismas preguntas, y se lo podes pedir al agente en conversacion.
