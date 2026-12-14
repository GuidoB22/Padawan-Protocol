# 🧭 Caso 08 — Tu correo con IA: leer, ordenar y borradores, nunca enviar

**Requiere: el [caso 04](04-conectar-con-el-trabajo.md)** (tu correo conectado) **y el [caso 07](07-proyectos-ordenados.md)** (una carpeta de proyecto). Tiempo estimado: 20 minutos.

> [!WARNING]
> **Este caso está en prueba.** Se probó el bloqueo con el conector de Gmail en la app de Claude Code (las 9 herramientas bloqueadas desaparecen), pero todavía nadie nuevo siguió el caso de punta a punta. Con otros agentes o conectores, los nombres cambian. Si algo no coincide con lo que ves en pantalla, confiá en la pantalla y avisanos en [COMO-PEDIR-AYUDA.md](../COMO-PEDIR-AYUDA.md).

## El problema

Querés que tu agente te ayude con el correo: que busque, resuma, ordene en carpetas o etiquetas y te deje borradores de respuesta. Pero un mail enviado **no se puede deshacer**. Pedirle "no envíes" es una guía, y un agente puede pasarla por alto. Necesitás que **no pueda** enviar.

## La regla

| ✅ Sí puede | ❌ Nunca |
|---|---|
| Buscar y leer tus correos | **Enviar**, responder o reenviar |
| Resumirlos y priorizarlos | Borrar correos o borradores, ni mandarlos a spam |
| Ponerles etiquetas o moverlos a carpetas (`Para-revisar/`, `Filtrado-IA/`) | Crear reglas de reenvío o respuestas automáticas |
| Crear borradores, y corregir **solo los que creó él** | Tocar su propio bloqueo |

> [!WARNING]
> **¿Y si alguna vez querés que envíe?** Solo con **tu sí explícito, en cada envío**. Lo habilitás vos, editando a mano el archivo del bloqueo (el agente no puede tocarlo): pasá esa herramienta de `"deny"` a `"ask"`. Así, cada vez que quiera enviar, frena y te muestra a quién y qué antes de que digas que sí. Nunca la pongas en `"allow"`, y no uses un modo que apruebe todo solo.

## Antes de empezar: ¿Gmail o Outlook?

| Correo | Cómo se conecta | Qué puede hacer |
|---|---|---|
| **Gmail** (cuenta personal) | Conector oficial de Google en Claude ([caso 04](04-conectar-con-el-trabajo.md)) | Buscar, leer, etiquetar, borradores… y también enviar y borrar: por eso hay que bloquearlo |
| **Outlook** (Microsoft 365) | Conector oficial de Microsoft 365 en Claude ([caso 04](04-conectar-con-el-trabajo.md)) | Por defecto, solo lee. Si tu organización activa la escritura (enviar, reenviar, reglas), bloquealas igual |
| **Correo de la empresa** | Igual que arriba | ⚠️ Microsoft 365 de empresa **pide permiso de un administrador**, y Google de empresa puede pedirlo. Consultá el proceso de tu área de IT antes (mensaje listo en el caso 04) |

Las herramientas de cada conector cambian con el tiempo: lo que diga tu agente al listarlas manda sobre esta tabla. En el **chat común** de Claude este bloqueo no existe: es de Claude Code.

## Acción 1 — El bloqueo

El bloqueo es un **permiso de Claude Code**: va en un archivo `.claude/settings.json` **dentro de la carpeta del proyecto**. Solo vale cuando abrís la conversación **con esa carpeta** (no la raíz ni la categoría).

> [!TIP]
> 🧭 **Decile esto a tu agente** (con la carpeta del proyecto abierta):
>
> ```
> Listá las herramientas de mi conector de correo que envían,
> responden, reenvían, borran, marcan como spam o crean reglas o
> respuestas automáticas. Armá en .claude/settings.json de esta
> carpeta una regla "deny" con el nombre exacto de cada una, más
> "Edit(/.claude/settings.json)". Si el archivo ya existe, sumá sin
> pisar lo que tiene. Antes de escribirlo, mostrame el archivo
> completo, decime qué cambia y cómo se deshace, y esperá mi sí.
> ```

Con Gmail queda algo así. `<tu-conector>` es el identificador que muestra tu agente: en la app es un número largo distinto en cada cuenta, y en la terminal es otro nombre. Si usás las dos, sumá los dos.

```json
{
  "permissions": {
    "deny": [
      "mcp__<tu-conector>__send_message",
      "mcp__<tu-conector>__reply",
      "mcp__<tu-conector>__forward",
      "mcp__<tu-conector>__trash_message",
      "mcp__<tu-conector>__trash_thread",
      "mcp__<tu-conector>__delete_label",
      "mcp__<tu-conector>__delete_draft",
      "mcp__<tu-conector>__mark_message_spam",
      "mcp__<tu-conector>__mark_thread_spam",
      "Edit(/.claude/settings.json)"
    ]
  }
}
```

**Cómo se deshace:** abrís el archivo vos (con el Bloc de notas, por ejemplo) y borrás esas líneas, o el archivo entero.

## Acción 2 — Probalo sin enviar nada

No pruebes el bloqueo pidiéndole que envíe un mail: si el bloqueo estuviera mal, saldría. Una herramienta bloqueada **desaparece** de las que ve el agente, así que alcanza con mirar la lista:

1. Cerrá la conversación y abrí una nueva **con la carpeta del proyecto**, para que lea el archivo nuevo.
2. Pedile: *"listá tus herramientas de Gmail"*.
3. **Si el bloqueo anda**, las de enviar, responder, reenviar, borrar y spam **no aparecen**. Si alguna aparece, revisá con tu agente que el nombre del archivo coincida exacto.

Ojo: tu agente puede decirte que "el conector no trae herramientas para enviar". No es que no existan: no las ve **porque están bloqueadas**. Con Gmail, el conector trae 31 herramientas y con el bloqueo ve 22.

## Acción 3 — Usalo

> [!TIP]
> 🧭 **Decile esto a tu agente:**
>
> ```
> Buscá los correos de esta semana sin leer. Resumilos así:
> "🔴 Remitente — qué pide — para cuándo", urgentes primero.
> A los que piden algo, dejales un borrador de respuesta.
> No envíes nada: yo los reviso y los mando.
> ```

## Checkpoint

- [ ] Mi correo está conectado (caso 04).
- [ ] La carpeta del proyecto tiene `.claude/settings.json` con el bloqueo.
- [ ] En una conversación nueva, al listar las herramientas, no aparecen las de enviar ni borrar.
- [ ] Mi agente me dejó al menos un borrador, y lo mandé yo.
