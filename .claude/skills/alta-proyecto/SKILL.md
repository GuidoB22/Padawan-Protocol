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
1. **Nombre y categoría.** Ej.: "reportes-ventas" en *Trabajo*. Ofrecele las categorias que ya existen como carpetas. El nombre de la carpeta es el que despues usa con `retomar`.
2. **¿Una vez o se repite?** Si se repite: cada cuanto.
3. **Rol.** Que hace y donde (equipo, herramientas).
4. **Objetivo con ejemplo.** Entrada → salida, mas un ejemplo de lo que quiere recibir. Si no tiene ejemplo, pediselo; si igual no hay, anota `⚠️ sin ejemplo`.

**Ronda 2**
5. **Accesos.** Que necesita conectar la tarea (correo, una carpeta compartida, una planilla). Si no sabe, deducilos del objetivo y proponelos.
6. **Como sabemos que salio bien.** Un archivo, un numero o una lista que se pueda revisar.
7. **Donde va la carpeta.** Por defecto `<carpeta actual>/<Categoria>/<nombre>`. Mostrale la ruta completa. Si la carpeta actual es la de esta guia (tiene `INSTRUCCIONES-AGENTE.md`), frena: los proyectos van en una carpeta `Proyectos/` aparte (caso 07).

## 2. Armar la carpeta

1. Si la carpeta ya existe y tiene algo, frena y pregunta. Nunca pises nada.
2. Crea estos 4 archivos:
   - `CLAUDE.md`: objetivo, rol, entrada → salida con el ejemplo, criterio de "salio bien", accesos (ok o pendiente), una seccion `## No aplica` (lo heredado que no usa) y las reglas del caso 07: respuestas cortas, ⚠️ en lo no seguro, pedir ejemplo, nunca enviar a personas, no proponer lo marcado ❌ o 🚫 en `biblia.md`, proponer mover lo procesado a `Trabajados/`, `Filtrado-IA/` o `Para-revisar/` (solo con su si, nunca borrar), consultarle a la persona lo que exceda el proyecto.
   - `estado.md`: `## Hecho hoy`, `## Próximo paso`, `## Bloqueos`, `## Archivos tocados`.
   - `decisiones.md`: `D-001 (<fecha>) Objetivo y alcance`, con lo respondido.
   - `biblia.md`: leyenda ✅ ❌ 🚫 y una seccion `## Aprendizajes` vacia.
3. Por cada acceso que falte: una guia corta (que es, donde se configura, que permiso pide) y una linea `⚠️ acceso pendiente: <nombre>` en Bloqueos. No configures nada y no escribas claves: eso lo hace la persona.
4. Si la carpeta de la categoria no tiene `CLAUDE.md`, ofrece crear uno minimo. Solo con su si.

## 3. Cerrar

Mostrale el arbol de carpetas y el primer paso. Termina con:

> Para trabajar: cerrá esta conversación y abrí el agente en `<ruta>`. Al terminar el día: `/cerrarsesion`. Al volver: `retomar <nombre>`.

## Reglas

- Escribi solo dentro de la carpeta nueva (y la de la categoria, si dijo que si).
- Si el objetivo implica mandar algo a personas, el proyecto deja borradores y nunca envia. Escribilo en D-001.
- Nada de instalar programas ni descargar cosas.

## Nota — esto es especifico de Claude Code

Este archivo (`.claude/skills/`) solo lo reconocen agentes compatibles con Skills de Claude Code. Si estas en otro agente: el caso 07 (`casos-de-uso/07-proyectos-ordenados.md`) describe la misma carpeta y las mismas preguntas, y se lo podes pedir al agente en conversacion.
