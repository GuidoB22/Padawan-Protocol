# 🧭 Caso 07 — Proyectos ordenados: un agente por proyecto, sin mezclar

**Requiere: Nivel 02, Nivel 03 y el [caso 05](05-tu-propio-skill.md).** Tiempo estimado: 40 a 60 minutos.

> [!WARNING]
> **Este caso está en prueba.** Sale de la forma en que una persona de este proyecto sigue 4 o 5 proyectos a la vez, pero los skills todavía no los usó nadie nuevo de punta a punta. Si algo no coincide con lo que ves en pantalla, confiá en la pantalla y avisanos en [COMO-PEDIR-AYUDA.md](../COMO-PEDIR-AYUDA.md).

## El problema

Si llevás varios proyectos con el mismo agente y la misma conversación, tarde o temprano los mezcla: te propone algo del proyecto A cuando estás en el B, o se olvida de lo que decidiste ayer. Y una conversación muy larga se vuelve lenta y confusa.

La solución es la de una oficina ordenada: **un cajón por proyecto**, cada uno con su hoja de "dónde quedamos", y al final del día cerrás el cajón. Al otro día abrís solo el que vas a usar.

## Antes de empezar: una carpeta raíz, por ejemplo `TrabajoConIA/`

Tus proyectos **no van adentro de la carpeta de esta guía**. Creá una carpeta aparte, por ejemplo `TrabajoConIA/` en tus Documentos. Esa es tu **raíz**: adentro van las **categorías** (de lo más general) y, adentro de cada una, cada proyecto o curso (lo más puntual).

```
TrabajoConIA/              tus reglas de siempre (un CLAUDE.md)
├─ Proyectos/              una categoría
│  └─ reportes-ventas/     un proyecto: sus 4 archivos (abajo)
│     ├─ fuentes/          opcional: lo que te pasan
│     └─ trabajo/          opcional: lo que hacen juntos
├─ Cursos/
│  └─ excel-avanzado/
└─ Finanzas/               solo resúmenes: nada de DNI ni números de cuenta
```

`/alta-proyecto` te ofrece crear el `CLAUDE.md` de la raíz y el de la categoría si faltan. Las carpetas `fuentes/` y `trabajo/` las creás vos si te sirven; si querés que el agente no toque `fuentes/`, decíselo en el `CLAUDE.md` del proyecto.

**Cada carpeta hereda las reglas de la de arriba.** En Claude Code esto viene gratis: cuando abrís el agente en la carpeta de un proyecto, al arrancar lee el `CLAUDE.md` de esa carpeta y también el de cada carpeta de arriba. Así carga **solo** lo de su carpeta y lo de arriba, nunca lo de al lado: no mezcla contextos ni gasta de más. Con otro agente, preguntale cuál es el equivalente.

**¿Y los skills generales?** Van en `~/.claude/skills/` (ver la Acción): los ven todos tus proyectos. No los pongas en `TrabajoConIA/.claude/skills/`: abriendo un proyecto, Claude Code no siempre los encuentra.

Cada proyecto tiene 4 archivos:

| Archivo | Para qué |
|---|---|
| `CLAUDE.md` | Objetivo, tu rol, un ejemplo de lo que querés recibir, qué accesos necesita y sus reglas. Corto |
| `estado.md` | La fecha de la última sesión, dónde quedamos y cuál es el próximo paso. Se reescribe al cerrar cada día |
| `decisiones.md` | Lo que decidiste, con fecha. Solo se agrega, nunca se borra |
| `biblia.md` | Lo aprendido: ✅ funcionó, ❌ no funcionó, 🚫 no me sirve. El agente no te vuelve a proponer lo marcado ❌ o 🚫 |

**¿Y la `memoria.md` del Nivel 02?** En un proyecto ordenado, estos 3 archivos (`estado.md`, `decisiones.md`, `biblia.md`) hacen ese trabajo, separado en partes. Es la misma idea, pero ordenada.

## Los 4 skills

Están en [`.claude/skills/`](../.claude/skills/) de esta guía.

| Skill | Cuándo |
|---|---|
| `/alta-proyecto` | Arrancás algo nuevo. Te hace unas preguntas y arma la carpeta con los 4 archivos |
| `/cerrarsesion` | Terminás el día. Guarda dónde quedaron y te dice cómo retomar |
| `retomar <proyecto>` | Volvés. `<proyecto>` es el nombre de la carpeta. Lee solo ese proyecto y te propone el próximo paso |
| `/historial` | Querés un resumen, una línea de tiempo, un documento para otra persona o un tablero de todos tus proyectos |

## El ritual diario

1. Abrí el agente **con la carpeta del proyecto como carpeta principal** (no la raíz ni la categoría). Para cambiar de proyecto, abrí otra conversación. No agregues la carpeta de otro proyecto a la misma: el agente vería sus archivos pero no sus reglas (su `CLAUDE.md` no se carga).
2. Escribí `retomar <proyecto>`.
3. Trabajá.
4. Al terminar: `/cerrarsesion`.
5. **Cerrá la conversación.** Esto es lo importante: la próxima vez arrancás limpio, sin el ruido de hoy, y nada se pierde porque quedó en `estado.md`.

## Reglas que traen los proyectos

- **Respuestas cortas**, y lo que no sea 100 % seguro, marcado con ⚠️.
- **Siempre un ejemplo de lo que querés recibir.** Es lo que más mejora el resultado. Mirá la diferencia:

| ❌ Sin ejemplo | ✅ Con ejemplo |
|---|---|
| "Resumime los mails de la semana." | "Resumime los mails de la semana **así**: `🔴 Cliente X — pide cotización — responder antes del jueves`. Una línea por mail, urgentes primero, máximo 15 líneas." |
| Cada semana sale con un formato distinto y largo. | Sale igual todas las semanas: lo podés comparar y mejorar. |

Un ejemplo fija el formato. Si querés que el agente generalice (que no copie tu ejemplo al pie de la letra), dale de 3 a 5 distintos.

- **Nunca manda nada a personas.** Ni mails ni mensajes: te deja un borrador y vos decidís. Ojo: el `CLAUDE.md` es una guía que el agente puede pasar por alto. Para que sea seguro de verdad, `/alta-proyecto` te propone además un **permiso que bloquea las herramientas que envían o borran** (por ejemplo, enviar, responder o borrar mails). Para el correo, mirá el [caso 08](08-correo-sin-enviar.md). Ese permiso el agente no lo puede saltear, pero solo vale en Claude Code, cuando lo abrís en la carpeta del proyecto, y solo para las herramientas que figuran en la lista.
- **Mover en vez de borrar.** Lo procesado se propone mover a carpetas como `Trabajados/`, `Filtrado-IA/` o `Para-revisar/`, en el correo o en tus archivos, y se mueve solo con tu sí. Nada se borra.
- **Accesos que no sabés configurar.** Si una tarea necesita conectar algo (por ejemplo, tu correo), el agente frena y te guía paso a paso. Las contraseñas y claves las ponés vos (ver [caso 03](03-mcp-con-api-key.md) y [caso 04](04-conectar-con-el-trabajo.md)).
- **Cada agente con su proyecto.** Lo que excede al proyecto (otra categoría, una decisión cara o que no se puede deshacer) te lo consulta a vos.

## Acción — tu primer proyecto ordenado

Los skills tienen que quedar en `~/.claude/skills/` (`~` es tu carpeta de usuario, por ejemplo `C:\Users\tu-nombre` en Windows) para que funcionen en cualquier carpeta. Eso cambia algo fuera de esta guía, así que el agente te pide permiso antes.

> [!TIP]
> 🧭 **Decile esto a tu agente:**
>
> ```
> Quiero copiar los skills alta-proyecto, cerrarsesion, retomar e
> historial de la carpeta .claude/skills de esta guía a mi
> ~/.claude/skills. Antes de copiar, decime qué cambia en mi
> computadora y cómo se deshace, y esperá mi sí. Si ya existe un
> skill con el mismo nombre, no lo pises: avisame.
> ```

Después:

1. Abrí el agente en tu carpeta raíz (por ejemplo `TrabajoConIA/`) y escribí `/alta-proyecto`. Respondé las preguntas.
2. Cerrá esa conversación y abrí el agente **en la carpeta que te mostró al final** (la del proyecto nuevo).
3. Trabajá un rato, corré `/cerrarsesion` y cerrá la conversación.
4. Abrí otra en **esa misma carpeta** y escribí `retomar <proyecto>`.

## Checkpoint

- [ ] Tengo una carpeta raíz fuera de esta guía, con una categoría y un proyecto adentro que tiene `CLAUDE.md`, `estado.md`, `decisiones.md` y `biblia.md`.
- [ ] El `CLAUDE.md` tiene un ejemplo de lo que quiero recibir.
- [ ] Corrí `/cerrarsesion`, cerré la conversación y `retomar` me dijo bien dónde había quedado.
- [ ] Corrí `/historial` y entendí lo que me mostró.
