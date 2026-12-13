# 🧭 Onboarding visual

Una página que te guía nivel por nivel, con una sola cosa por pantalla. Se abre en el navegador, **no necesita internet ni instalar nada** y **no ejecuta nada sola**: la pantalla del nivel en curso trae un pedido para copiar y pegar en el chat de tu agente.

> [!WARNING]
> **Esta función está en prueba.** Todavía nadie nuevo la usó de punta a punta. Si algo no coincide con lo que ves, confiá en la guía (`niveles/`) y avisanos en [COMO-PEDIR-AYUDA.md](../COMO-PEDIR-AYUDA.md).

Abrila con doble clic en `onboarding.html`, o pedile a tu agente que la abra. Es distinta del [mapa de progreso](../progreso/LEEME.md): el mapa muestra el panorama y esta página, el paso a paso. Si se ve vieja, recargala (F5 o Cmd+R).

## Para el agente: cómo actualizarla

Es una ayuda visual: **nunca bloquea**. Si no podés actualizarla o abrirla, seguí por el chat. La fuente de verdad sigue siendo `memoria.md`.

1. **El estado vive en `onboarding/estado.js`**, un archivo local que git ignora (no se sube y no traba el `git pull` de la Regla #7). **No edites `onboarding.html`.** Escribilo entero, con esta forma exacta, generando el objeto como JSON válido:

   ```js
   window.PADAWAN_ESTADO = {"nombre": "Ana", "nivel_actual": "02", "hechos": ["00", "01"]};
   ```

   - `nombre`: el que dice `quien-soy.md` (vacío si todavía no existe).
   - `hechos`: los niveles con checkpoint confirmado.
   - `nivel_actual`: el siguiente nivel.
2. **Cuándo:** después del chequeo de estado del skill `onboarding` (o de la Regla #12) y cada vez que confirmás el checkpoint de un nivel (Regla #8).
3. **Abrila una sola vez por sesión**, con el comando de su sistema, tal cual: Windows `start "" "onboarding\onboarding.html"` (en Git Bash o cmd) o `Start-Process "onboarding\onboarding.html"` (en PowerShell), Mac `open onboarding/onboarding.html`, Linux `xdg-open onboarding/onboarding.html`. Después de cada checkpoint, alcanza con decirle que la recargue.
4. **Si retoma otro día**, rehacé `estado.js` desde `memoria.md`.

Con Claude Code, escribir `onboarding/estado.js` y abrir la página con esos comandos ya está aprobado en `.claude/settings.json` (Regla dura #4).
