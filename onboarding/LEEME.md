# 🧭 Onboarding visual

Una página que te guía **de a pasos de 2 a 5 minutos**, con una sola cosa por pantalla. Se abre en el navegador, **no necesita internet ni instalar nada** y **no ejecuta nada sola**: la pantalla del paso en curso trae un pedido para copiar y pegar en el chat de tu agente.

> [!WARNING]
> **Esta función está en prueba.** Todavía nadie nuevo la usó de punta a punta, y los minutos de cada paso son estimados. Si algo no coincide con lo que ves, confiá en la guía (`niveles/`) y avisanos en [COMO-PEDIR-AYUDA.md](../COMO-PEDIR-AYUDA.md).

Abrila con doble clic en `onboarding.html`, o pedile a tu agente que la abra. Es distinta del [mapa de progreso](../progreso/LEEME.md): el mapa muestra el panorama y esta página, el paso a paso. Si se ve vieja, recargala (F5 o Cmd+R).

## Pausar y retomar

- **¿Te tenés que ir?** Decile a tu agente **"pausa onboarding"**. Guarda en qué paso quedaste y vuelve a lo que necesites.
- **¿Volvés?** Abrí tu agente en esta carpeta y escribí **`/onboarding`** (o "seguir onboarding"). Sigue en el paso exacto donde lo dejaste. Con otro agente que no tenga `/onboarding`, pegale el pedido que muestra esta página.
- Al terminar cada paso, tu agente te pregunta si seguís o lo dejás ahí. Las dos respuestas están bien.

## Los pasos

| Paso | Nivel | Qué se hace (sección del nivel) | Aprox. |
|---|---|---|---|
| 00 | 00 | El nivel entero | 2 min |
| 01 | 01 | El nivel entero | 3 min |
| 02 | 02 | El nivel entero | 3 min |
| 03a | 03 | Memoria vs. base de conocimiento, La convención mínima, Acción y Checkpoint | 5 min |
| 03b | 03 | Instalando Obsidian, punto 1 (recomendado) | 5 min |
| 03c | 03 | Instalando Obsidian, puntos 2 y 3 (recomendado) | 3 min |
| 03d | 03 | Conectar tu agente al vault por MCP, puntos 1 y 2 (recomendado) | 5 min |
| 03e | 03 | Conectar tu agente al vault por MCP, punto 3 (recomendado) | 3 min |
| 04a | 04 | Rama, WIP = 1, Freno de mano y Acción | 3 min |
| 04b | 04 | Día de análisis y Checkpoint | 2 min |
| 05a | 05 | Qué es un archivo de persona y La parte importante | 3 min |
| 05b | 05 | Qué partes tiene un archivo de persona, Ejemplo real y Acción | 5 min |
| 05c | 05 | Checkpoint | 2 min |
| 06 | 06 | El nivel entero (lectura opcional) | 5 min |

El checkpoint de cada nivel se confirma en el **último paso que la persona hace** de ese nivel. En el 03: 03a (sin Obsidian), 03c (Obsidian sin MCP) o 03e. Si no quiere Obsidian, saltea de 03b a 03e (Regla #5: se ofrece, no se insiste).

## Para el agente: cómo actualizarla

Es una ayuda visual: **nunca bloquea**. Si no podés actualizarla o abrirla, seguí por el chat. La fuente de verdad sigue siendo `memoria.md`.

1. **El estado vive en `onboarding/estado.js`**, un archivo local que git ignora (no se sube y no traba el `git pull` de la Regla #7). **No edites `onboarding.html`.** Escribilo entero, con esta forma exacta, generando el objeto como JSON válido:

   ```js
   window.PADAWAN_ESTADO = {"nombre": "Ana", "paso_actual": "03b", "hechos": ["00", "01", "02", "03a"]};
   ```

   - `nombre`: el que dice `quien-soy.md` (vacío si todavía no existe).
   - `hechos`: los pasos terminados. Un paso salteado (opcional) no va en `hechos`.
   - `paso_actual`: el siguiente paso, o `"fin"` cuando terminó todo.
   - El formato viejo por niveles (`"nivel_actual": "03"`) sigue andando, pero escribí el nuevo.
2. **Al terminar cada paso** (Regla #8): actualizá `estado.js`. **Desde el paso 02 en adelante**, anotá también en `memoria.md` una línea como `Onboarding: 03b hecho, sigue 03c` (antes del 02 no existe `memoria.md`: no la crees, la crea el Nivel 02). Después proponé el paso siguiente y preguntá si sigue o lo deja ahí.
3. **"pausa onboarding"**: guardá lo mismo del punto 2 y decile cómo retomar (`/onboarding`). No insistas.
4. **Abrila una sola vez por sesión**, con el comando de su sistema, tal cual: Windows `start "" "onboarding\onboarding.html"` (en Git Bash o cmd) o `Start-Process "onboarding\onboarding.html"` (en PowerShell), Mac `open onboarding/onboarding.html`, Linux `xdg-open onboarding/onboarding.html`. Después de cada paso, alcanza con decirle que la recargue.
5. **Si retoma otro día**, el paso sale de `memoria.md` (o de `estado.js` si todavía no hay `memoria.md`); el chequeo de estado solo lo confirma. Rehacé `estado.js` con eso.

Con Claude Code, escribir `onboarding/estado.js` y abrir la página con esos comandos ya está aprobado en `.claude/settings.json` (Regla dura #4).
