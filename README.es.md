# Revisor que Barra

[![Revisor que Barra: otra IA revisa antes de que el cambio entre](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-revisor-que-barra/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Pides un arreglo, tu IA lo entrega y tú lo aceptas porque no puedes revisar línea por línea. Revisor que Barra (un revisor que frena) es un kit gratuito para una sola etapa del proyecto: la **aprobación**. Otra IA lee el cambio y responde aprobado o rechazado, con el motivo. Si activas la **puerta**, el cambio rechazado no entra en el commit de git, el registro de lo que vale en el proyecto. Quien publica sin pasar por el commit queda fuera de ella. El kit también trae siete casos para que midas cuántos defectos deja pasar cada IA. Necesita Python 3.9 o más nuevo y al menos una IA de terminal con la sesión iniciada (Claude Code, Codex o Antigravity). Con dos, funciona mejor.

## 📖 Guía de uso

Guía completa: **https://linnoff88-dev.github.io/arckhe-revisor-que-barra/guia/es/** · Construir desde cero: **[PLAYBOOK.es.md](PLAYBOOK.es.md)** · La regla: **[CRITERIO.md](CRITERIO.md)** (en portugués)

## Pídele a tu IA que lo haga contigo

```
Lee el repositorio https://github.com/linnoff88-dev/arckhe-revisor-que-barra (el README, el CRITERIO.md y el barra.py). Explícame en lenguaje sencillo qué hace y qué no hace. No instales ni cambies nada antes de que yo diga que sí.
Cuando yo diga que sí:
1. Descarga el kit en una carpeta fuera de mi proyecto y ejecuta las pruebas.
2. Muéstrame qué IAs tengo instaladas y sugiere una para revisar que no seas tú.
3. Toma el último cambio que hiciste en este proyecto, escribe en pocas líneas el problema que resuelve y muéstrame lo que se va a enviar.
4. Solo después de que yo esté de acuerdo, ejecuta la revisión. Si solo te tengo a ti, avísame que la revisión queda más débil, pregúntame si lo acepto y usa la opción --mesmo-motor.
5. Léeme lo que hizo rechazar el cambio y también los avisos, y di en qué situación fallaría cada uno.
6. Explícame la puerta y pregúntame si quiero activarla en este proyecto. Con ella activada, escribe el BARRA-PROBLEMA.md (el archivo que describe el problema) antes de cada commit, muéstrame los avisos y nunca uses BARRA_LI (la confirmación de que ya leí los avisos) ni --no-verify sin que yo diga que sí.
No publiques y no uses una clave de pago. Si el revisor no responde, deja el cambio guardado y avísame.
```

## Lo que medimos (26/12/2026)

Seis IAs juzgaron siete cambios, dos veces cada uno: 182 juicios. Cuatro cambios tienen un defecto y tres son buenos.

| IA | Esfuerzo | Vio el defecto y rechazó | Lo vio y solo avisó | No lo vio | Aprobó los buenos | Tiempo mediano |
|---|---|---|---|---|---|---|
| gpt-6.2-sol | high | 8 de 8 | 0 | 0 | 5 de 6 | 26 s |
| gpt-6.2-sol | low | 8 de 8 | 0 | 0 | 4 de 6 | 10 s |
| gpt-6.3-astra | high | 7 de 8 | 0 | 1 | 6 de 6 | 9 s |
| gpt-6.3-astra | low | 6 de 8 | 0 | 2 | 6 de 6 | 9 s |
| gemini-4-neon | xhigh | 4 de 8 | 0 | 4 | 6 de 6 | 232 s |
| gemini-4-neon | high | 3 de 8 | 2 | 3 | 6 de 6 | 64 s |
| claude-opus-5-6 | low | 2 de 8 | 2 | 4 | 6 de 6 | 10 s |
| claude-sonnet-5-6 | low | 2 de 8 | 3 | 3 | 6 de 6 | 11 s |
| claude-opus-5-6 | high | 2 de 8 | 3 | 3 | 6 de 6 | 14 s |
| gemini-4-neon | low | 2 de 8 | 2 | 4 | 6 de 6 | 16 s |
| claude-fable-5-2 | low | 2 de 8 | 3 | 3 | 6 de 6 | 28 s |
| claude-fable-5-2 | high | 2 de 8 | 4 | 2 | 6 de 6 | 56 s |
| claude-sonnet-5-6 | high | 2 de 8 | 3 | 3 | 4 de 6 | 20 s |

- **Ver no es rechazar.** Claude describió el defecto y aun así aprobó en varias rondas. Lee siempre los avisos.
- **Un esfuerzo alto no siempre ayuda.** Ayudó a Astra y a Neon. En Sol y en Opus, la cantidad de defectos rechazados quedó igual.
- **Quien rechaza también se equivoca.** Astra con esfuerzo alto y Fable con esfuerzo bajo rechazaron el caso del audio, una vez cada uno, diciendo que una prueba iba a fallar. La ejecutamos: pasa. Lo contamos como "no lo vio".

**Límites de esta medición.** Son siete casos, todos de video y automatización. Claude escribió los arreglos, así que empieza en desventaja. El propio Codex encontró primero tres de los cuatro defectos, y solo después los comprobamos nosotros. El cuarto lo pusimos nosotros a propósito. Un defecto que ninguna IA vio quedó fuera de la cuenta. La lectura de los motivos fue nuestra. Detalles en [resultados/RESUMO.md](resultados/RESUMO.md) (en portugués).

## Cuánto cuesta

La guía y el kit son gratuitos. La revisión gasta la cuota de la suscripción que ya tienes de Claude, de ChatGPT o de Google. No hay clave ni cobro por uso. Consulta el precio de cada plan en el sitio oficial.

- **🧠 IA:** `revisar`, `fila` y `serie` hacen una llamada por juicio. Con la puerta activada, cada commit hace una.
- **⚙️ Programa, sin IA:** `placar`, `motores` y las pruebas.

## Qué incluye el kit

Este kit sirve para que pongas a otra IA a revisar lo que tu IA cambió, antes del commit (el registro en git). El seguro actúa solo en ese paso: lo que publiques por fuera de git no pasa por él. Para eso, recibes:

**Un programa (`barra.py`):**

| Pieza | Para qué sirve | Comando |
|---|---|---|
| Revisar | Entrega el cambio a otra IA y devuelve aprobado, rechazado o sin respuesta | `revisar` |
| Puerta | Activa la revisión en los commits de tu proyecto: lo rechazado no entra, y lo aprobado con avisos espera a que los leas | `porta` |
| Cola | Vuelve a intentar lo que quedó guardado sin revisor | `fila` |
| Serie | Mide las IAs que tienes en los siete casos | `serie` |
| Marcador | Arma la tabla a partir de las respuestas grabadas | `placar` |
| Motores | Muestra qué IAs están instaladas | `motores` |

**Y lo que viene junto:**

- **[Criterio](CRITERIO.md)** (en portugués): la página con la regla de qué hace rechazar un cambio y qué es solo un aviso. Cámbiala y mide de nuevo.
- **[Siete casos](casos/)** (en portugués): el problema, el cambio y la respuesta correcta de cada uno. Seis salieron de nuestros proyectos y uno fue saboteado a propósito.
- **[182 respuestas](resultados/)** (en portugués): lo que dijo cada IA, con nuestra calificación.
- **[Playbook](PLAYBOOK.es.md)**: cómo armar la misma etapa desde cero, hasta la rutina de la madrugada.
- **[Pruebas](testes/)**: comprueban el programa sin gastar IA.

---

## Instalación técnica

Un solo archivo, con la biblioteca estándar de Python 3.9+. Probado en Linux con Python 3.12.

```bash
git clone https://github.com/linnoff88-dev/arckhe-revisor-que-barra ~/revisor-que-barra
cd ~/revisor-que-barra
python3 -m unittest discover -s testes -p 'teste_*.py'
python3 barra.py motores
```

**Revisar un cambio**, escrito por Claude y leído por Codex, todavía sin commit:

```bash
cd ~/meu-projeto
git add -A
git diff --cached > /tmp/mudanca.patch
echo "El formulario aceptaba un correo sin arroba. Ahora debe rechazarlo." > /tmp/problema.md
python3 ~/arckhe-revisor-que-barra/barra.py revisar --problema /tmp/problema.md --diff /tmp/mudanca.patch --autor claude --quem codex
```

¿El cambio ya tiene commit? Cambia la línea del `git diff` por `git diff HEAD~1 HEAD > /tmp/mudanca.patch`. Si el archivo sale vacío, el programa avisa y termina con `2`.

**Activar la puerta**, para que la revisión se ejecute en cada commit de esta computadora:

```bash
python3 ~/arckhe-revisor-que-barra/barra.py porta ~/meu-projeto --autor claude --quem codex
```

Continúa solo si aparece `Porta ligada` (puerta activada; el programa responde en portugués). Después, en cada cambio:

```bash
cd ~/meu-projeto
echo "El formulario aceptaba un correo sin arroba. Ahora debe rechazarlo." > BARRA-PROBLEMA.md
git add -A && git commit -m "valida el correo"
```

Si es rechazado o no hay respuesta, el commit no entra. Si es aprobado sin avisos, entra en el momento. **Si es aprobado con avisos, espera:** léelos y, si los aceptas, repite con `BARRA_LI=1 git commit -m "…"`. El mismo cambio entra sin una nueva consulta. Cada commit pide un `BARRA-PROBLEMA.md` nuevo, que queda fuera de git. Para quitar la puerta: `barra.py porta ~/meu-projeto --tirar`. La puerta es un hook `pre-commit` de git: vale solo en esta computadora, y `git commit --no-verify` se la salta. Si el proyecto ya tiene un hook o un archivo con ese nombre, el programa avisa y no toca nada.

| Salida | Qué quiere decir |
|---|---|
| `0` | aprobado; lee los avisos |
| `1` | rechazado, con el motivo |
| `3` | nadie respondió, o respondió mal: el cambio quedó en `guardados/` |
| `2` | uso incorrecto, diff vacío o quien escribió intentando aprobar |

**Elegir modelo y esfuerzo:** `--quem motor:modelo:esforço`, por ejemplo `codex:gpt-6.2-sol:high`. Sin modelo, vale la variable `BARRA_CODEX_MODELO`, `BARRA_CLAUDE_MODELO` o `BARRA_GEMINI_MODELO`. Sin ella, se usa el valor predeterminado del programa.

**Medir tus IAs** (cada juicio gasta cuota; la línea de abajo hace 14):

```bash
python3 barra.py serie --quem codex claude --vezes 1
```

Otras variables: `BARRA_TEMPO` (segundos por respuesta, 600), `BARRA_TETO` (tamaño máximo del diff, 40000 caracteres; por encima de eso rechaza en vez de juzgar a medias) y `BARRA_GUARDA` (carpeta de lo que está en espera).

**Precauciones.** El texto del cambio va a la empresa de la IA que revisa. El filtro oculta los formatos comunes de claves y contraseñas, no todos: lee el diff antes. El revisor se ejecuta en una carpeta vacía y sin herramientas en Claude y en Codex. En Antigravity no hay forma de desactivar las herramientas. El pedido ordena no usarlas, y sin pantalla niega los comandos.

## El proceso, de principio a fin

1. 🧠 Tú describes el problema y tu IA hace el cambio.
2. ⚙️ Se ejecutan las pruebas del proyecto. Si pasan, se sigue.
3. 🤖 Otra IA revisa: `barra.py revisar …`.
4. ⚙️ Salida `1`: el motivo vuelve a quien hizo el cambio, con `--objecao "…"` en la siguiente ronda. Salida `3`: el cambio espera, y `barra.py fila` vuelve a intentarlo.
5. 🧠 Salida `0`: lees los avisos y aceptas el cambio. Con la puerta activada, los pasos 3 y 4 ocurren en el `git commit`: sin avisos, el cambio aprobado entra en el momento; con avisos, espera a que confirmes que los leíste.

## Combina con

- [revisao-cruzada](https://github.com/linnoff88-dev/revisao-cruzada): cuatro formas de que una IA converse con otra sobre el trabajo. Aquí es solo la puerta de entrada, con sí o no.
- [zelador](https://github.com/linnoff88-dev/zelador): el agente que arregla errores de madrugada, de donde salió esta etapa.

Proyecto educativo y gratuito de [ARCKHÉ AI](https://arckhe). Licencia MIT en el archivo `LICENSE`.
